# Apollo: file layout

Dec 18, 2026 · @Jesse

All of a node’s data lives in one directory with two children: `heads` and `blobs`. Every file’s path comes from its key or CID, so nothing else is needed to find it.

## Directory tree

The root directory holds two children, and `blobs` also holds the filter.

```
<root>/
  heads/
    AB/CD/EF/<rest of key>     one file per identity
  blobs/
    filter                     tracks which blobs this node holds
    AB/CD/EF/<rest of CID>     one file per blob
```

- Directory and file names are uppercase hex, the same as the keys and CIDs they come from.
- Each of the three directory levels has at most 256 entries (`00` to `FF`).
- `filter` cannot collide with a shard directory, because every shard name is exactly two hex characters.

## Heads

Each identity’s head is one file, found by the identity’s public key `hexKey` (64 uppercase hex characters):

```
heads/{hexKey[:2]}/{hexKey[2:4]}/{hexKey[4:6]}/{hexKey[6:]}
```

For a key beginning `4F2A9C1B…`, the path is `heads/4F/2A/9C/1B…`, with the remaining 58 characters as the file name. A newer head overwrites the file, so a node holds one head per identity.

## Blobs

A blob is any stored content: raw text, JSON included, or any other data a client chooses to store, such as file attachments. Each blob is one file, found by its `CID` (128 uppercase hex characters):

```
blobs/{CID[:2]}/{CID[2:4]}/{CID[4:6]}/{CID[6:]}
```

For example, the blob `Hello, Apollo.` has a CID beginning `6C4C345CE617…`, so its path is `blobs/6C/4C/34/5CE617…`, with the remaining 122 characters as the file name.

A blob’s file holds its bytes exactly, so hashing the file reproduces its path. Blobs never change. A new version is a new blob at a new path.

## Filter

`blobs/filter` is a counting Bloom filter of the blobs this node holds. It is only a shortcut for checking whether a blob is on disk. Its size and internal format are not yet specified.

1. **Writing a blob:** increment the filter first, then write the file.
2. **Removing a blob:** garbage collection decrements the filter only for files it actually deletes.
3. **Overflow:** a counter that reaches its maximum stays there and is never decremented, as in standard counting Bloom filters.

Because the filter is incremented before the file is written, an interrupted write can leave an extra count but never a missing one. The filter can give a false positive but never a false negative.
