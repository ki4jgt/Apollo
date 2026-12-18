# How to build the blob filter

Dec 18, 2026 · @Jesse

The blob filter is a small file that answers one question fast: “Do we have this blob?” It can be wrong in only one direction. It may say “maybe” about a blob we don’t have, but it never says “no” about a blob we do have.

## The idea

Think of the filter as a wall of shelves. Each shelf has 4 cubbies, and each cubby can hold one tiny label.

- **We store labels, not blobs.** A label is a short fingerprint of a blob, like initials instead of a whole name. Labels are small, so millions of them fit in a small file.
- **Every blob has two possible shelves.** Its label goes on whichever of the two has room.
- **Checking is quick.** To ask “Do we have this blob?”, look at its two shelves. If its label is there, the answer is “maybe.” If not, the answer is a sure “no.”
- **Why “maybe”?** Two different blobs can have the same label and share a shelf, the way two people can have the same initials. That happens about once in 8,000 checks.

It’s called a cuckoo filter after the cuckoo bird, which pushes other birds’ eggs out of their nests. When both of a blob’s shelves are full, its label pushes another label out, and that label moves to its own other shelf.

## Words you need

| Word | What it means |
| --- | --- |
| Blob | A file stored in `blobs/` |
| CID | A blob’s name: 128 hex characters made by hashing the blob |
| Hex | Writing numbers with 0–9 and A–F. One hex character is 4 bits, so `FFFF` is 65,535 |
| Byte | 8 bits, or 2 hex characters |
| Shelf (bucket) | A group of 4 cubbies. One shelf is 8 bytes |
| Cubby (slot) | Room for one label. One cubby is 2 bytes |
| Label (fingerprint) | A 16-bit number taken from a blob’s CID. 0 means “empty cubby” |
| XOR | A way of combining two numbers bit by bit. Doing it twice with the same number undoes it |
| Mask | A number used with AND to keep only the bits you want |

## The file

The filter lives at `blobs/filter`. It starts with a 16-byte header, and then the shelves follow one after another.

| Bytes | What goes there |
| --- | --- |
| 0–3 | The letters `APCF`, so programs know what this file is |
| 4 | The version number, `1` |
| 5 | The shelf power `n`. The file has 2^n shelves |
| 6–7 | The spare pocket: one label that had nowhere to go, or 0 if empty |
| 8–15 | How many labels are stored, as a whole number |

After the header:

- Shelf number `i` starts at byte `16 + 8 × i`.
- Cubby number `c` (0, 1, 2 or 3) on that shelf starts at byte `16 + 8 × i + 2 × c`.
- Every number in the file is written biggest byte first (big-endian).

A new filter starts with `n = 16`: 65,536 shelves, every cubby set to 0. That makes a file of 524,304 bytes, about half a megabyte, with room for about 250,000 labels. The whole file is a fixed size, so it never needs to move things around.

## Finding a blob’s shelves and label

A CID is already a random-looking jumble of hex, so we can cut pieces off it instead of doing more hashing. First work out the mask: `mask = 2^n − 1`. With `n = 16`, the mask is `FFFF`.

1. **First shelf:** read `CID[0:8]` as a hex number, then AND it with the mask.
2. **Label:** read `CID[8:12]` as a hex number. If it comes out as 0, use 1 instead, because 0 means an empty cubby.
3. **Mixed label:** multiply the label by `5BD1E995` and keep only the lowest 32 bits.
4. **Second shelf:** first shelf XOR (mixed label AND mask).

Step 4 works both ways. If you know either shelf and the label, the same XOR gives you the other shelf. That’s how a label can move to its other shelf without anyone knowing which blob it came from.

### Worked example

The blob `Hello, Apollo.` has a CID that starts `6C4C345CE617…`. With `n = 16`:

| Step | Working | Result |
| --- | --- | --- |
| First shelf | `6C4C345C` AND `FFFF` | `345C` = shelf 13,404 |
| Label | `E617` | 58,903 |
| Mixed label | 58,903 × `5BD1E995`, lowest 32 bits | `D7B7DA63` |
| Second shelf | `345C` XOR (`D7B7DA63` AND `FFFF`) = `345C` XOR `DA63` | `EE3F` = shelf 60,991 |

Check it backwards: `EE3F` XOR `DA63` = `345C`, the first shelf again. Shelf 13,404 starts at byte 107,248 of the file, and shelf 60,991 at byte 487,944.

## Checking, adding and removing

### Checking: “Do we have this blob?”

1. Work out the blob’s label and its two shelves.
2. Look at all 4 cubbies on both shelves, and in the spare pocket (header bytes 6–7).
3. If the label is anywhere there, the answer is “maybe”: now look on the disk. If not, the answer is “no”, and the disk is never touched.

### Adding a blob

Do this *before* writing the blob’s file.

1. If the blob’s file already exists, stop. A blob must never get two labels.
2. Work out the label and both shelves.
3. If either shelf has an empty cubby (a 0), put the label there, add 1 to the count, and you’re done.
4. If both shelves are full, start kicking. Pick one of the two shelves at random. Then repeat these steps up to 500 times:
   1. Pick a random cubby on that shelf and swap your label with the one inside. You’re now holding the kicked-out label.
   2. Work out where the kicked-out label can go: this shelf XOR (its mixed label AND mask).
   3. If that shelf has an empty cubby, put the label there, add 1 to the count, and you’re done.
   4. If not, go to that shelf and kick again.
5. If 500 kicks don’t find room, the filter is full. Put the label you’re still holding in the spare pocket so it isn’t lost, then grow the filter.
6. Now write the blob’s file.

### Removing a blob

Do this *after* deleting the blob’s file.

1. Work out the label and both shelves.
2. Find the label in the first shelf, the second shelf or the spare pocket. Set that one cubby to 0 and subtract 1 from the count. If it’s in more than one place, clear only one.

## Growing the filter

When a label ends up in the spare pocket, the filter is full and needs to grow to twice its size. Growing means building a new filter from scratch, using the blob files on disk.

1. Pause adding and removing blobs. Checking keeps working with the old filter.
2. Make a new file, `blobs/filter.new`, with the shelf power one bigger (`n + 1`) and every cubby set to 0.
3. Go through every blob file in `blobs/`. Its CID is the three folder names and the file name joined together. Add each one to the new filter.
4. Also add the blob you were adding when the filter filled up, because its file hasn’t been written yet.
5. Rename `filter.new` to `filter`. Renaming happens all at once, so no program ever sees half a filter.
6. Start adding and removing blobs again.

The walk only reads names, not what’s inside the files. A store with 10 million blobs takes minutes, not hours. Each new filter is twice as big, so this happens less and less often as the store grows.

## Rules to remember

- **Add the label before writing the file. Remove the label after deleting the file.** If the program crashes in between, the filter has an extra label, which only causes a “maybe.” It is never missing a label, so it never says “no” about a blob we have.
- **Never add a blob that’s already there.** Two labels for one blob would leave one behind when the blob is removed.
- **“No” is always true. “Maybe” means look on the disk.**
- **The blob files are the truth, and the filter is only a shortcut.** If the filter is missing, its first 4 bytes aren’t `APCF`, or its size isn’t `16 + 8 × 2^n` bytes, throw it away and rebuild it from `blobs/`, the same way it grows.
