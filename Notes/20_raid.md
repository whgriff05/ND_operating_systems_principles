# RAID

Hard drives fail. How do we get around this and prevent data loss?

## Issues with Hard Drives

- Can be slow
- Can be limited capacity
- Can fail

## RAID: Overview

We combine multiple disks into a single array that appears as a virtual disk

- Performance: faster?
- Capacity: bigger?
- Reliability: tolerate failure?

## RAID 0 - Striping

We organize data blocks into rows called __stripes__ and spread these across multiple disks

| Disk A | Disk B | Disk C | Disk D |
|-|-|-|-|
|0|2|4|6|
|1|3|5|7|
|8|10|12|14|
|9|11|13|15|

- (+) Performance: I/O in parallel
- (+) Capacity: 100% capacity
- (-) Reliability: None 

## RAID 1 - Mirroring

We mirror a block across multiple disks to add redunduancy

| Disk A | Disk B | Disk C | Disk D |
|-|-|-|-|
|0|0|1|1|
|2|2|3|3|
|4|4|5|5|
|6|6|7|7|

- (~) Performance: parallel reads, 2x writes
- (-) Capacity: 50% capacity, 50% backup
- (+) Reliability: 100% copied - can lose up to (certain) half of disks

## RAID: Parity

I'm not going to store a copy of data, I'm just going to store a parity block, which
serves as an __error correction code__

| C0 | C1 | C2 | C3 | Parity |
|-|-|-|-|-|
|0|0|1|1|`XOR (0, 0, 1, 1)` = 0|
|0|1|0|0|`XOR (0, 0, 1, 0)` = 1|

## RAID 5 - Parity Blocks

Requires at least 3 disks, and rotates the parity across each disk in the array

Put blocks across disks, put parity block diagonally on disks

- (~) Performance: parallel reads, multiple writes
- (~) Capacity: `N-1/N` capacity percentage, we lose the ability to use one disk
- (~) Reliability: tolerate one disk loss

## RAID 10 - Striped Mirrors

Create two sub-RAID arrays, then RAID those two sub-arrays \
Each sub-array is RAID 1, then those two sub-arrays are RAID 0'ed together

```
   |--RAID-0--|
 |R1-|      |-R1|
[ ] [ ]    [ ] [ ]
```

- (+) Performance: I/O in parallel
- (-) Capacity: 50% of total drive space
- (+) Reliability: Can tolerating losing half of disks

## RAID warnings

RAID is a great way to build faster, bigger, and more reliable storage systems BUT
- recovery time is arduous
- doesn't handle disk corruption (or even detect it)
- not a backup system
