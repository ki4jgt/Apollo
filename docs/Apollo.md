# Apollo: format and ideology

Dec 17, 2026 · @Jesse

## Scope

Apollo is a distributed flat-file social network. This document defines its file formats and the ideas behind them. It is not a protocol: transport, versioning and software are left to implementers.

Flat-file means no database. Every object is a self-contained file. Blocks are exchanged and referenced by CID, and heads by public key.

## Ideology

The reader chooses what to read. As on old bulletin boards and in email, threads are listed by subject, author and date and ordered by latest reply. Nothing else ranks or pushes them.

- **From git:** content-addressed objects, and histories that branch and merge.
- **From blockchains:** each author keeps a signed, hash-linked chain of their own posts. There is no global order across authors.
- **From message boards:** subjects, threads and replies.
- **Identity is a key.** A compromised key is a compromised identity. There is no handover to a new key.
- **Content is uninterpreted.** Raw content is stored as bytes, and each client decides what they mean.

## Encoding and hashing

Every JSON object is serialized with RFC 8785 (JCS), and every hash, key and signature is written in uppercase hex. A field with no value is left out of the object entirely: no null, empty string or empty array.

- **CID:** SHA3-512 of an object’s bytes. For a JSON object, those bytes are the JCS form of the whole object, `sig` included. For raw content, they are the bytes as stored.
- **Signature:** Ed25519 (RFC 8032) over the JCS form of the object with `sig` removed.
- **Time:** an integer count of seconds since the Unix epoch.
- **Case:** lowercase hex is invalid, because JCS signs exact strings.
- **Size:** every object is at most 524,288 bytes (512 KiB), counted over the bytes its CID is computed from.

| Value | Raw size | Text form |
| --- | --- | --- |
| CID | 64 bytes | 128 uppercase hex characters |
| Public key | 32 bytes | 64 uppercase hex characters |
| Signature | 64 bytes | 128 uppercase hex characters |

## Identity

An identity is an Ed25519 public key, carried in full as `pubkey` in every head and block.

Clients show each identity by two values taken from the key’s hex:

- **ID:** `pubkey[0:8]`, formatted `XX-XXX-XXX` and shown beside the display name. Without a name, the client decides how to show the identity.
- **Color:** `pubkey[8:14]`, as `#RRGGBB`, drawn as a border around the avatar. Without an avatar, the client decides how to show it.

A key beginning `4F2A9C1B7E3D52…` shows as `Jesse 4F-2A9-C1B` with a `#7E3D52` border.

The ID and color help readers recognize people, but only the full key proves identity. The 32-bit ID will probably repeat by about 77,000 users, and copying a chosen ID takes about 2^32 key generations. A similar-looking color is enough to fool a reader.

## Raw content

Raw content is a plain dump of bytes with no declared type or text encoding. Post bodies and avatars are raw content; everything else is JSON. Each client decides how to read it, so two clients may show the same content differently.

## Head

A head is an identity’s current signed state. Each head is its own file, named by the author’s public key in uppercase hex and kept apart from blocks, so heads are fetched by key, not by CID.

```json
{
  "name": "Jesse",
  "avatar": "<CID of raw content>",
  "latest": "<CID of newest block>",
  "outbox": "<CID of newest message>",
  "follows": "<CID of follows list>",
  "time": 1797532080,
  "pubkey": "<64 hex>",
  "sig": "<128 hex>"
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `name` | string | Display name |
| `avatar` | CID | Raw content shown as the avatar |
| `latest` | CID | The author’s newest block |
| `follows` | CID | The author’s public follows list |
| `outbox` | CID | The author’s newest message |
| `time` | integer | Seconds since epoch when the head was signed |
| `pubkey` | hex | The author’s public key |
| `sig` | hex | Signature over the head without `sig` |

The head with the highest `time` wins. A reader keeps the newest head it has seen for each key, so an older head replayed by someone else has no effect.

## Follows list

A follows list is a JSON object that maps each followed key to a time. JCS sorts the keys, so the list’s CID depends only on its contents. It needs no signature of its own, because the signed head contains its CID.

```json
{
  "<64 hex>": 1797531000,
  "<64 hex>": 1797529400
}
```

| Part | Type | Meaning |
| --- | --- | --- |
| Key | hex | The followed identity’s public key |
| Value | integer | `time` of the newest head of theirs the author had seen |

- A value records what the author saw when they last published, not a guarantee that it is current. Values are refreshed only when the author publishes a new head anyway, so mutual follows can’t trigger endless updates.
- Readers can treat each value as a minimum: a head for that key with an older `time` is stale.

## Block

A block is one post. Its `prev` link chains it to the author’s earlier posts, and its `parents` links place it in a thread.

```json
{
  "title": "Re: Pond stocking",
  "root": "<CID of the thread's root>",
  "parents": ["<CID>"],
  "content": "<CID of raw content>",
  "prev": "<CID of author's previous block>",
  "time": 1797532080,
  "pubkey": "<64 hex>",
  "sig": "<128 hex>"
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `title` | string | Subject line |
| `parents` | array of CIDs | The thread tips this post replies to; omitted for a new thread |
| `root` | CID | The root block of this post’s thread; omitted in a root |
| `content` | CID | Raw content of the post body |
| `prev` | CID | The author’s previous block; omitted in their first block |
| `time` | integer | Seconds since epoch, as stated by the author |
| `pubkey` | hex | The author’s public key |
| `sig` | hex | Signature over the block without `sig` |

## Threads

A thread is every block that leads back, through `parents`, to one root, and the root’s CID is the thread’s ID. A root is a block with no `parents`.

Every reply names its thread’s root in `root`. A reader can group a thread’s blocks by that one field, without walking back through `parents`, even after old ancestors have been dropped.

- **Tips:** a tip is a block in the thread that no known block lists as a parent. Each reader computes tips from the blocks they can see, so blocks a reader has hidden are never chosen as parents.
- **Merging:** a reply lists every tip its author has seen. Two replies posted at the same time create two tips, and the next reply that sees both merges them, so threads keep converging.
- **Reading:** because `parents` records what the author had seen, not which post they answer, a thread reads as one dated stream, as on a forum.

## Messages

A message is a private note from one identity to another. Every message belongs to one shared outbox thread with a single virtual root, so Apollo’s thread rules for blocks don’t apply to it.

```json
{
  "recipient": "<64 hex>",
  "sender": "<64 hex>",
  "prev": "<CID of the sender's previous message>",
  "parents": ["<CID>"],
  "content": "<CID of the encrypted blob>",
  "time": 1797532080,
  "signature": "<128 hex>"
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `recipient` | hex | The recipient’s public key |
| `sender` | hex | The sender’s public key |
| `prev` | CID | The sender’s previous message; omitted in their first |
| `parents` | array of CIDs | Outbox tips merged from the people the sender follows; omitted when there are none |
| `content` | CID | Raw content of the message, which should be encrypted for the recipient |
| `time` | integer | Seconds since epoch, as stated by the sender |
| `signature` | hex | Signature by `sender` over the message without `signature` |

### Writing a message

1. Set `prev` to your own newest message.
2. Collect the newest message of each person you follow, from the `outbox` in their head.
3. Drop any of those already listed in the `parents` or `prev` of a message you hold. Someone else has merged it.
4. Put the rest in `parents`, then publish a new head with `outbox` pointing to the new message.

### Reading messages

1. Pull the head of each person you follow and read their `outbox`.
2. From a friend’s message, follow both `prev` and `parents`. Their `parents` are the people they follow.
3. From a friend of a friend’s message, follow `prev` only. Its `parents` are three hops away.
4. Stop at any message you already hold.
5. Keep the messages whose `recipient` is your key.

A message reaches you only if you follow its sender, or follow someone who does.

## Retention

Each node drops blocks by time of last access, as its free storage requires. Last access is the access time the file system records for the block’s file.

- **Eviction is local.** A block stays on the network as long as any node holds it. Nothing guarantees deletion, and anyone can keep anything.
- **Access, not links, decides.** A block that is still linked but never read also ages out. A reader who needs an old block fetches it again from any node that still holds it. Once no node needs it, the whole network loses it.
- **History thins out.** Old blocks in an author’s `prev` chain, and old ancestors in a thread, can disappear. A reader can verify only the part of a chain or thread it can still fetch.
- **Heads are not blocks.** Retention applies only to the block store. A head stays until the user unfollows that identity, and the user’s own head always stays.

## Validity rules

A reader rejects any object that breaks one of these rules.

1. JSON objects are in JCS form, and every CID, key and signature is uppercase hex of the correct length.
2. `sig` verifies against `pubkey` over the object without `sig`. In a message, `signature` verifies against `sender` the same way.
3. A CID that resolves must resolve to bytes whose SHA3-512 equals it. A CID that can’t be fetched is missing, not invalid.
4. `time` is an integer number of seconds. An object dated later than the reader’s current time is not yet valid: the reader sets it aside and checks it again later, instead of rejecting it. A future-dated head does not replace the current head until its time arrives.
5. A thread has one root. A reply’s `root` is the same as its parents’ `root`, or is the parent itself when that parent is the root.
6. Required fields are present. Heads: time, pubkey and sig. Blocks: title, content, time, pubkey and sig. Messages: recipient, sender, content, time and signature. Every follows-list value is an integer time. Every other field is optional.
7. No object is larger than 524,288 bytes.
8. Raw content is at least 1 byte. A block whose content is empty is invalid.

## Known limits

- **Time is self-reported.** An author can backdate a post. `prev` orders an author’s own posts and `parents` orders a reply after what it answers, so readers can treat a reply dated before its parent as suspect.
- **Links point only backward.** A reply knows its parent, but a parent never knows its replies. A reader sees only the replies whose authors they can reach through follows lists.
- **Message metadata is public.** Anyone who pulls a message can read its recipient, sender and time. Only the content is hidden, and only if it was encrypted.
- **Messages wait on friends.** A friend of a friend’s message appears only after a mutual friend posts a message that merges it.
