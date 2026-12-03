# File System

## Overview

We need to use data structures to organize the data on a disk
- divide disk into fixed-size __blocks__ (usually __4 KB__)
- use portion of disk to store __metadata__
- use portion of disk to store __allocation structures__
- use portion of disk to store __file system information__

## Organization

1. (File System Information) __Superblock:__ Holds file system information such as number of blocks
2. (Allocaiton Structure) __Inode Bitmap:__ Tracks which inodes are in use
3. (Allocation Structure) __Data Bitmap:__ Track which data blocks are in use
4. (Metadata) __Inode Table:__ Holds information about individual files and directories
5. __Data Blocks:__ Hold contents of files and directories

## Inode

Every file system object is represented by a data structure called an __inode__

Contents:
- Mode
- Owner
- Size
- Timestamps
- __Direct Blocks/Pointers:__ Point to data blocks
- __Indirect Blocks/Pointers:__ Point to special data block of pointers (to more data blocks)

## Directories

Contain data in a certain format to describe their directory entries (__dentries__)

| inumber | reclen | strlen | name |
|-|-|-|-|
|5|4|2|`.`|
|2|4|3|`..`|
|12|4|4|`foo`|
|13|4|4|`bar`|
|24|8|7|`foobar`|

## Contiguous Allocation

One way to organize data region is by using contiguous blocks

- __Extents__ describe start and length
- Easy and fast to access and lookup
- Fragmentation 
    - Internal: we may not use a whole block up
    - External: Pockets of unused blocks too small to be allocated
- Difficult to allocate space efficiently

## Linked Allocation

Another way is to use a linked list

- Each block points to the next block
- Poor random access, ignores spatial locality
- Can use file allocation table (FAT) to store links

## Indexed Allocation

Another way is to use pointers to fixed size blocks

This is the inode way: indirect pointers point to indirect blocks of direct pointers to data blocks

- Easy allocation
- Good random access
- Overhead of pointers
- Can have multiple levels of pointers

## Notes for Project 04 - note: may be incomplete

Block Layout:
- Superblock:
    - Magic Number (FS identifier)
    - Number of blocks
    - Number of inode blocks
    - Number of inodes
- Inode Blocks:
    - Ceiling division to calculate how many inode blocks are needed for `N` data blocks
- Data Blocks

`format`
1. Write the Superblock
2. Clear the inode table (fill with `0` to not accidentally read garbage)
    a. Clear the data blocks too (helps when dealing with indirect blocks)

`mount`
1. Read and verify the Superblock
2. Construct the Free Block Array by walking the inode table
    a. `debug()`: 
        ```py
        for inode_block in blocks[1:block.super.inodes]:
            disk_read(disk, inode_block) # Use another block variable!
            for inode in inode_block:
                check if inode is valid (valid bit is 1)
                for direct_pointer in inode:
                    check if direct_pointer is valid
                check if indirect_pointer is valid
                disk_read(disk, indirect_pointer)
                for pointer in indirect_pointer:
                    check if pointer is valid
            
        ```

`read file` given inode number, buffer, offset, length
1. Load inode and check if valid
    a. Compute inode block (`iBlock = iNumber / INODES_PER_BLOCK + 1` - add 1 since block 0 is Superblock)
    b. Compute inode block offset (`iOffset = iNumber % INODES_PER_BLOCK`)
    c. Check valid bit
    d. `Block inode_block = {0}` and `disk_read(disk, iBlock) into inode_block.data`
    e. Copy inode at offset to pointer given to this function: `*inode = inode_block.inodes[iOffset]`
2. Compute logical data block and offset
    a. `data_block = offset / BLOCK_SIZE`
    b. `data_offset = offset % BLOCK_SIZE`
3. Based on logical block, determine direct or indirect
4. Read block
    a. `disk_read(disk, inode.direct[1], block.data)`
5. Copy from block buffer
    a. `memcpy(block.data + ?, buffer + ?, ?)`
6. Repeat until we have read specified length (or reach EOF)


## Practice

For a file system with
- 32-bit block address
- 4 KB block size
- 4 direct pointers / inode
- 1 indirect pointer / inode

```
How big is the largest disk the FS can use?

# of blocks * block size
2^32 * 2^12 = 16 TB
```

```
How big is the largest file the FS can store?

Direct + Indirect
2^2 * 2^12 + 1 * (2^12 / 2^2) * 2^12 = ~4 MB (ignore direct blocks, small enough to not matter)

The (2^12 / 2^2) is the number of pointers per block
```

```
Assuming a disk of 128 GB, how big is the free block bitmap?

Disk Size / Block Size / (bits per Byte)

2^37 B / 2^12 (B / block) = 2^25 blocks

If each block is a bit: 2^25 bits = 2^22 B = 4 KB
```
