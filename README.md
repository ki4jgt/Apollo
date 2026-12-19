# Apollo: a crash course

*A kid-friendly tour of the Apollo spec, for ages 12 and up. You don't need to know how to code, but there's a bonus coding section at the end.*

> [!NOTE]
> This course explains the four Apollo spec documents in [`docs/`](docs/). If this course and the spec ever disagree, the spec wins.

## What's inside

1. [What is Apollo?](#lesson-1-what-is-apollo)
2. [Fingerprints for data](#lesson-2-fingerprints-for-data)
3. [You are a key](#lesson-3-you-are-a-key)
4. [Writing things exactly the same way](#lesson-4-writing-things-exactly-the-same-way)
5. [The four building blocks](#lesson-5-the-four-building-blocks)
6. [Threads](#lesson-6-threads)
7. [Checking everything](#lesson-7-checking-everything)
8. [Forgetting old posts](#lesson-8-forgetting-old-posts)
9. [Where the files live](#lesson-9-where-the-files-live)
10. [Computers talking to each other](#lesson-10-computers-talking-to-each-other)
11. [The cuckoo filter](#lesson-11-the-cuckoo-filter)
12. [Why build a network like this?](#lesson-12-why-build-a-network-like-this)
13. [Weak spots](#lesson-13-weak-spots)

Then: [Try it yourself](#try-it-yourself) · [Final quiz](#final-quiz) · [Word list](#word-list) · [Read the real spec](#read-the-real-spec)

> [!TIP]
> Most lessons end with a quick question. Think of your answer first, then click the question to see if you were right.

---

## Lesson 1: What is Apollo?

Apollo is a social network made of nothing but files.

On most social apps, one company owns the computers that hold every post. A secret recipe called an **algorithm** picks what you see next, usually whatever keeps you scrolling.

Apollo works differently:

- **No company in the middle.** Lots of computers, called **nodes**, each keep copies of some files and swap them with each other.
- **No database.** Every post, profile and picture is its own file, sitting in a folder.
- **You choose what to read.** Conversations are listed like an old message board or an email inbox: by subject, author and date, with the newest reply on top. Nothing ranks them or pushes them at you.

Apollo borrows good ideas from three places:

| From | The idea Apollo borrows |
| --- | --- |
| **git**, the tool GitHub is built on | Things are named by their fingerprint, and histories can split apart and join back together |
| **Blockchains** | Each person keeps a signed chain of their own posts. There is no one big chain for everyone |
| **Message boards** | Subjects, threads and replies |

> [!IMPORTANT]
> The spec says what the files look like and how computers ask each other for them. It doesn't say how to build an app, or what kind of connection to use. Anyone can build an Apollo app, and two apps might show the same post differently.

<details>
<summary><b>Quick check:</b> Who decides which posts you see on Apollo?</summary>

You do. Apollo lists threads by subject, author and date. No algorithm ranks them or chooses for you.

</details>

---

## Lesson 2: Fingerprints for data

### Hashes

A **hash** is a fingerprint for data. You feed any data into a hash function, and out comes a long code. Three things make it useful:

1. The same data always gives the same fingerprint.
2. Change even one letter, and the fingerprint changes completely.
3. Nobody can work backward from a fingerprint to the data, or find two different files with the same fingerprint. (Well, nobody can in practice.)

Apollo uses a hash called **SHA3-512**. Its fingerprints are 512 bits long.

### Hex

Fingerprints are written in **hex**, a way of writing numbers with 16 symbols instead of 10:

```
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

After 9 comes A (ten), then B (eleven), all the way up to F (fifteen). One hex character holds 4 bits, so a 512-bit fingerprint is 128 hex characters long. Two hex characters make one **byte**.

Apollo always uses UPPERCASE hex. `6C4C` is fine, but `6c4c` breaks the rules. Lesson 4 explains why.

### CIDs

A **CID** (short for *content ID*) is the SHA3-512 fingerprint of a file, and it is also the file's name. For example, the text `Hello, Apollo.` has this CID:

```
6C4C345CE617DD49A62A54937FB88438333B14B3B7CA23BE04D41ADFB69939953276726032961FEE3B9EDF4E55B03F72B196EDA3DC71EE5EA347D1C4E5B828C0
```

Because the name comes from what's inside, you can check any file you're given. Hash it yourself and compare. If the fingerprints match, the file is exactly what you asked for, even if a total stranger sent it.

That also means **files never change.** Editing a file changes its fingerprint, so you'd end up with a different file with a different name. In Apollo, a new version is always a new file.

> [!TIP]
> Have you seen commit IDs on GitHub, like `a3f9c2e`? Those are fingerprints too. Git names things by their hash, just like Apollo does.

<details>
<summary><b>Quick check:</b> You asked for the file <code>6C4C…28C0</code>, but when you hash what arrived, you get <code>9A1F…</code>. What do you do?</summary>

Throw it away. The bytes aren't what you asked for, because the fingerprint doesn't match the name.

</details>

---

## Lesson 3: You are a key

Apollo has no usernames or passwords. Your identity is a **key**.

### Two keys that work as a pair

When you join, your app makes two matching keys:

- A **private key**, which you keep secret. It's like a magic stamp that only you own.
- A **public key**, which you share with everyone. It's like a stamp checker: anyone can use it to check that a mark came from your stamp, but nobody can use it to make a copy of your stamp.

When you stamp something with your private key, the mark is called a **signature**. A signature proves two things: you made it, and nobody changed it afterward. Apollo uses a signature system called **Ed25519**.

Your public key is 64 hex characters long. That key *is* you on Apollo.

> [!WARNING]
> **Your private key is your identity.** If someone steals it, they can post as you, and you can't move your identity to a new key. If you lose it, you can't post as that identity ever again. There is no "forgot password" button, so keep it safe and secret.

### Your ID and color

Nobody can remember 64 characters, so apps show two shortcuts cut from the start of your public key:

| Shortcut | Where it comes from | Example |
| --- | --- | --- |
| **ID** | The first 8 characters, written `XX-XXX-XXX` | `4F-2A9-C1B` |
| **Color** | The next 6 characters, as a color code `#RRGGBB` | `#7E3D52`, drawn as a border around your avatar |

So a key that begins `4F2A9C1B7E3D52…` shows up as **Jesse 4F-2A9-C1B**, with a `#7E3D52` border around the avatar.

> [!CAUTION]
> The ID and color help you recognize people, but they don't prove who someone is. Only the full key does.
>
> - Once Apollo has about 77,000 people, two of them probably share an ID by pure chance. It's the "birthday problem": in a class of just 23 kids, two of them probably share a birthday.
> - Copying someone's ID on purpose takes about 4 billion tries. That sounds like a lot, but computers are fast.
> - A color that's *almost* the same is enough to fool most people.

<details>
<summary><b>Quick check:</b> Two people both show up as <i>Sam 7A-11C-03E</i>. Are they the same person?</summary>

Not necessarily. IDs can repeat, and they can be copied. Compare their full public keys to be sure.

</details>

---

## Lesson 4: Writing things exactly the same way

### JSON

Most Apollo files are written in **JSON**, a simple way to write down labeled information. Each piece has a name, called a **field**:

```json
{"name": "Jesse", "time": 1797532080}
```

### The problem

A signature checks the *exact* bytes. But the same JSON can be written lots of ways:

```
{"name": "Jesse", "time": 1797532080}
{"time":1797532080,"name":"Jesse"}
```

Same information, different bytes. If one app signed the first version and another app rewrote it as the second, the signature would break, and so would the fingerprint.

### The fix: JCS

Apollo writes every JSON file in one exact form called **JCS**, short for *JSON Canonicalization Scheme*. "Canonical" just means "the one official version." In JCS:

- Field names are always in sorted order.
- There are no extra spaces.

So the example above is always written exactly like this:

```
{"name":"Jesse","time":1797532080}
```

That's also why lowercase hex is banned. `6c4c` and `6C4C` are the same number, but they're different text, and signatures check text.

### A few more small rules

- **Leave it out.** If a field has no value, skip it completely. Don't write `null`, `""` or `[]`.
- **Time is a number.** Apollo counts time in seconds since 1 January 1970. For example, `1797532080` is 17 December 2026 at 18:28 UTC.
- **There's a size limit.** No file can be bigger than 524,288 bytes (512 KiB), which is about half a megabyte.

<details>
<summary><b>Quick check:</b> Why can't you write a CID in lowercase?</summary>

Signatures check exact text, so lowercase would be different text. The spec says lowercase hex is invalid.

</details>

---

## Lesson 5: The four building blocks

Apollo has four kinds of things. Here's how they connect:

```mermaid
flowchart LR
    H["Head<br/>Jesse's profile card"]
    AV["Raw content<br/>avatar picture"]
    F["Follows list<br/>who Jesse follows"]
    B3["Block<br/>post 3"]
    B2["Block<br/>post 2"]
    B1["Block<br/>post 1"]
    C3["Raw content<br/>text of post 3"]
    H -- avatar --> AV
    H -- follows --> F
    H -- latest --> B3
    B3 -- content --> C3
    B3 -- prev --> B2
    B2 -- prev --> B1
```

Every arrow is a CID, meaning one file holds the fingerprint of another.

### 1. Raw content: just bytes

Post text and avatar pictures are **raw content**: a plain pile of bytes with no label saying what they are. Each app decides how to show them. Raw content must be at least 1 byte, so an empty post isn't allowed.

### 2. Block: one post

A **block** is one post. Think of it as an envelope. The actual message (the raw content) sits in its own file, and the block points to it.

| Field | What it holds | Needed? |
| --- | --- | --- |
| `title` | The subject line | Yes |
| `content` | The CID of the post's text | Yes |
| `parents` | The CIDs of the posts this one replies to (see Lesson 6) | Only in replies |
| `root` | The CID of the first post in this post's thread (see Lesson 6) | Only in replies |
| `prev` | The CID of your previous post | Every post except your first |
| `time` | When you posted | Yes |
| `pubkey` | Your public key | Yes |
| `sig` | Your signature | Yes |

Each post points to your previous one with `prev`, so your posts form a **chain**, in order, all the way back to your first. Nobody else can add a link to your chain, because nobody else can sign as you.

But there's no single chain for *everyone*. Apollo doesn't try to put all posts by all people into one order. Each person's own posts are in order, and that's all.

### 3. Head: your profile card

Your **head** is your profile right now: your name, your avatar, your newest post, and who you follow. It's signed, just like everything else you write.

```json
{
  "avatar": "<CID of your picture>",
  "follows": "<CID of your follows list>",
  "latest": "<CID of your newest post>",
  "name": "Jesse",
  "pubkey": "<your 64-character public key>",
  "sig": "<your 128-character signature>",
  "time": 1797532080
}
```

*(This is spread out to make it easier to read. The real file is squished into JCS form.)*

Two things make heads special:

- **A head is found by your key, not by a CID.** Your head changes every time you post, so its fingerprint keeps changing, but your key never does. Think of a school locker: the number stays the same while the stuff inside changes.
- **The newest head wins.** Readers keep the head with the highest `time`. If someone shows people an old copy of your head, nobody is fooled, because they've already seen a newer one.

### 4. Follows list: who you follow

Your **follows list** pairs each person you follow with a time:

```json
{
  "<Ava's public key>": 1797531000,
  "<Ben's public key>": 1797529400
}
```

Each time is the `time` on the newest head you'd seen from that person when you last published. The list doesn't need its own signature, because your signed head holds the list's CID. Change one letter of the list and that CID would no longer match.

Readers can use those times as a clue. If they find a head for Ava that's *older* than the time on your list, they know it's out of date and can look for a newer one.

The times only get updated when you publish a new head anyway. That way, two people who follow each other can't set off an endless loop of updates.

> [!NOTE]
> **Blob or block?** A **blob** is *any* file named by its CID. Blocks, follows lists and raw content are all blobs. A **block** is one kind of blob: a post. Heads aren't blobs, because they're named by a key.

<details>
<summary><b>Quick check:</b> Why is your head found by your key instead of by a CID?</summary>

Your head changes every time you post, so its CID would keep changing. Your key stays the same forever.

</details>

---

## Lesson 6: Threads

A **thread** is a conversation. It starts with a **root**, which is a post with no `parents`. The root's CID becomes the thread's ID.

Every reply holds two kinds of links:

- Its **parents**: the posts it's replying to.
- Its **root**: the first post of its thread, in a field called `root`.

Here's how a thread grows.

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

Now the thread has two **tips**, shown in yellow. A tip is a post that nobody has replied to yet.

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

The two branches have **merged** back into one. That's how threads keep joining back together, a lot like branches merging in git.

The dotted arrow is Cleo's `root` field, a shortcut straight back to the start of the thread. Ava and Ben have one too, but theirs points to the same post as their parent arrow, so it isn't drawn.

A few more rules:

- **Tips depend on who's looking.** Each reader works out the tips from the posts *they* can see. If you've hidden a post, it will never be chosen as a parent of your reply.
- **Threads read like a forum.** `parents` records what the author had *seen*, not who they were answering. So apps show a thread as one stream, in date order.
- **The root holds a thread together.** Every reply names the root, so an app can gather a whole thread just by finding the posts with the same `root`. It doesn't have to follow `parents` back one step at a time, so the thread holds together even after its oldest posts have been cleared out (see Lesson 8).
- **There's only one root.** A post can't belong to two threads. A reply's `root` must match its parents' `root`. If a parent *is* the root, the reply's `root` is that parent.

<details>
<summary><b>Quick check:</b> A thread has 3 tips, and you reply. How many parents should your reply list?</summary>

All 3, because a reply lists every tip its author has seen. Your reply merges them into a single tip.

</details>

<details>
<summary><b>Quick check:</b> Cleo's parents are Ava's and Ben's replies. What goes in Cleo's <code>root</code> field?</summary>

The CID of Jesse's first post. Ava's and Ben's parent *is* the root, so their `root` is Jesse's post, and Cleo's `root` has to match theirs.

</details>

---

## Lesson 7: Checking everything

On Apollo, files come from strangers, so apps check every file before trusting it, like a bouncer with a checklist. A file that breaks any rule is rejected.

1. **Proper form.** JSON is in JCS form, and every CID, key and signature is uppercase hex of the right length.
2. **A real signature.** The `sig` checks out against the `pubkey`.
3. **Matching fingerprints.** A file's SHA3-512 hash equals the CID that pointed to it. A file that can't be found is *missing*, not *invalid*, because another computer might have it.
4. **No posts from the future.** `time` is a whole number of seconds. Something dated later than right now isn't rejected. Instead, the app sets it aside and checks it again later. A future-dated head can't replace your current head until its time arrives.
5. **One root per thread.** A reply's `root` matches its parents' `root`, or is the parent itself if that parent is the root. See Lesson 6.
6. **Required fields are there.** Heads need `time`, `pubkey` and `sig`. Blocks need `title`, `content`, `time`, `pubkey` and `sig`. Every time in a follows list is a whole number. Everything else is optional.
7. **Not too big.** No file is over 524,288 bytes.
8. **Not empty.** Raw content is at least 1 byte.

<details>
<summary><b>Quick check:</b> A post's <code>time</code> says it was written next Tuesday. Is it rejected?</summary>

No. It's set aside and checked again later, and it becomes valid once next Tuesday arrives.

</details>

---

## Lesson 8: Forgetting old posts

Computers run out of space. When a node needs room, it deletes the posts that **nobody has read for the longest time**, the way a library clears out books nobody has borrowed in years.

- **Reading keeps a post alive. Links don't.** If lots of posts point to one post but nobody ever opens it, it still gets cleared out eventually.
- **Each computer decides for itself.** A post survives on the network as long as *any* computer still has a copy. If you need an old post, you can fetch it again from a computer that still has it. Once nobody keeps it, it's gone for good.
- **Old history fades.** Very old posts in someone's chain, or the first posts in a long thread, can disappear. Apps can only check the parts they can still find. Threads still hang together, though, because every reply names its root (see Lesson 6).
- **Heads stick around.** This clearing-out only happens to posts. A head stays until you unfollow that person, and your own head always stays.

> [!WARNING]
> **Nothing guarantees that a post gets deleted.** Anyone can keep a copy of anything. Before you post, imagine it sticking around forever.

<details>
<summary><b>Quick check:</b> Fifty replies point to your post, but nobody has opened it in three years. Is it safe from being cleared out?</summary>

No. Being read keeps a post alive. Being linked doesn't.

</details>

---

## Lesson 9: Where the files live

All of a node's data lives in one folder, which holds two more folders:

```
<root>/
  heads/
    4F/2A/9C/1B…          one file per person, named by their key
  blobs/
    filter                a quick "do we have it?" file (see Lesson 11)
    6C/4C/34/5CE617…      one file per blob, named by its CID
```

A file's name tells you exactly where it lives. Take the first 6 characters, split them into three pairs, and use each pair as a folder name. Whatever is left becomes the file name.

| What | Name begins | Where it lives |
| --- | --- | --- |
| A head | `4F2A9C1B…` | `heads/4F/2A/9C/1B…` (the last 58 characters are the file name) |
| The blob `Hello, Apollo.` | `6C4C345CE617…` | `blobs/6C/4C/34/5CE617…` (the last 122 characters are the file name) |

Why split it up like that? One folder with millions of files gets slow. With three levels of folders, no folder ever holds more than 256 entries (`00` to `FF`). It's like a library sorted into sections, then shelves, then bins.

A few more things to notice:

- A blob's file holds its bytes exactly, so hashing the file gives back its own path.
- A newer head replaces the old head's file, so a node keeps just one head per person.
- The name `filter` can't be confused with a folder, because every folder name is exactly 2 characters long.

<details>
<summary><b>Quick check:</b> Where does the blob whose CID starts with <code>ABCDEF12…</code> live?</summary>

`blobs/AB/CD/EF/12…`

</details>

---

## Lesson 10: Computers talking to each other

When two Apollo computers (called **peers**) connect, they use just four words, and each word is four letters long:

| Word | Who says it | What it means |
| --- | --- | --- |
| `PULL` | The asker | "Send me this." `PULL /` asks for the peer's own head, `PULL H` asks for someone's head, and `PULL B` asks for a blob |
| `FIND` | The asker | "Do you have these? Just tell me how big they are" |
| `HAVE` | The answerer | "Yes, and it's this many bytes." `HAVE 00000` means "No, I don't have it" |
| `FAIL` | The answerer | "I don't understand your request" |

These words don't care how the computers are connected. The same commands work over the internet, over Bluetooth, or even as files carried on a USB stick.

### A conversation

Lines starting with `>` come from the asker, and lines starting with `<` come from the answerer. The long codes are shortened with `…` here, but real messages always write them out in full.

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

Here's what happened:

1. **"Who are you?"** The peer sends its own head, which is `1A4` bytes long (420 in normal numbers). The `pubkey` inside tells us who the peer is.
2. **"Do you have these two blobs?"** Yes to the first one (`0000E` is 14 bytes), and no to the second.
3. **"Send me the first one."** Here come 14 bytes: `Hello, Apollo.`
4. **"PULL Q?"** `Q` isn't a real type, so the peer says `FAIL`.

Lengths are always 5 hex digits, from `00000` up to `80000` (that's 524,288 bytes, the size limit). Every line ends with a newline.

### Don't trust. Check.

A peer might be broken, or might be lying. So the asker checks everything it gets:

1. **Blobs:** hash the bytes. If the fingerprint doesn't match the CID you asked for, throw them away.
2. **Heads:** the `pubkey` must be the key you asked for, and the signature must check out.
3. **Lengths:** if a peer says something is bigger than `80000`, that peer is broken. Stop listening to it.
4. **"No" answers:** `HAVE 00000` only means *this* peer doesn't have it. Ask a different peer.

<details>
<summary><b>Quick check:</b> What's the difference between <code>HAVE 00000</code> and <code>FAIL</code>?</summary>

`HAVE 00000` means "I understood you, but I don't have it." `FAIL` means "Your request didn't make sense."

</details>

---

## Lesson 11: The cuckoo filter

Every time a peer asks "Do you have this?", a node could search its disk, but that's slow. So each node keeps a small file, `blobs/filter`, that answers quickly.

### Shelves, cubbies and labels

Picture a wall of **shelves**. Each shelf has 4 **cubbies**, and each cubby holds one tiny **label**.

- A label is a short fingerprint cut from the blob's CID, like writing someone's initials instead of their whole name. Labels are tiny, so a brand-new filter of about half a megabyte has room for about 250,000 of them.
- Every blob has **two possible shelves**, and its label goes on whichever one has room.
- To check for a blob, look at its two shelves. If its label is there, the answer is **"maybe."** If its label isn't there, the answer is a definite **"no."**

Why only "maybe"? Two different blobs can end up with the same label on the same shelf, the same way two people can have the same initials. That happens about once in every 8,000 checks.

> [!IMPORTANT]
> **"No" is always true. "Maybe" means go and look on the disk.**

### Why is it called "cuckoo"?

Cuckoo birds lay their eggs in other birds' nests and push the other eggs out. When both of a blob's shelves are full, its label does the same thing: it pushes another label out of its cubby. That label moves to *its* other shelf, maybe pushing out another label, and so on, for up to 500 kicks. If there's still no room after that, the filter is full. The homeless label waits in a "spare pocket," and the filter is rebuilt at twice the size.

### Rules the filter follows

- **Add the label *before* writing the file.**
- **Remove the label *after* deleting the file.**
- **Never add the same blob twice.**

Because of the first two rules, if the computer crashes halfway through, the worst that can happen is an extra label, which only causes a harmless "maybe." The filter never loses a label, so it never says "no" about a blob it really has.

And if the filter ever gets damaged? Throw it away and rebuild it from the files in `blobs/`. The files are the truth, and the filter is only a shortcut.

<details>
<summary><b>Show the math:</b> finding the two shelves for <code>Hello, Apollo.</code></summary>

The CID starts with `6C4C345CE617…`. A brand-new filter has 65,536 shelves, so its **mask** is `FFFF`. (A mask keeps only the bits you want.)

| Step | Working | Result |
| --- | --- | --- |
| First shelf | `6C4C345C` AND `FFFF` | `345C` = shelf 13,404 |
| Label | The next four characters, `E617` | 58,903 |
| Mixed label | 58,903 × `5BD1E995`, keeping only the lowest 32 bits | `D7B7DA63` |
| Second shelf | `345C` XOR (`D7B7DA63` AND `FFFF`) = `345C` XOR `DA63` | `EE3F` = shelf 60,991 |

**XOR** combines two numbers bit by bit, and doing it twice with the same number undoes it. So `EE3F` XOR `DA63` gives back `345C`. That trick lets a kicked-out label find its other shelf without knowing which blob it came from.

</details>

<details>
<summary><b>Quick check:</b> The filter says "no." Should you check the disk anyway, just in case?</summary>

No. A "no" from the filter is always right. Only a "maybe" means you need to check the disk.

</details>

---

## Lesson 12: Why build a network like this?

Now that you know how Apollo works, here's what its design gets you, and which lesson explains each part.

| Benefit | Why it's true | See |
| --- | --- | --- |
| **You decide what you read.** No algorithm picks posts to keep you scrolling. | Threads are listed by subject, author and date, newest reply first, and nothing ranks them. | Lesson 1 |
| **No company can switch it off.** If one computer goes away, the network keeps going. | Lots of nodes hold copies, and a post stays around as long as any node has it. | Lessons 1 and 8 |
| **You can trust files, even from strangers.** | Every file's name is its fingerprint, so you can check it yourself. You don't have to trust whoever sent it. | Lessons 2 and 10 |
| **Nobody can fake or secretly change your posts.** | Everything you write is signed with a key that only you hold, and a changed post would get a new name. | Lessons 2 and 3 |
| **Your identity belongs to you.** No company can delete your account or lock you out. | You are your key. Your head and follows list work the same in every Apollo app. | Lessons 3 and 5 |
| **Anyone can build an app.** You're not stuck with one, and apps can compete to be the nicest to use. | The spec only describes the files and the commands, so any app that follows it can join in. | Lesson 1 |
| **It works without the internet.** | The four commands work over any connection: the internet, Bluetooth, or files on a USB stick. | Lesson 10 |
| **It's simple enough to understand.** Backing up your data is just copying a folder. | There's no database, just files in folders, and each file's name tells you where it lives. | Lesson 9 |
| **Identical files are stored once.** | The same bytes always get the same CID, so a picture posted by a thousand people has one name, and each computer stores it only once. | Lesson 2 |
| **Conversations don't split apart forever.** | Each reply lists every tip its author has seen, so branches keep merging back together. | Lesson 6 |
| **Threads hold together even when old posts are gone.** | Every reply names its thread's root, so apps can gather a thread from that one field. | Lessons 6 and 8 |

<details>
<summary><b>Quick check:</b> A stranger's computer sends you a post. Why don't you need to trust the stranger?</summary>

Because you can check the post yourself. Its fingerprint must match the CID you asked for, and its signature must match its author's public key. If either check fails, you throw it away.

</details>

---

## Lesson 13: Weak spots

Good specs are honest about what they *can't* do. The Apollo spec is honest about these weak spots:

- **Time is self-reported.** You write your own `time`, so you could pretend a post is older than it is. Apps can be suspicious of a reply dated before the post it replies to.
- **Links only point backward.** A post never knows about its replies. You only see replies from people you can reach through follows lists.
- **There are lookalikes.** IDs can repeat, and colors can look nearly the same. Only the full key proves who someone is.
- **Your key is everything.** If it's stolen, your identity is stolen, and you can't move to a new key.
- **Nothing is guaranteed to be deleted.** Anyone can keep a copy of anything.

---

## Try it yourself

You'll need Python 3, which is free from [python.org](https://www.python.org/). Save this as `apollo_play.py` and run it with `python3 apollo_play.py`:

```python
import hashlib

# Lesson 2: fingerprint some raw content
data = b"Hello, Apollo."
cid = hashlib.sha3_512(data).hexdigest().upper()
print("CID: ", cid)

# Lesson 9: where the file would live
print("Path:", f"blobs/{cid[0:2]}/{cid[2:4]}/{cid[4:6]}/{cid[6:]}")

# Lesson 3: the ID and color from a public key
key = "4F2A9C1B7E3D52"  # a real key is 64 characters long
print("ID:   ", f"{key[0:2]}-{key[2:5]}-{key[5:8]}")
print("Color:", "#" + key[8:14])

# Lesson 11: the blob's two shelves in a brand-new filter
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
3. In real life you can't choose your key, because your app makes it randomly. There are 16 × 16 × 16 × 16 × 16 × 16 possible colors. About how many random keys would you need to make to get one with the color `#FF0000`?

<details>
<summary>Challenge answers</summary>

1. Almost all of it. Changing one character scrambles the whole fingerprint.
2. ID `01-234-567`, color `#89ABCD`.
3. There are 16,777,216 possible colors, so about 17 million tries. That's quick for a computer, which is why a matching color proves nothing.

</details>

---

## Final quiz

<details>
<summary><b>1.</b> What does CID stand for, and how is one made?</summary>

Content ID. It's the SHA3-512 hash (fingerprint) of the file's bytes, written in uppercase hex.

</details>

<details>
<summary><b>2.</b> Why can't anyone change a post after it's published?</summary>

Changing even one byte changes its CID, which makes it a different file. It would also break the author's signature.

</details>

<details>
<summary><b>3.</b> What's the difference between a head and a block?</summary>

A head is your current profile. It's found by your key, and the newest one wins. A block is one post. It's found by its CID and never changes.

</details>

<details>
<summary><b>4.</b> Your friend's ID and color look exactly right. Can you be sure it's really them?</summary>

No. Only the full public key proves who someone is.

</details>

<details>
<summary><b>5.</b> Two replies are posted at the same moment. What happens to the thread?</summary>

It gets two tips. The next reply that sees both of them lists both as parents, which merges them back into one.

</details>

<details>
<summary><b>6.</b> True or false: once you delete your post from your own computer, it's gone from Apollo.</summary>

False. Any node can keep a copy, and nothing guarantees that it gets deleted.

</details>

<details>
<summary><b>7.</b> A peer replies <code>HAVE 0000A</code> to a <code>PULL</code>. How many bytes come next?</summary>

10, because `A` in hex is ten.

</details>

<details>
<summary><b>8.</b> The cuckoo filter says "maybe." What do you do?</summary>

Look on the disk to find out for sure.

</details>

<details>
<summary><b>9.</b> Why is a label added to the filter <i>before</i> the blob's file is written?</summary>

So that if the computer crashes in between, the filter only ends up with an extra label, which causes a harmless "maybe." It's never missing a label, so it never wrongly says "no."

</details>

<details>
<summary><b>10.</b> Name two benefits of a network like Apollo.</summary>

Any two of these: you choose what you read, no company can switch it off, you can check files from strangers, nobody can fake your posts, your identity belongs to you, anyone can build an app, it works without the internet, it's just files in folders, identical files are stored once, threads keep merging back together, and threads hold together even when old posts are gone.

</details>

### Can you do these?

- [ ] Explain what a hash is, using the word "fingerprint."
- [ ] Explain why files on Apollo never change.
- [ ] Say what your private key does, and why you should never share it.
- [ ] Draw a thread with two tips, then add a reply that merges them.
- [ ] Explain the difference between `HAVE 00000` and `FAIL`.
- [ ] Explain why "no" from the filter is always true.
- [ ] List three good things and two weak spots of Apollo.

---

## Word list

| Word | What it means |
| --- | --- |
| Blob | Any file named by its CID: posts, follows lists, pictures and text |
| Block | One post |
| Byte | 8 bits, written as 2 hex characters |
| CID | Content ID: a file's SHA3-512 fingerprint, used as its name |
| Ed25519 | The signature system Apollo uses |
| Field | One named piece of information in a JSON object, like `name` or `time` |
| Follows list | The people you follow, with the time of the newest head you'd seen from each one |
| Hash | A fingerprint for data |
| Head | Your current signed profile, found by your public key |
| Hex | A way of writing numbers with 0–9 and A–F |
| JCS | The one exact way to write JSON, so signatures and fingerprints always match |
| JSON | A simple format for labeled information |
| Node | A computer that runs Apollo and stores files |
| Peer | Another node you're talking to |
| Private key | Your secret stamp, used to sign things. Never share it |
| Public key | Your identity on Apollo: 64 hex characters. Share it freely |
| Raw content | Plain bytes, like the text of a post or an avatar picture |
| Root | The first post in a thread. It has no parents, and every reply names it in its `root` field |
| Signature | Proof that you made something and that nobody changed it |
| Tip | A post in a thread that nobody has replied to yet |
| Unix time | The number of seconds since 1 January 1970 |

---

## Read the real spec

Ready for the full details? These are the documents this course is based on:

| Document | Covered in |
| --- | --- |
| [Apollo: format and ideology](docs/Apollo.md) | Lessons 1–8, 12 and 13 |
| [Apollo: file layout](docs/Apollo%20file%20layout.md) | Lesson 9 |
| [Apollo: peer commands](docs/Apollo%20peer%20commands.md) | Lesson 10 |
| [How to build the blob filter](docs/How%20to%20build%20the%20blob%20filter.md) | Lesson 11 |
