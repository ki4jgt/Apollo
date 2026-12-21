# Apollo: a crash course

*Spun for ages 12 and up. You don't need to know how to code, but there's a bonus coding section at the end.*

> [!NOTE]
> This course explains the five Apollo spec documents in [`docs/`](docs/). If this course and the spec ever disagree, the spec wins.

## What's inside

1. [Welcome to the spinning village](#lesson-1-welcome-to-the-spinning-village)
2. [Magic tags for data](#lesson-2-magic-tags-for-data)
3. [Your seal is your key](#lesson-3-your-seal-is-your-key)
4. [One pattern for everyone](#lesson-4-one-pattern-for-everyone)
5. [Fiber, skeins and door signs](#lesson-5-fiber-skeins-and-door-signs)
6. [Spinning a conversation together](#lesson-6-spinning-a-conversation-together)
7. [Secret notes](#lesson-7-secret-notes)
8. [Inspecting every skein](#lesson-8-inspecting-every-skein)
9. [Dusty skeins](#lesson-9-dusty-skeins)
10. [The yarn cupboard](#lesson-10-the-yarn-cupboard)
11. [Trading yarn](#lesson-11-trading-yarn)
12. [The scorecard: good parts and catches](#lesson-12-the-scorecard-good-parts-and-catches)

Then: [Try it yourself](#try-it-yourself) · [Final quiz](#final-quiz) · [Word list](#word-list) · [Read the real spec](#read-the-real-spec)

**How to read this course**

- **Green boxes** show *the good part*: a benefit of how Apollo is designed.
- **Red boxes** show *the catch*: a drawback, or something to be careful about.
- Most lessons end with a quick question. Think of your answer first, then click the question to check it.

---

## Lesson 1: Welcome to the spinning village

Hundreds of years ago, before factories, yarn and thread were made by hand. People drew out fluffy wool or cotton and twisted it into a long strand on a spinning wheel. A person whose job was spinning was called a **spinster**.

Picture a village full of spinsters. There's no factory and no boss. Each spinster works in their own cottage, spins their own yarn, and trades **skeins** (loose bundles of yarn) with the neighbors.

That village is how **Apollo** works. Apollo is a social network made of nothing but files:

- **There's no company in the middle.** Lots of computers, called **nodes**, each keep some files and swap them with each other, like cottages trading yarn.
- **There's no database.** Every post, profile and picture is its own file, sitting in a folder like a skein in a cupboard.
- **You choose what to read.** Conversations are listed like an old message board or an email inbox: by subject, author and date, with the newest reply on top. Nothing ranks them or pushes them at you.

### The village decoder

Keep this table handy. Every lesson uses it.

| In the spinning village | In Apollo | Lesson |
| --- | --- | --- |
| A spinster | You: an identity | 3 |
| A cottage with a yarn cupboard | A node: a computer that stores Apollo files | 1, 10 |
| The code on a skein's tag | A CID: a file's fingerprint and name | 2 |
| Your personal seal on every tag | Your signature | 3 |
| Raw fiber, with no label saying what kind | Raw content: plain bytes | 5 |
| A skein you spun | A block: one post | 5 |
| Your own strand, each skein knotted to the last | Your chain of posts | 5 |
| The sign on your cottage door | Your head: your current profile | 5 |
| The list by your door of spinsters you collect from | Your follows list | 5 |
| Yarn that many spinsters spin together | A thread: a conversation | 6 |
| The leader, where a new yarn starts | The root: a thread's first post | 6 |
| A loose end | A tip: a post nobody has replied to yet | 6 |
| Plying loose ends together into one strand | Merging | 6 |
| A string of locked boxes | Your outbox of private messages | 7 |
| Skeins nobody has touched in ages | Old posts that get cleared out | 9 |
| The cubby chart on the cupboard | The cuckoo filter | 10 |
| Trading skeins at the door | Peer commands | 11 |
| Shouting across the market square | Broadcast links | 11 |

> [!NOTE]
> Every analogy breaks somewhere. Here's the biggest difference: real yarn can't be copied, but an Apollo file can be copied perfectly, for free, as many times as anyone likes. So lots of cottages can hold *the very same* skein.

Apollo borrows ideas from three places. From **git** (the tool GitHub is built on), it borrows naming things by their fingerprint, and histories that split apart and join back together. From **blockchains**, it borrows the idea that each person keeps a signed chain of their own posts. From **message boards**, it borrows subjects, threads and replies.

The spec describes the files, and how computers ask each other for them. It doesn't describe an app, so anyone can build one.

> [!TIP]
> **The good part:** No company owns the village, so no company can switch it off or decide what you see.

> [!CAUTION]
> **The catch:** Nobody is in charge, so nobody can remove a mean or harmful post for everyone. Your app can hide a post from *your* screen, but other people may still see it.

<details>
<summary><b>Quick check:</b> Who decides which posts you see on Apollo?</summary>

You do. Threads are listed by subject, author and date, and no algorithm ranks them or picks for you.

</details>

---

## Lesson 2: Magic tags for data

In the middle of the village stands a magic tag-maker. Drop in a skein, and it prints a tag with a long code on it. That code is a **hash**: a fingerprint for data.

1. The same skein always gets the same code.
2. Change even one fiber, and the code changes completely.
3. Nobody can spin a skein to match a code they picked, or find two different skeins with the same code. (Not in practice, anyway.)

Apollo's tag-maker is called **SHA3-512**. Its codes are written in **hex**, which counts with 16 symbols instead of 10:

```
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

After 9 comes A (ten), then B (eleven), and so on up to F (fifteen). Two hex characters make one **byte**, and every code is 128 characters long. Apollo always writes hex in UPPERCASE.

### CIDs

The code on a file's tag is called its **CID**, short for *content ID*, and it's also the file's name. For example, the text `Hello, Apollo.` has this CID:

```
6C4C345CE617DD49A62A54937FB88438333B14B3B7CA23BE04D41ADFB69939953276726032961FEE3B9EDF4E55B03F72B196EDA3DC71EE5EA347D1C4E5B828C0
```

Because the name comes from what's inside, you can check any skein you're handed. Run it through the tag-maker yourself and compare. If the codes match, you got exactly what you asked for, even if a total stranger gave it to you.

That also means **files never change**. You can't change a skein without changing its tag, so fixing a mistake means spinning a brand-new skein with a brand-new tag.

> [!TIP]
> **The good part:** You can trust skeins from total strangers, because you can check every tag yourself.

> [!CAUTION]
> **The catch:** There's no edit button. To fix a typo, you have to publish a whole new post.

GitHub fact: commit IDs on GitHub, like `a3f9c2e`, are fingerprints too. Git names things by their hash, just like Apollo does.

<details>
<summary><b>Quick check:</b> You asked for the skein <code>6C4C…28C0</code>, but when you run it through the tag-maker you get <code>9A1F…</code>. What do you do?</summary>

Throw it away. The code doesn't match the name, so it isn't what you asked for.

</details>

---

## Lesson 3: Your seal is your key

Every spinster has a one-of-a-kind seal. Pressed into wax on a skein's tag, it shows who spun it.

In Apollo, your seal is your **private key**, and the mark it makes is your **signature**. You also have a **public key**, which works like a seal-checker that you hand out to everyone. Anyone can use it to check that a mark came from your seal, but nobody can use it to make a copy of your seal. (The system Apollo uses for this is called **Ed25519**.)

A signature proves two things: you made it, and nobody changed it afterward.

Apollo has no usernames or passwords. Your public key, 64 hex characters long, *is* you.

### Your ID and color

Nobody can remember 64 characters, so apps show two shortcuts cut from the start of your public key:

| Shortcut | Where it comes from | Example |
| --- | --- | --- |
| **ID** | The first 8 characters, written `XX-XXX-XXX` | `4F-2A9-C1B` |
| **Color** | The next 6 characters, as a color code `#RRGGBB` | `#7E3D52`, drawn as a border around your avatar |

So a key that begins `4F2A9C1B7E3D52…` shows up as **Jesse 4F-2A9-C1B** with a `#7E3D52` border.

> [!TIP]
> **The good part:** Your identity belongs to you. There's no account for a company to delete or lock.

> [!CAUTION]
> **The catch:** Your seal is everything.
>
> - If someone steals your private key, they can post as you and read your private messages (Lesson 7).
> - If you lose it, you can never post as that identity again.
> - There's no "forgot password" button, and no way to move your identity to a new key.

> [!CAUTION]
> **The catch:** IDs and colors can fool you. Only the full key proves who someone is.
>
> - Once about 77,000 people are on Apollo, two of them probably share an ID by pure chance. It's the "birthday problem": in a class of just 23 kids, two of them probably share a birthday.
> - Copying someone's ID on purpose takes about 4 billion tries. That sounds like a lot, but computers are fast.
> - A color that's *almost* the same is enough to fool most people.

<details>
<summary><b>Quick check:</b> Two people both show up as <i>Sam 7A-11C-03E</i>. Are they the same person?</summary>

Not necessarily. IDs can repeat, and they can be copied. Compare their full public keys to be sure.

</details>

---

## Lesson 4: One pattern for everyone

Most Apollo files are written in **JSON**, a simple way of writing labeled information. Each piece has a name, called a **field**:

```json
{"name": "Jesse", "time": 1797532080}
```

Here's the problem. The tag-maker and the seal check *exact* bytes, but the same information can be written lots of ways:

```
{"name": "Jesse", "time": 1797532080}
{"time":1797532080,"name":"Jesse"}
```

It's the same information, but in different bytes, so it would get a different tag and the seal wouldn't match.

So the village agrees to describe every skein in exactly the same words, in exactly the same order. That agreement is called **JCS**, short for *JSON Canonicalization Scheme*. ("Canonical" just means "the one official version.") In JCS, field names are always sorted and there are no extra spaces. So the example above is always written like this:

```
{"name":"Jesse","time":1797532080}
```

A few more small rules:

- **Uppercase only.** `6c4c` and `6C4C` are the same number, but they're different text, and signatures check text. So lowercase hex is against the rules.
- **Leave it out.** If a field has no value, skip it completely. Don't write `null`, `""` or `[]`.
- **Time is a number.** Apollo counts time in seconds since 1 January 1970. `1797532080` is 17 December 2026 at 18:28 UTC.
- **There's a size limit.** No file can be bigger than 524,288 bytes (512 KiB), which is about half a megabyte.

> [!TIP]
> **The good part:** Every app writes files in exactly the same way, so tags and seals always check out, no matter which app made them.

<details>
<summary><b>Quick check:</b> Why can't you write a CID in lowercase?</summary>

Signatures check exact text, and lowercase is different text. The spec says lowercase hex is invalid.

</details>

---

## Lesson 5: Fiber, skeins and door signs

Here's how Apollo's pieces connect. Every arrow is a CID: one file holding the tag code of another.

```mermaid
flowchart LR
    H["Head<br/>Jesse's door sign"]
    AV["Raw content<br/>avatar picture"]
    F["Follows list"]
    O["Message<br/>newest private note"]
    B3["Block<br/>post 3"]
    B2["Block<br/>post 2"]
    B1["Block<br/>post 1"]
    C3["Raw content<br/>text of post 3"]
    H -- avatar --> AV
    H -- follows --> F
    H -- outbox --> O
    H -- latest --> B3
    B3 -- content --> C3
    B3 -- prev --> B2
    B2 -- prev --> B1
```

### Raw content: raw fiber

Post text and avatar pictures are **raw content**: a plain pile of bytes with no label saying what they are. It's like a bag of fiber with no label. One spinster might decide it's sheep's wool, and another might decide it's alpaca. Each app decides how to show raw content, so two apps might show the same post a little differently. Raw content must be at least 1 byte long, so empty posts aren't allowed.

### Block: a skein you spun

A **block** is one post. The actual words (the raw content) sit in their own file, and the block points to them.

| Field | What it holds | Needed? |
| --- | --- | --- |
| `title` | The subject line | Yes |
| `content` | The CID of the post's text | Yes |
| `parents` | The CIDs of the posts this one replies to (see Lesson 6) | Only in replies |
| `root` | The CID of the first post in this thread (see Lesson 6) | Only in replies |
| `prev` | The CID of your previous post | Every post except your first |
| `time` | When you posted | Yes |
| `pubkey` | Your public key | Yes |
| `sig` | Your signature | Yes |

Each new skein is knotted to the one you spun before it, through `prev`. So your posts form **your own strand**, in order, all the way back to your first. Nobody else can knot onto your strand, because nobody else has your seal.

There's no single strand for *everyone*, though. Apollo doesn't try to put all posts by all people into one order. Each spinster's own strand is in order, and that's all.

### Head: the sign on your door

Your **head** is the sign on your cottage door. It says who you are, and where to find your newest things:

```json
{
  "avatar": "<CID of your picture>",
  "follows": "<CID of your follows list>",
  "latest": "<CID of your newest post>",
  "name": "Jesse",
  "outbox": "<CID of your newest private message>",
  "pubkey": "<your 64-character public key>",
  "sig": "<your 128-character signature>",
  "time": 1797532080
}
```

*(It's spread out here to make it easier to read. The real file is squished into JCS form.)*

Two things make door signs special:

- **A door sign is found by your key, not by a CID.** You repaint it every time you post, so its tag code keeps changing, but your key never does.
- **The newest sign wins.** Readers keep the head with the highest `time`. If someone shows people an old copy of your sign, nobody is fooled, because they've already seen a newer one.

### Follows list: who you collect yarn from

Next to your door hangs your **follows list**. It names each spinster you follow, along with the time on the newest door sign of theirs you'd seen:

```json
{
  "<Ava's public key>": 1797531000,
  "<Ben's public key>": 1797529400
}
```

The list doesn't need its own seal, because your sealed door sign holds its CID. Change one letter of the list, and its code would no longer match.

Those times are a useful clue. If a reader finds a door sign for Ava that's *older* than the time on your list, they know it's out of date and can go looking for a newer one. The times only get updated when you repaint your sign anyway, so two people who follow each other can't set off an endless loop of updates.

> [!NOTE]
> **Blob or block?** A **blob** is *any* file named by its CID: blocks, messages, follows lists and raw content are all blobs. A **block** is one kind of blob: a post. Heads aren't blobs, because they're named by a key.

<details>
<summary><b>Quick check:</b> Why is your door sign found by your key instead of by a CID?</summary>

You repaint it every time you post, so its CID keeps changing. Your key stays the same forever.

</details>

---

## Lesson 6: Spinning a conversation together

When you start a new yarn on a spinning wheel, you tie your fiber onto a short piece of yarn called the **leader**. An Apollo conversation, called a **thread**, starts the same way: with a first post called the **root**. The root has no `parents`, and its CID becomes the thread's ID.

Every reply holds two kinds of links:

- Its **parents**: the posts it's replying to.
- Its **root**: the thread's first post, in a field called `root`.

**Step 1.** Jesse starts a thread. Ava and Ben reply at the same moment, so neither of them saw the other's reply.

```mermaid
flowchart BT
    R["Jesse: Pond stocking<br/>(root, no parents)"]
    A["Ava: Re: Pond stocking"]
    B["Ben: Re: Pond stocking"]
    A -- parent --> R
    B -- parent --> R
    classDef tip fill:#ffe08a,stroke:#b8860b,color:#000
    class A,B tip
```

The yarn now has two **loose ends**, shown in yellow. Apollo calls them **tips**: posts that nobody has replied to yet.

**Step 2.** Cleo sees both replies, so her reply lists *every* tip she has seen as a parent:

```mermaid
flowchart BT
    R["Jesse: Pond stocking<br/>(root, no parents)"]
    A["Ava: Re: Pond stocking"]
    B["Ben: Re: Pond stocking"]
    C["Cleo: Re: Pond stocking"]
    A -- parent --> R
    B -- parent --> R
    C -- parent --> A
    C -- parent --> B
    C -. root .-> R
    classDef tip fill:#ffe08a,stroke:#b8860b,color:#000
    class C tip
```

Twisting two strands together into one is called **plying**, and that's what Cleo just did. The two loose ends have **merged** into one, so the conversation can't stay tangled for long.

The dotted arrow is Cleo's `root` field, a shortcut straight back to the leader. Ava and Ben have one too, but theirs points to the same post as their parent arrow, so it isn't drawn.

A few more rules:

- **Loose ends depend on who's looking.** Each reader works out the tips from the posts *they* can see. If you've hidden a post, it will never be chosen as a parent of your reply.
- **Threads read like a forum.** `parents` records what the author had *seen*, not who they were answering. So apps show a thread as one stream, in date order.
- **The root holds a thread together.** Every reply names the root, so an app can gather a whole thread just by finding the posts with the same `root`. It doesn't have to follow `parents` back one step at a time, so the thread holds together even after its oldest posts have been cleared out (see Lesson 9).
- **There's only one root.** A post can't belong to two threads. A reply's `root` must match its parents' `root`, and if a parent *is* the root, the reply's `root` is that parent.

> [!TIP]
> **The good part:** Conversations don't stay tangled. Loose ends keep getting plied back together, and the root keeps every reply in the right thread, even when old posts are gone.

> [!CAUTION]
> **The catch:**
>
> - **You might miss replies.** Links only point backward, so a post never knows about its replies. You only see replies from people you can reach through follows lists.
> - **Dates can be faked.** Every spinster writes their own `time`, so someone could pretend a post is older than it really is. Apps can be suspicious of a reply dated before the post it answers.

<details>
<summary><b>Quick check:</b> Cleo's parents are Ava's and Ben's replies. What goes in Cleo's <code>root</code> field?</summary>

The CID of Jesse's first post. Ava's and Ben's parent *is* the root, so their `root` is Jesse's post, and Cleo's `root` has to match theirs.

</details>

---

## Lesson 7: Secret notes

Posts are public. **Messages** are private notes from one person to another.

### A string of locked boxes

Picture each spinster keeping a cord of little locked boxes, strung like beads. That cord is their **outbox**. Each new box is tied to their previous one through `prev`, and the `outbox` on their door sign points to the newest box.

| Field | What it holds | Needed? |
| --- | --- | --- |
| `recipient` | The public key of the person it's for | Yes |
| `sender` | The sender's public key | Yes |
| `content` | The CID of the locked note inside | Yes |
| `prev` | The sender's previous message | Every message except their first |
| `parents` | Other people's boxes that the sender tied on (see below) | Only when there are some |
| `time` | When it was sent | Yes |
| `signature` | The sender's seal | Yes |

Messages use `sender` and `signature` where posts use `pubkey` and `sig`. All messages belong to one big shared outbox with an imaginary starting point, so the thread rules from Lesson 6 don't apply to them.

### How a note travels

There's no mail carrier. Notes hitch a ride through friends.

**When you write a message:**

1. Tie your new box to your own newest box (`prev`).
2. Look up the newest box of each person you follow, using the `outbox` on their door sign.
3. Skip any box that's already tied onto a box you have, because someone else has already passed it along.
4. Tie the rest on too (`parents`). Then repaint your door sign so `outbox` points to your new box.

**When you read messages:**

1. Check the `outbox` on the door sign of each person you follow.
2. From a friend's box, follow both `prev` and `parents`. Their `parents` lead to boxes from the people *they* follow.
3. From a friend of a friend's box, follow `prev` only. Its `parents` are too far away.
4. Stop at any box you already have.
5. Keep the boxes addressed to you.

Here, you follow Ben, Ben follows Ava, and Ava sends you a note:

```mermaid
flowchart LR
    You["You<br/>(you follow Ben)"]
    subgraph BenOut["Ben's outbox"]
        B2["Ben's newest note"] -- prev --> B1["Ben's older note"]
    end
    subgraph AvaOut["Ava's outbox (Ben follows Ava)"]
        A1["Ava to You<br/>(locked)"] -- prev --> A0["Ava's older note"]
    end
    You -- "reads Ben's door sign" --> B2
    B2 -- parents --> A1
```

When Ben sent his newest note, he tied on Ava's newest box. You find Ben's box through his door sign, follow its `parents` to Ava's box, see that it's addressed to you, and keep it. From Ava's box you only follow `prev`, because Ava is a friend of a friend.

So a message can only reach you if you follow its sender, or follow someone who does.

### The lock

Boxes pass through lots of cottages on the way, so the note inside should be locked (**encrypted**). Apollo locks notes the same way as an old email system called **PGP**:

1. **One padlock.** The sender makes a brand-new key, called a **session key**, used for this one note only. They lock the note with it.
2. **Two sealed envelopes.** The sender puts copies of the padlock's key into two tiny envelopes: one that only the recipient can open, and one that only the sender can open. The sender's copy is there so they can reread their sent notes later. Both envelopes travel stuck to the box.
3. **Opening it.** To read the note, you open your own envelope to get the padlock's key, then unlock the box.

Your identity key does double duty here: it can be converted into a matching key for opening envelopes. Every note also uses a fresh one-time key while the envelopes are sealed.

**The label trick.** The lock remembers the names on the label: the sender and the recipient. If someone copies your locked box into a message of their own, with different names on it, the box won't open. Plain PGP can be fooled by this trick, but Apollo can't.

<details>
<summary><b>For the curious:</b> what's inside a locked box</summary>

The locked note is raw bytes, laid out in this order:

| Bytes | What's there |
| --- | --- |
| 0 | The version number, `01` |
| 1–32 | The one-time public key |
| 33–72 | The recipient's envelope: the session key, sealed for them |
| 73–112 | The sender's envelope: the session key, sealed for them |
| 113–124 | 12 random bytes, called a nonce |
| 125–end | The locked note, then a 16-byte tag that shows whether anyone tampered with it |

The fixed parts take up 141 bytes, so a note can be at most 524,147 bytes before it's locked.

| Job | Algorithm |
| --- | --- |
| Agreeing on a secret | X25519, with a fresh one-time key pair for every note |
| Making each envelope's key | HKDF-SHA256, using the label `Apollo X25519` |
| Sealing the envelopes | AES-256 key wrap, which turns the 32-byte session key into 40 bytes |
| Locking the note | AES-256-GCM |

</details>

> [!TIP]
> **The good part:** You can send private notes without a mail company. Only the sender and the recipient can open them, and nobody can slip a stolen locked note into a message of their own.

> [!CAUTION]
> **The catch:**
>
> - **The label is public.** Anyone who gets the box can see who sent it, who it's for and when. Only the inside is hidden, and only if it was locked.
> - **Size shows.** The size of the box gives away how long the note is, unless the app pads it out first.
> - **A stolen key opens everything.** Anyone who gets the sender's or the recipient's private key can open every past note between them. Since keys can't be replaced, there's no way to fix that afterward.
> - **One key does two jobs.** The same key seals and opens, which experts usually advise against.
> - **Notes wait on friends.** A note from a friend of a friend only shows up after a friend you share sends a message that ties it on.

<details>
<summary><b>Quick check:</b> A stranger gets hold of your locked note to Ava. What can they find out?</summary>

That you sent it, that it's for Ava, when you sent it, and roughly how long it is. They can't read what it says.

</details>

---

## Lesson 8: Inspecting every skein

In Apollo, skeins come from strangers, so every app inspects every skein at the door before keeping it. A skein that breaks any of these rules is rejected:

1. **Proper form.** JSON is in JCS form, and every CID, key and signature is uppercase hex of the right length.
2. **A real seal.** A post's `sig` checks out against its `pubkey`, and a message's `signature` checks out against its `sender`.
3. **Matching tags.** A file's SHA3-512 code equals the CID that pointed to it. A file that can't be found is *missing*, not *invalid*, because another cottage might have it.
4. **Nothing from the future.** `time` is a whole number of seconds. Something dated later than right now isn't thrown out. It's set aside and checked again later, and a door sign dated in the future can't replace the current one until its time arrives.
5. **One root per thread.** A reply's `root` matches its parents' `root`, or is the parent itself if that parent is the root.
6. **The required fields are there.** Heads need `time`, `pubkey` and `sig`. Blocks need `title`, `content`, `time`, `pubkey` and `sig`. Messages need `recipient`, `sender`, `content`, `time` and `signature`. Every time in a follows list is a whole number. Everything else is optional.
7. **Not too big.** No file is over 524,288 bytes.
8. **Not empty.** Raw content is at least 1 byte.

> [!TIP]
> **The good part:** Fake or broken skeins get caught at the door, no matter who sent them.

<details>
<summary><b>Quick check:</b> A post's <code>time</code> says it was written next Tuesday. Is it rejected?</summary>

No. It's set aside and checked again later, and it counts as valid once next Tuesday arrives.

</details>

---

## Lesson 9: Dusty skeins

Cupboards fill up. When a cottage needs room, it gives away the skeins that **nobody has touched for the longest time**.

- **Being read keeps a post alive. Being linked doesn't.** If lots of posts point to one post but nobody ever opens it, it still gets cleared out eventually.
- **Each cottage decides for itself.** A post survives on the network as long as *any* cottage still has a copy. If you need an old post, you can fetch it from a cottage that still has it. Once nobody keeps it, it's gone for good.
- **Old history fades.** Very old posts in someone's strand, or the first posts in a long thread, can disappear. Apps can only check the parts they can still find. Threads still hang together, because every reply names its root.
- **Door signs stay up.** Only posts get cleared out. A head stays until you unfollow that person, and your own head always stays.

> [!TIP]
> **The good part:** Cupboards never overflow, and posts that people keep reading stay around.

> [!CAUTION]
> **The catch:**
>
> - **Nothing is guaranteed to disappear.** Anyone can keep a copy of anything. Before you post, imagine it sticking around forever.
> - **Old history can vanish.** If nobody reads old posts, the whole network can lose them.

<details>
<summary><b>Quick check:</b> Fifty replies point to your post, but nobody has opened it in three years. Is it safe from being cleared out?</summary>

No. Being read keeps a post alive. Being linked doesn't.

</details>

---

## Lesson 10: The yarn cupboard

### The drawers

All of a cottage's files live in one folder, which holds two more:

```
<root>/
  heads/
    4F/2A/9C/1B…          one door sign per person, named by their key
  blobs/
    filter                the cubby chart (see below)
    6C/4C/34/5CE617…      one file per blob, named by its CID
```

A file's name tells you exactly which drawer it's in. Take the first 6 characters, split them into three pairs, and use each pair as a folder name. The rest becomes the file name.

| What | Name begins | Where it lives |
| --- | --- | --- |
| A door sign | `4F2A9C1B…` | `heads/4F/2A/9C/1B…` |
| The blob `Hello, Apollo.` | `6C4C345CE617…` | `blobs/6C/4C/34/5CE617…` |

One folder with millions of files gets slow. With three levels of folders, no folder ever holds more than 256 entries (`00` to `FF`). A newer door sign replaces the old one's file, so a cottage keeps just one head per person.

### The cubby chart

Every time someone asks "Do you have this skein?", a cottage could dig through all its drawers, but that's slow. So it keeps a chart on the cupboard door, `blobs/filter`, that answers quickly. It's called a **cuckoo filter**.

- The chart is a wall of shelves with 4 cubbies each. Every cubby holds a tiny **label**, a short piece of a blob's CID, like writing someone's initials instead of their full name.
- Every blob has **two possible shelves**, and its label goes on whichever one has room.
- To check for a blob, look at its two shelves. If its label is there, the answer is **"maybe."** If it isn't, the answer is a definite **"no."**

Why only "maybe"? Two different blobs can end up with the same label on the same shelf, the same way two people can have the same initials. That happens about once in every 8,000 checks. So **"no" is always true, and "maybe" means go look in the drawer.**

Why is it called "cuckoo"? Cuckoo birds lay their eggs in other birds' nests and push the other eggs out. When both of a blob's shelves are full, its label pushes another label out of its cubby, and that label moves to *its* other shelf. This can happen for up to 500 kicks. If there's still no room, the chart is rebuilt at twice the size.

The chart follows three rules:

- Add the label *before* storing the file.
- Remove the label *after* deleting the file.
- Never add the same blob twice.

If the computer crashes halfway through, the worst that can happen is an extra label, which causes a harmless "maybe." And if the chart ever gets damaged, it's thrown away and rebuilt from the files in the drawers. The files are the truth, and the chart is only a shortcut.

<details>
<summary><b>Show the math:</b> the two shelves for <code>Hello, Apollo.</code></summary>

Its CID starts with `6C4C345CE617…`. A brand-new chart has 65,536 shelves, so its **mask** is `FFFF`. (A mask keeps only the bits you want.)

| Step | Working | Result |
| --- | --- | --- |
| First shelf | `6C4C345C` AND `FFFF` | `345C` = shelf 13,404 |
| Label | The next four characters, `E617` | 58,903 |
| Mixed label | 58,903 × `5BD1E995`, keeping only the lowest 32 bits | `D7B7DA63` |
| Second shelf | `345C` XOR (`D7B7DA63` AND `FFFF`) = `345C` XOR `DA63` | `EE3F` = shelf 60,991 |

**XOR** combines two numbers bit by bit, and doing it twice with the same number undoes it. So `EE3F` XOR `DA63` gives back `345C`. That's how a kicked-out label finds its other shelf without knowing which blob it came from.

</details>

> [!TIP]
> **The good part:** It's all just files in folders. Backing up your data means copying one folder, and the cubby chart answers "Do we have it?" in a flash.

<details>
<summary><b>Quick check:</b> The cubby chart says "no." Should you check the drawers anyway, just in case?</summary>

No. A "no" from the chart is always right. Only a "maybe" means you need to look.

</details>

---

## Lesson 11: Trading yarn

### Trading at the door

When two cottages connect, they're called **peers**, and they trade using just four words, each four letters long:

| Word | Who says it | What it means |
| --- | --- | --- |
| `PULL` | The asker | "Hand me this." `PULL /` asks for the peer's own door sign, `PULL H` asks for someone's door sign, and `PULL B` asks for a blob |
| `FIND` | The asker | "Do you have these? Just tell me how long they are" |
| `HAVE` | The answerer | "Yes, and it's this many bytes long." `HAVE 00000` means "No, I don't have it" |
| `FAIL` | The answerer | "I don't understand your request" |

In the conversation below, `>` lines come from the asker and `<` lines come from the answerer. Long codes are shortened with `…` here, but real messages always write them out in full.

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

1. **"Who are you?"** The peer hands over its own door sign, which is `1A4` bytes long (420 in normal numbers). The `pubkey` on it says who the peer is.
2. **"Do you have these two?"** Yes to the first one (`0000E` is 14 bytes), and no to the second.
3. **"Hand me the first one."** Here come 14 bytes: `Hello, Apollo.`
4. **"PULL Q?"** `Q` isn't a real type, so the peer says `FAIL`.

Lengths are always 5 hex digits, from `00000` up to `80000` (524,288 bytes, the size limit).

**Don't trust. Check.** A peer might be broken, or lying, so the asker checks everything it gets:

1. **Blobs:** run them through the tag-maker. If the code doesn't match the CID you asked for, throw them away.
2. **Door signs:** the `pubkey` must be the key you asked for, and the seal must check out.
3. **Lengths:** if a peer claims something is longer than `80000`, that peer is broken. Stop listening to it.
4. **"No" answers:** `HAVE 00000` only means *this* peer doesn't have it, so ask another.

### Shouting across the market

Some connections are like a busy market square: every cottage in range hears every shout. These are called **broadcast links**. So that everyone knows who a shout is meant for, it starts with two characters: who it's **for**, then who it's **from**.

- Each cottage picks one random character, from `0`–`9` or `A`–`Z`, as its ID.
- `*` means "everyone!"
- A cottage ignores any shout that isn't for its own ID or for `*`.
- When someone asks everyone, a cottage that doesn't have the item stays quiet instead of shouting `HAVE 00000`. So to get something, you shout `FIND` to everyone first, then `PULL` from one cottage that answered.

```
*A FIND B 6C4C345CE617…E5B828C0    A asks every node
AK HAVE 0000E                      K tells A it has it
KA PULL B 6C4C345CE617…E5B828C0    A asks K for it
AK HAVE 0000E                      K sends it to A
Hello, Apollo.
```

*(The notes on the right explain each line. They aren't part of the messages.)*

> [!TIP]
> **The good part:** The same four words work over the internet, over Bluetooth, across a broadcast link, or even as files on a USB stick. Apollo doesn't need the internet at all.

> [!CAUTION]
> **The catch:** There are only 36 possible market IDs, so two cottages can easily pick the same one. It's the birthday problem again: with just 8 cottages in range, it's more likely than not.

<details>
<summary><b>Quick check:</b> Someone shouts <code>*A FIND B …</code>, and your cottage doesn't have it. What do you shout back?</summary>

Nothing. When a request is for everyone, cottages that don't have the item stay quiet.

</details>

---

## Lesson 12: The scorecard: good parts and catches

Every design is a trade. Apollo gives you a lot of control, but it also hands you a lot of responsibility. Here's everything from the green and red boxes in one place.

### The good parts

| The good part | Why it's true | Lesson |
| --- | --- | --- |
| **You decide what you read** | Threads are listed by subject, author and date, and nothing ranks them | 1 |
| **No company can switch it off** | Many cottages hold copies, and a post lasts as long as any of them keeps it | 1, 9 |
| **You can trust files from strangers** | Every file's name is its fingerprint, so you can check it yourself | 2, 11 |
| **Nobody can fake or change your posts** | Everything is sealed with your private key, and any change makes a new file | 2, 3 |
| **Your identity belongs to you** | You are your key, so there's no account for anyone to delete or lock | 3 |
| **Anyone can build an app** | The spec only describes the files and the commands | 1 |
| **Conversations stay together** | Loose ends get plied back together, and every reply names its root | 6 |
| **Private notes without a mail company** | Notes ride along through friends, locked so only the sender and recipient can read them | 7 |
| **Stolen locked notes can't be reused** | The lock is tied to the sender's and recipient's names | 7 |
| **Bad files get caught** | Every app inspects every file before keeping it | 8 |
| **It works without the internet** | The same four commands work over any connection, even a broadcast link | 11 |
| **It's simple** | It's just files in folders, so backing up means copying a folder | 10 |
| **Identical files are stored once** | The same bytes always get the same CID, so each cottage keeps just one copy | 2 |

### The catches

| The catch | Why it happens | Lesson |
| --- | --- | --- |
| **Lose or leak your key, and your identity is gone** | Your identity *is* your key, and there's no way to move to a new one | 3 |
| **A leaked key opens every past private note** | Old notes stay locked with the same identity keys forever | 7 |
| **Lookalikes can fool you** | Short IDs repeat, and colors can look nearly the same | 3 |
| **Nobody can remove a harmful post for everyone** | Nobody is in charge, anyone can keep anything, and you can only hide posts for yourself | 1, 9 |
| **What you post might never go away** | Any cottage can keep a copy | 9 |
| **Old history can vanish** | Cottages clear out posts nobody reads | 9 |
| **There's no edit button** | Changing a post changes its CID, so a fix is a new post | 2 |
| **You might miss replies** | Links only point backward, and you only see replies from people you can reach through follows lists | 6 |
| **Dates can be faked** | Everyone writes their own `time` | 6 |
| **Who talks to whom is public** | A message's sender, recipient and time aren't locked, and its size shows how long it is | 7 |
| **Private notes can be slow, or never arrive** | They travel through friends, so they wait on a friend you share, and they can't reach you without a follow link | 7 |
| **One key does two jobs** | The same key seals and opens, which experts usually advise against | 7 |
| **Apps might disagree** | Raw content has no label, so two apps may show the same post differently | 5 |
| **Market IDs can clash** | There are only 36 IDs on a broadcast link | 11 |

### Talk about it

There are no right answers to these. Try them with a friend or a class.

1. Would you rather have a "forgot password" button, or an identity that no company can ever take away from you? Why?
2. Is it good or bad that nobody can delete a post for everyone? Can you think of a time when it's good, and a time when it's bad?
3. Apollo hides what a private note says, but not who sent it to whom. When might that still be a problem?
4. Most apps rank posts to keep you scrolling. Apollo just lists them by date. Which would you rather use, and why?

---

## Try it yourself

You'll need Python 3, which is free from [python.org](https://www.python.org/). Save this as `apollo_play.py` and run it with `python3 apollo_play.py`:

```python
import hashlib

# Lesson 2: run some raw content through the tag-maker
data = b"Hello, Apollo."
cid = hashlib.sha3_512(data).hexdigest().upper()
print("CID: ", cid)

# Lesson 10: which drawer the file goes in
print("Path:", f"blobs/{cid[0:2]}/{cid[2:4]}/{cid[4:6]}/{cid[6:]}")

# Lesson 3: the ID and color from a public key
key = "4F2A9C1B7E3D52"  # a real key is 64 characters long
print("ID:   ", f"{key[0:2]}-{key[2:5]}-{key[5:8]}")
print("Color:", "#" + key[8:14])

# Lesson 10: the blob's two shelves on a brand-new cubby chart
n = 16
mask = 2**n - 1
first = int(cid[0:8], 16) & mask
label = int(cid[8:12], 16) or 1          # 0 means "empty cubby", so use 1 instead
mixed = (label * 0x5BD1E995) & 0xFFFFFFFF
second = first ^ (mixed & mask)
print("Shelves:", first, "and", second)
```

You should see a CID starting with `6C4C345CE617`, the ID `4F-2A9-C1B`, the color `#7E3D52`, and shelves `13404 and 60991`.

**Challenges**

1. Change `Hello, Apollo.` to `Hello, Apollo!` and run it again. How much of the CID changes?
2. Change the key to `0123456789ABCDEF`. What ID and color do you get?
3. You can't choose your key, because your app makes it randomly. There are 16 × 16 × 16 × 16 × 16 × 16 possible colors. About how many random keys would someone need to make to get the color `#FF0000`?

<details>
<summary>Challenge answers</summary>

1. Almost all of it. Changing one character scrambles the whole code.
2. The ID is `01-234-567`, and the color is `#89ABCD`.
3. There are 16,777,216 possible colors, so about 17 million tries. That's quick for a computer, which is why a matching color proves nothing.

</details>

---

## Final quiz

<details>
<summary><b>1.</b> What does CID stand for, and how is one made?</summary>

Content ID. It's the SHA3-512 hash of a file's bytes, written in uppercase hex. It's the code on the skein's tag.

</details>

<details>
<summary><b>2.</b> Why can't anyone change a post after it's published?</summary>

Changing even one byte changes its CID, which makes it a different file. It would also break the author's seal.

</details>

<details>
<summary><b>3.</b> What's the difference between a head and a block?</summary>

A head is your door sign: your current profile. It's found by your key, and the newest one wins. A block is one post, a skein. It's found by its CID and never changes.

</details>

<details>
<summary><b>4.</b> Two replies are posted at the same moment. What happens to the thread?</summary>

It gets two loose ends (tips). The next reply that sees both of them lists both as parents, which plies them back into one.

</details>

<details>
<summary><b>5.</b> True or false: once you delete your post from your own computer, it's gone from Apollo.</summary>

False. Any cottage can keep a copy, and nothing guarantees that it gets deleted.

</details>

<details>
<summary><b>6.</b> Why does the sender seal a copy of the session key for themselves?</summary>

So they can reread their own sent notes later.

</details>

<details>
<summary><b>7.</b> You don't follow Ava, and nobody you follow follows Ava. Can Ava's note reach you?</summary>

No. A message can only reach you if you follow its sender, or follow someone who does.

</details>

<details>
<summary><b>8.</b> A peer replies <code>HAVE 0000A</code> to a <code>PULL</code>. How many bytes come next?</summary>

10, because `A` in hex is ten.

</details>

<details>
<summary><b>9.</b> The cubby chart says "maybe." What do you do?</summary>

Look in the drawer to find out for sure.

</details>

<details>
<summary><b>10.</b> Name two good parts and two catches of Apollo.</summary>

There are lots to choose from in [the scorecard](#lesson-12-the-scorecard-good-parts-and-catches). For example: you choose what you read, and nobody can fake your posts. But a lost key means a lost identity, and anything you post might stay around forever.

</details>

### Can you do these?

- [ ] Explain what a hash is, using the magic tag-maker.
- [ ] Explain why Apollo files never change.
- [ ] Say what your private key does, and why you should never share it.
- [ ] Draw a thread with two loose ends, then add a reply that plies them together.
- [ ] Explain how a note from a friend of a friend reaches you.
- [ ] Say what a stranger can and can't learn from your locked note.
- [ ] List three good parts and three catches of Apollo.

---

## Word list

| Apollo word | In the village | What it means |
| --- | --- | --- |
| Blob | A skein in the cupboard | Any file named by its CID: posts, messages, follows lists, pictures and text |
| Block | A skein you spun | One post |
| Broadcast link | Shouting across the market | A connection where every node in range hears every message |
| Byte | | 8 bits, written as 2 hex characters |
| CID | The code on a skein's tag | Content ID: a file's SHA3-512 fingerprint, used as its name |
| Cuckoo filter | The cubby chart | A small file that quickly answers "Do we have this blob?" |
| Encryption | Locking a box | Scrambling data so only people with the right key can read it |
| Follows list | The list by your door | The people you follow, with the time on the newest head you'd seen from each |
| Hash | The magic tag-maker's code | A fingerprint for data |
| Head | Your door sign | Your current signed profile, found by your public key |
| Hex | | A way of writing numbers with 0–9 and A–F |
| JCS | The village's one way of describing a skein | The one exact way to write JSON, so tags and seals always match |
| JSON | | A simple format for labeled information |
| Merging | Plying | A reply listing every tip it has seen as a parent, so loose ends join |
| Message | A locked box | A private note from one identity to another |
| Node | A cottage | A computer that runs Apollo and stores files |
| Outbox | Your cord of boxes | Your chain of messages. Your head points to the newest one |
| Peer | A neighbor you trade with | Another node you're connected to |
| Private key | Your seal | Your secret key for sealing and unlocking. Never share it |
| Public key | Your seal-checker | Your identity on Apollo: 64 hex characters. Share it freely |
| Raw content | Raw fiber | Plain bytes, like a post's text or an avatar picture |
| Root | The leader | The first post in a thread. Every reply names it in its `root` field |
| Session key | The padlock's key | A one-time key that locks a single message |
| Signature | Your seal's mark | Proof that you made something and that nobody changed it |
| Tip | A loose end | A post in a thread that nobody has replied to yet |
| Unix time | | The number of seconds since 1 January 1970 |

---

## Read the real spec

Ready for the full details? These are the documents this course is based on:

| Document | Covered in |
| --- | --- |
| [Apollo: format and ideology](docs/Apollo.md) | Lessons 1–9 and 12 |
| [Apollo: message encryption](docs/Apollo%20message%20encryption.md) | Lesson 7 |
| [Apollo: file layout](docs/Apollo%20file%20layout.md) | Lesson 10 |
| [How to build the blob filter](docs/How%20to%20build%20the%20blob%20filter.md) | Lesson 10 |
| [Apollo: peer commands](docs/Apollo%20peer%20commands.md) | Lesson 11 |
