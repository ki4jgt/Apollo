# Apollo: peer commands

Dec 18, 2026 · @Jesse

Peers exchange data with two commands, `PULL` and `FIND`, and two replies, `HAVE` and `FAIL`. Every word is four letters, and nothing depends on the connection, so the same commands work over sockets, WebRTC, Bluetooth or files.

## Conventions

- **Text:** commands and status lines are ASCII. Words are separated by one space, and every line ends with a newline (`0x0A`).
- **Case:** commands, type letters, IDs and lengths are uppercase.
- **IDs:** a key is 64 hex characters and a CID is 128. The type letter before an ID says which one to expect.
- **Lengths:** five uppercase hex digits, zero-padded, from `00000` to `80000` (524,288 bytes). `00000` means the node doesn’t have the item. No valid blob or head is empty, so it can mean nothing else.
- **Data:** the bytes after a `HAVE` line are sent exactly as stored, with nothing added. Binary data passes through unchanged.

## Commands

| Request | Size | Reply |
| --- | --- | --- |
| `PULL /` | 7 bytes | `HAVE <len>`, then the node’s own head |
| `PULL H <key>` | 72 bytes | `HAVE <len>`, then that identity’s head, or `HAVE 00000` |
| `PULL B <CID>` | 136 bytes | `HAVE <len>`, then the blob, or `HAVE 00000` |
| `FIND H <key> …` | varies | One `HAVE <len>` line per key, in order |
| `FIND B <CID> …` | varies | One `HAVE <len>` line per CID, in order |

- **`PULL`** fetches one item. The character after ` PULL  ` is `/`, `H` or `B`, so a node knows what is being asked for after reading 6 bytes.
- **`FIND`** checks whether a node holds items, and how big they are, without sending them. One request holds one type: all keys or all CIDs.
- **`FIND` answers are exact.** A node that keeps a filter confirms each “maybe” on disk before it answers with a length.

## Replies

Every reply starts with a four-letter word, so a reader always takes 4 bytes first.

| Reply | Size | Meaning |
| --- | --- | --- |
| `HAVE <len>` | 11 bytes | The node has the item, which is `<len>` bytes long. After a `PULL`, exactly that many bytes follow |
| `HAVE 00000` | 11 bytes | The node doesn’t have the item. No data follows |
| `FAIL` | 5 bytes | The request was malformed |

A request is malformed if it has an unknown command or type letter, an ID of the wrong length, characters that aren’t uppercase hex, or a bare `PULL` with nothing after it.

## Example

IDs and the head are shortened here with `…`. On the wire they are always written in full.

```
> PULL /
< HAVE 001A4
< {"follows":"…","latest":"…","pubkey":"4F2A9C1B…","sig":"…","time":1797532080}
> FIND B 6C4C345CE617…E5B828C0 0123456789AB…
< HAVE 0000E
< HAVE 00000
> PULL B 6C4C345CE617…E5B828C0
< HAVE 0000E
< Hello, Apollo.
> PULL Q 1234
< FAIL
```

## Checking what arrives

Peers are not trusted. The node that asked checks everything before keeping it.

1. **Blobs:** the SHA3-512 of the bytes must equal the CID that was asked for. If not, throw the bytes away.
2. **Heads:** the head’s `pubkey` must be the key that was asked for, and its `sig` must verify. After `PULL /`, the head’s `pubkey` tells you who the peer is.
3. **Lengths:** a length over `80000` means the peer is broken. Stop reading from it.
4. **Missing items:** `HAVE 00000` only means this peer doesn’t have the item. Ask another peer.

Everything else about validity, such as JCS form, required fields and future-dated times, follows the Apollo format spec.

## Broadcast links

Over a direct connection, messages are sent exactly as above. Over a broadcast link, where every node in range hears every message, each message is addressed.

- **Node IDs:** each node picks a random single character from `0`–`9` and `A`–`Z`.
- **Everyone:** `*` is reserved and means every node. It is only ever a recipient.
- **Prefix:** every message starts with the recipient’s ID, then the sender’s ID, then a space. The rest of the message, including any data after a `HAVE` line, is unchanged.
- **Filtering:** a node ignores any message whose recipient is neither its own ID nor `*`.
- **Requests to everyone:** a node that doesn’t have the item stays silent instead of answering HAVE 00000. To get an item from the network, send FIND to \* first, then PULL from one node that answered.

```
*A FIND B 6C4C345CE617…E5B828C0    A asks every node
AK HAVE 0000E                      K tells A it has it
KA PULL B 6C4C345CE617…E5B828C0    A asks K for it
AK HAVE 0000E                      K sends it to A
Hello, Apollo.
```
