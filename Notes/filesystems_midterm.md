# Unit 04: Persistence With File Systems

## I/O Devices

### Memory-Mapped I/O

I/O device has some communication connection to OS across normal memory channels.

The device likely has some registers (__status__, __command__, __data__) as well as some hardware chips, some SRAM/DRAM, and a microcontroller

### Protocols

| Method | Description | Pros | Cons |
|-|-|-|-|
| Programmed I/O (PIO) | OS is directly involved with data movement | Simple and works | Wastes CPU time polling I/O device |
| Interrupts | OS issues commands and later handles interrupts based on completion | Allows for overlapping | Might context switch too much causing an *interrupt storm* |
| Direct Memroy Access (DMA) | OS programs a DMA engine to handle data transfers | Allows for overlapping | Needs more hardware and synchronization |

Interfacing with devices typically needs subsystems on top of hardware-specific __device drivers__ \
These can be directly built into the kernel or created as Loadable Kernel Modules (loaded/unloaded at runtime)

### The Hard Disk

- __Platter:__ Magnetic surface on which data is stored
- __Spindle:__ Platters are bound together around this component with a motor
- __Tracks:__ Data is encoded in these concentric circles
- __Disk head:__ This is used to read/write data from/to the platter
- __Disk arm:__ This moves the head to the desired track

Since platters are constantly spinning, we need to move the disk arm so the disk head is in the appropriate location

We must account for
- __rotational delay__ (single track latency)
- __seek time__ (moving a disk head from one track to another)
- __settling time__ (time required to guarantee correct location)

We need to schedule the disk reads/writes to be effective
- Shortest Seek Time First (similar to FIFO)
    - Orders queue of I/O requests by track and picks the nearest track to complete first
    - Leads to starvation
- Elevator (similar to Round Robin)
    - Sweep across disk and service requests as it moves across the tracks
    - Ignores access patterns
- Shortest Position Time First
    - Selects the track with the shortest access time, factoring in seek and rotational time
    - Difficult to implement

### Solid State Drive

We can use fast, non-volatile NAND memory to store data too! \
It's faster and energy efficient, but more expensive and potentially less reliable

They do not overwrite data: they write new pages and periodically collect garbage

SSDs also wear level data, since each cell has limited R/W
- Device provides a logical blcok address to OS and associates the LBA to a physical block
- Controller moves data to different physical blocks while maintaining LBA (like virtual memory)

## RAID and Preventing Data Loss

Drives are slow, are limited, and can fail. To get around this, we combine multiple drives into an array that appears as a virtual disk.

Note that RAID has downsides
- long recovery time
- doesn't detect or handle disk corruption
- not a backup system

### RAID 0 - Striping

Split disks into data blocks, then organize them into rows called __stripes__ across multiple disks

| Disk A | Disk B | Disk C | Disk D |
|-|-|-|-|
|0|2|4|6|
|1|3|5|7|
|8|10|12|14|
|9|11|13|15|

- (+) Performance: I/O in parallel
- (+) Capacity: 100% capacity
- (-) Reliability: None 

### RAID 1 - Mirroring

Mirror data blocks across mutliple disks to add redundancy

| Disk A | Disk B | Disk C | Disk D |
|-|-|-|-|
|0|0|1|1|
|2|2|3|3|
|4|4|5|5|
|6|6|7|7|

- (~) Performance: parallel reads, 2x writes
- (-) Capacity: 50% capacity, 50% backup
- (+) Reliability: 100% copied - can lose up to (certain) half of disks


### RAID 5 - Parity Blocks

Instead of storing a full copy of data, store a parity block serving as an error correction code.

| C0 | C1 | C2 | C3 | Parity |
|-|-|-|-|-|
|0|0|1|1|`XOR (0, 0, 1, 1)` = 0|
|0|1|0|0|`XOR (0, 0, 1, 0)` = 1|

Put blocks across disks, put parity block diagonally on disks

- (~) Performance: parallel reads, multiple writes
- (~) Capacity: `N-1/N` capacity percentage, we lose the ability to use one disk
- (~) Reliability: tolerate one disk loss

### RAID 10 - Striped Mirrors

Create two sub-RAID 1 arrays, then RAID 0 those two sub arrays together.

```
   |--RAID-0--|
 |R1-|      |-R1|
[ ] [ ]    [ ] [ ]
```

- (+) Performance: I/O in parallel
- (-) Capacity: 50% of total drive space
- (+) Reliability: Can tolerating losing half of disks

## File Systems

### Intro

We use a data structure to organize the data on a disk.

1. (File System Information) __Superblock:__ Holds file system information such as number of blocks
2. (Allocation Structure) __Inode Bitmap:__ Tracks which inodes are in use
3. (Allocation Structure) __Data Bitmap:__ Track which data blocks are in use
4. (Metadata) __Inode Table:__ Holds information about individual files and directories
5. __Data Blocks:__ Hold contents of files and directories (__4 KB__)

Inodes hold metadata about files
- Mode
- Owner
- Size
- Timestamps
- __Direct Blocks/Pointers:__ Point to data blocks
- __Indirect Blocks/Pointers:__ Point to special data block of pointers (to more data blocks)

Directories store data in a certain format to describe their "dentries" (directory entries)

### Allocation Strategies

__Contiguous Allocation__
- an __extent__ describes start and length of contiguous block
- fast and easy to access and lookup
- *fragmentation* is present, both internal (not using an entire block) and external (pockets of unused blocks too small)
- difficult to efficiently allocate space

__Linked Allocation__
- use a linked list of blocks pointing to each other
- poor random access (requires traversal) and ignores spatial locality
- can use a file allocation table (FAT) to store links

__Indexed Allocation__
- use pointers to fixed size blocks
- this is the __inode__ method: indirect pointer -> indirect block -> indirect data blocks
- easy allocation and good random access
- overhead of pointers

## Fast File System

__seek()__ is an expensive operation on a file system since data blocks are typically spread across a disk

Solution: organize disk into __block groups__
- Each block group contains a mini-file system (superblock, inode bitmap, data bitmap, inode table, data blocks)

New directory policy: use a block group with a low number of directories and lots of free inodes
New file policy: use a block group that contains files from the same directory
- Large file exception: use up to a threshold within a group before moving to another group

Legacy: Concepts still used in UFS (BSDs) and Ext{2,3} (Linux)

Innovations:
- Sub-blocks
- Parameterized Layout
- Long File Names
- Symbolic Links

## Log-Structured File System

File systems do not take advantage of hardware evolution

Solution: buffer updates into a memory segment, then write to free disk locaiton on full buffer
- Aggregate updates into a __single, efficient__ write
- Never overwrite existing data (copy-on-write)

Copy-on-write needs __garbage collection__ (cleaning up old blocks)
1. Periodically read old segments
2. Determine which blocks are live
3. Write live blocks to new segments

__Inode Map:__ Data is now over all the disk, this data structure maps inode numbers to the physical block

__Checkpoint Region:__ To keep track of these inode maps, we have fixed regions of memory pointing to them

Legacy: Ideas still live on in ZFS, btrfs, APFS

Innovations:
- Heavy emphasis on write buffering
- Copy-on-write
- Older blocks as snapshots

## Crash Consistency

File systems must persist, but some events can lead to inconsistent on-disk structure
- Forced removal
- Power loss
- System crash

File systems have a lack of atomicity
1. Allocate new data block (update __data bitmap__)
2. Write to new data block (update __data block__)
3. Record pointer to new data block (__update inode in inode table__)

What happens when only certain data is written?

| Data Bitmap | Data Block | Inode Table | Consistent? | Outcome | Fixable? |
|-|-|-|-|-|-|
|X|-|-|No|Space Leak|Yes: clear data bitmap -> __data loss__|
|-|X|-|Yes|Data Loss|N/A -> __data loss__|
|-|-|X|No|Garbage|Yes: update data bitmap -> __garbage__|
|X|X|-|No|Space Leak|Yes: clear data bitmap -> __data loss__|
|X|-|X|Yes|Garbage|N/A -> __garbage__|
|-|X|X|No|Optimal|Yes: update data bitmap|

### FSCK (File System Check)

File system checker repairs the file system

1. Superblock: perform sanity checks
2. Free Blocks: scan inodes and pointers to determine which blocks are in use
3. Inode State: Check inode is structurally sound (otherwise clear it)
4. Inode Links: Check reference count of links (dangling inodes move to __lost+found__)
5. Duplicates: Check if multiple inodes point to same block (copy if necessary)
6. Bad Blocks: Check for any bad pointers (clear if bad)
7. Directory Checks: Checks structure and links

`fsck` can move orphaned data to `/lost+found` and it is slow since it checks all inodes

### Journaling

This records all transactions to track changes, then summarizes them into checkpoints

__Data Journaling__
- Use a __write-ahead log__ to record intentions, then perform changes
- Steps
    1. Journal Write: write contents of transaction to log
    2. Journal Commit: write transaction commit to log
    3. Checkpoint: write contents of update to disk

__Metadata Journaling__
- Only journal metadata (since all the data tracking is slow)
- Steps
    1. Data Write: write data to final location
    2. Journal Metadata Write: write metadata changes to transaction block
    3. Journal Commit: write transaction commit block
    4. Checkpoint: write metadata to final location
    5. Free: mark transaction free

__Recovery Chances__ \
If you crash before
- Journal Write completed: skip this transaction, __data loss__
- Journal Commit completed: skip this transaction, __data loss__
- Checkpoint completed: replay transaction, duplication work

### Data Integrity

`fsck` and journaling keep the FS consistent but does nothing to protect data itself from
1. Latent Sector Error: (head crash, cosmic rays, magnets)
    - Data gets modified unexpectedly
    - Use redundancy as a solution
2. Block Corruption: (buggy firmware, transfer errors, silent faults)
    - Requested data is not returned properly
    - Detect and recover issues to find drive before failure

The __checksum__ is the primary method of data integrity
- Each time we record a block to disk, generate and store a checksum
- Each time we are interested in block integrity, we compare stored checksum to computed checksum

We use these checksums to detect corruption
1. every time we read a block
2. periodically checking each block (__scrubbing__)

## Project 04 - Simple File System

`disk.c`
- `disk_open()` opens disk file, truncates it to the requested size, and sets Disk metadata
- `disk_read()` seeks to offset position in disk, then reads `BLOCK_SIZE`
- `disk_write()` seeks to offset position, then writes `BLOCK_SIZE`
- `disk_sanity_check()` determines whether Disk object is valid, whether it has a valid fd, whether block requested is valid, and whether data is valid

`fs.c`
- `fs_debug()` reads superblock, all inodes and their respective direct/indirect blocks
- `fs_format()` writes a superblock and clears all other blocks in a __not-already-mounted disk__
- `fs_mount()` reads superblock, checks validity, copies to FS metadata, then calculates free list in a __not-already-mounted disk__
- `fs_create()` searches for a free inode, clears it, then sets it to valid and writes changes to disk
- `fs_remove()` checks status of inode, frees all indirect and direct blocks, then clears inode and writes changes to disk
- `fs_read()` reads bytes from disk in chunks, going through sequentially each direct and indirect block until length is met
- `fs_write()` writes bytes to disk in chunks, going through sequentially each direct and indirect block until length is met

