# Fast File System and Log-structured File System

## Fast File System (FFS)

Problem: a hard drive is not like random access memory; __seek__ is an expensive operation
- Data blocks could be spread out all over disk (not contiguous)

Solution: make file system aware of disk by organizing disk into __block groups__
- Each block group contains all necessary file system structures (think mini file systems)
    - Multiple copies of the Superblock
    - Per-group Inode Bitmap (keep track of which inodes are available)
    - Per-group Data Bitmap (keep track of which data blocks are available)
    - Inode table
    - Data blocks

### FFS Policies and Heuristics

- __Directory:__ Use block group with low number of directories and lots of free inodes
- __File:__  Allocate data blocks in the same block group as inode and place files from same directory in same group
    - For large files, only use up to a threshold within a group before moving to another group

### Legacy

FFS concepts are still used in __UFS__ (BSDs) and __Ext{2,3}__ (Linux)
- Slowly been replaced by B+-Tree based file systems

Innovations:
- Sub-blocks
- Parameterized Layout
- Long file names
- Symbolic links

## Log-Structured File System (LFS)

Problem: File systems do not take advantage of evolution in hardware resources
- Larger main memory
- Sequential I/O better than Random I/O

Solution: __Buffer__ updates into a __memory segment__ and then writes it to free location on disk when full
- Aggregate updates into a __single, efficient__ write
- Never overwrite data, always create new blocks (copy-on-write)

### Garbage Collection

Never overwriting existing data leads to the problem of dealing with __garbage__ (old blocks)

1. Periodically read old segments
2. Determine which blocks are live
3. Write the live blocks to new segments

### IMAP and CR

__Inode Map:__ Because data is now all over the disk, we need a data structure to map our inode numbers to the physical block

__Checkpoint Region:__ To keep check of these inode maps, we have fixed regions of memory that point to them

### Legacy

LFS was an implementation failure, but the ideas live on in new modern file systems
- ZFS
- btrfs
- APFS

Innovations
- Heavy emphasis on write buffering
- Uses __copy-on-write__
- Can use older blocks as snapshots
