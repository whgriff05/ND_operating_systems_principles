# Crash Consistency and Data Integrity

The file system must __persist__, that is, be accessible in the future. Unfortunately,
some events can lead to inconsistent on-disk structures.
- Forced removal
- Power loss
- System crashes

## Lack of Atomicity

Suppose we want to append to an existing file. 

We need the following:
1. Allocate new data block (Update Data Bitmap)
2. Write to the new data block (Update Data Block)
3. Record pointer to new data block (Update Inode in Inode Table)

## Scenarios

What happens when only certain data is written?

| Data Bitmap | Data Block | Inode Table | Consistent? | Outcome | Fixable? |
|-|-|-|-|-|-|
|X|-|-|No|Space Leak|Yes: clear data bitmap -> __data loss__|
|-|X|-|Yes|Data Loss|N/A -> __data loss__|
|-|-|X|No|Garbage|Yes: update data bitmap -> __garbage__|
|X|X|-|No|Space Leak|Yes: clear data bitmap -> __data loss__|
|X|-|X|Yes|Garbage|N/A -> __garbage__|
|-|X|X|No|Optimal|Yes: update data bitmap|

File systems are about __self-preservation__ in order to be persistent

## FSCK (File System Check)

We use the file system checker to repair the file system

1. Superblock: perform sanity checks
2. Free Blocks: scan inodes and pointers to determine which blocks are in use
3. Inode State: Check inode is structurally sound (otherwise clear it)
4. Inode Links: Check reference count of links (dangling inodes move to __lost+found__)
5. Duplicates: Check if multiple inodes point to same block (copy if necessary)
6. Bad Blocks: Check for any bad pointers (clear if bad)
7. Directory Checks: Checks structure and links

`fsck` can move orphaned data blocks to `/lost+found`

`fsck` is slow since it needs to check __all inodes__

## Journaling

Use a money balancing example

```
+ $200  # Money from job
- $100  # Buying gifts
+ $ 50  # Christmas money from grandma
======
  $150  # Summarize transactions into checkpoint
```

This optimization compared to `fsck` is recording transactions to track changes, then periodically
summarize them into checkpoints

## Data Journaling

To speed up file system checking, we can use a __write-ahead log__ to record our intentions, then perform those changes.

1. __Journal Write:__ Write contents of transaction to log
2. __Journal Commit:__ Write transaction commit to log
3. __Checkpoint:__ Write contents of update to disk

## Metadata Journaling

Data journaling is slow, so instead we journal only the metadata

1. __Data Write:__ Write data to final location
2. __Journal Metadata Write:__ Write begin transaction block
3. __Journal Commit:__ Write transaction commit block
4. __Checkpoint:__ Write metadata to final location
5. __Free:__ Mark transaction free

## Journaling Recovery

If you crash before
- Journal Write completed: skip this transaction, __data loss__
- Journal Commit completed: skip this transaction, __data loss__
- Checkpoint completed: replay transaction, duplication work

One thing to note: the journal __is also on disk...__

## Data Integrity's Problem

While `fsck` and `journaling` keep the file system consistent, it doesn't protect data integrity itself

1. __Latent Sector Error__: (from head crash, cosmic rays, magnets)
    - Data gets modified unexpectedly
    - Use redundancy
2. __Block Corruption:__ (from buggy firmware, transfer errors, silent faults)
    - Requested data is not returned properly
    - Detect and recover issues

Although rare, these events occur, so file systems should be concerned about this

## The Checksum

The primary method of data integrity is computing the __checksum__ of each block
- Each time we record a block to disk, generate and store a checksum
- Each time we are interested in a block's integrity, we can compare stored checksum to computed checksum

## Scrubbing

Once we have these checksums, we need to use them to detect corruption

1. We can check the checksum every time we read a block
2. We can periodically scan the file system and check every block (__scrubbing__)
