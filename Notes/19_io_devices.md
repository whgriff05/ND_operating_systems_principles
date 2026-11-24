# I/O Devices

## Where are we?

Recall our three themes

- __Virtualization__
    - CPU --> Process (Thread)
    - RAM --> Virtual Memory (Address Space)
- __Concurrency__
    - Difficult to keep things synchronized
    - Primatives: Locks, Condition Variables, Semaphores
    - Patterns: Producer-Consumer, Barrier, Throttling, Monitor
- __Persistence__
    - Ensure data remains available

## Memory-Mapped I/O

The OS interacts with an I/O device in the following manner:

The device has some registers (__status__, __command__, __data__) \
Internally, it has some hardware-specific chips, some memory (DRAM/SRAM), and a microcontroller

How do I talk to the device?

```py
while STATUS == BUSY: pass

Write(DATA, data)
Write(COMMAND, command)

while STATUS == BUSY: pass
```

## Protocol to talk with I/O Devices

| Method | Description | Pros | Cons |
|-|-|-|-|
| Programmed I/O (PIO) | OS is directly involved with data movement | Simple and works | Wasting CPU time polling |
| Interrupts | OS issues commands and later handles inerrupts on completion | Allows for overlapping | Might context switch too much; __interrupt storm__ |
| Direct Memory Access (DMA) | OS programs a DMA engine to handle data transfers | Allows for overlapping | Need more hardware, synchronization |

## Device Drivers

To interface with different devices, the OS layers subsystems on top of specific hardware-specific __device drivers__

A large portion of kernel code is device drivers

We can create device drivers as Loadable Kernel Modules, which can be loaded/unloaded at run-time

## Kernel Space

Recall the two kernel organization schemes:
- Monolithic
- Microkernel

Why is monolithic bad in 2026?
- Microkernel has more protection and more reliability (with separate address spaces between the kernel processes)
- Issue: context switches are expensive; more occur in a microkernel

## Geometry of a Hard Disk

- __Platter:__ Magnetic surface on which data is stored
- __Spindle:__ Platters are bound together around this component with a motor
- __Tracks:__ Data is encoded in these concentric circles
- __Disk head:__ This is used to read/write data from/to the platter
- __Disk arm:__ This moves the head to the desired track

## Hard Disk Operations
Since platters are constantly spinning, we need to move the disk arm so the disk head is in the appropriate location

We must account for
- __rotational delay__ (single track latency)
- __seek time__ (moving a disk head from one track to another)
- __settling time__ (time required to guarantee correct location)

## Seek Operation

Steps:
1. Acceleration (disk arm starts moving)
2. Coasting (disk arm at full speed)
3. Deceleration (disk arm slows down)
4. Settling (disk arm positioned over track)

## Disk Scheduling Algorithms

- Shortest Seek Time First (similar to FIFO)
    - Orders queue of I/O requests by track and picks the nearest track to complete first
    - Leads to starvation
- Elevator (similar to Round Robin)
    - Sweep accross disk and service requests as it moves across the tracks
    - Ignores access patterns
- Shortest Position Time First
    - Selects the track with the shortest access time, factoring in seek and rotational time
    - Difficult to implement

## Solid State Drive

Instead of slow spinning platters, we can use fast, non-volatile NAND memory to store data

- (+) Faster
- (+) Energy Efficient
- (-) More Expensive
- (-) Unknown Reliability

Rather than overwrite data, we always write new pages of data and periodically collect any garbage

SSDs also wear level the data, since every individual cell has a limited number of write cycles
- The device provides a logical block address to the OS and associates these LBAs to physical blocks
- The controller then moves data to different physical blocks while maintaining the logical
block address space
- Similar to __virtual memory__
