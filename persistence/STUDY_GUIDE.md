# Persistence — Study Guide

**Chapters:** 35-51 | **Book Sections:** I/O Devices, Disks, RAID, File Systems, Distributed Systems

---

## Overview

Persistence is the third conceptual piece in OSTEP. It covers how the OS **stores data permanently** — from low-level I/O devices and disk scheduling to file system design, journaling, and distributed file systems.

---

## Key Chapters & Study Areas

### Chapter 35: Dialogue — Persistence
- Conceptual discussion on data persistence

### Chapter 36: I/O Devices
**Key Concepts:**
- I/O Device Architecture: Controller + Media
- Programmed I/O (PIO) — CPU polls device status
- Memory-Mapped I/O — device registers mapped to memory
- Interrupt-driven I/O — device interrupts CPU when ready
- DMA (Direct Memory Access) — device transfers directly to memory
- Polling vs Interrupts tradeoff

**Exam Questions:**
- Compare polling vs interrupt-driven I/O
- What is DMA and why is it important?
- I/O device lifecycle

### Chapter 37: Hard Disk Drives (HDD)
**Key Concepts:**
- HDD Components: Platters, Spindle, Actuator Arm, Read/Write Head
- Geometry: Tracks, Sectors, Cylinders
- Seek Time — moving arm to correct track (dominant factor)
- Rotation Latency — waiting for sector to rotate under head
- Transfer Time — reading/writing data
- Total Access Time = Seek + Rotation + Transfer
- Disk Scheduling Algorithms:
  - FIFO/FCFS — simple, poor performance
  - SSTF (Shortest Seek Time First) — greedy, may starve
  - SCAN (Elevator) — sweeps back and forth
  - C-SCAN — circular sweep, more uniform

**Exam Questions:**
- Calculate total disk access time
- Simulate disk scheduling algorithms
- Compare SSTF vs SCAN vs C-SCAN
- Why is seek time the dominant factor?

### Chapter 38: Redundant Disk Arrays (RAID)
**Key Concepts:**
- RAID = Multiple disks for reliability and/or performance
- RAID Levels:
  - **RAID 0** — Striping (no redundancy, fast)
  - **RAID 1** — Mirroring (full redundancy, expensive)
  - **RAID 4** — Parity disk (single parity, bottleneck)
  - **RAID 5** — Distributed parity (no single bottleneck)
- Block-level Striping — distribute data across disks
- Parity Calculation: P = D0 XOR D1 XOR D2 ...
- Reconstruction from parity
- Write Penalty in RAID 5 (read-modify-write)

**Exam Questions:**
- Calculate usable storage for different RAID levels
- Given a disk failure, reconstruct data using parity
- Compare RAID 0, 1, 4, 5 tradeoffs
- RAID 5 write penalty calculation

### Chapter 39: Files and Directories
**Key Concepts:**
- File = Named collection of bytes
- Directory = File that maps names to inodes
- Inode = Metadata structure (permissions, size, timestamps, block pointers)
- File Operations: open, read, write, close, lseek
- File Descriptor — integer handle to open file
- Working Directory — current location in directory tree
- Hard Link vs Soft Link (Symlink)

**Exam Questions:**
- Difference between hard link and soft link
- What information does an inode contain?
- File descriptor table vs open file table vs inode table

### Chapter 40: File System Implementation
**Key Concepts:**
- File System Layout:
  - Boot Block (superblock)
  - Superblock (file system metadata)
  - Data Blocks (actual file data)
  - Inode Table
- Inode Structure:
  - Direct pointers (typically 12)
  - Single indirect pointer
  - Double indirect pointer
  - Triple indirect pointer
- Directory Implementation: Linear list vs Hash table
- Block Allocation: Bitmaps vs Free Lists

**File Size Calculation:**
```
Max file size = (12 × block_size) + (1 × block_size × entries_per_block)
              + (1 × block_size × entries_per_block²)
              + (1 × block_size × entries_per_block³)
```

**Exam Questions:**
- Calculate maximum file size given inode structure
- Draw inode with direct and indirect pointers
- Trace file read operation through inode
- What is stored in the superblock?

### Chapter 41: Fast File System (FFS)
**Key Concepts:**
- FFS (UFS) — BSD Fast File System
- Cylinder Groups — group blocks to reduce seeks
- Block Size vs Fragment Size tradeoff
- Larger block size → fewer seeks, more internal fragmentation
- Smaller block size → less waste, more seeks
- Placement Policies — keep related data together

**Exam Questions:**
- FFS cylinder group design rationale
- Block size vs fragment size tradeoff

### Chapter 42: FSCK and Journaling
**Key Concepts:**
- File System Consistency Checker (fsck)
- Crash Consistency — what happens if power fails mid-write?
- Journaling = Write-ahead logging for file systems
- Journal Steps:
  1. Write intent to journal
  2. Write data blocks
  3. Write metadata
  4. Mark journal entry as committed
- Write-ahead Logging (WAL) — log before committing
- Ordered Journaling vs Full Journaling vs Writeback Journaling

**Exam Questions:**
- What is crash consistency?
- Journaling steps — what order and why?
- Compare ordered vs full vs writeback journaling
- What does fsck check?

### Chapter 43: Log-structured File System (LFS)
**Key Concepts:**
- LFS — all writes are sequential (append to log)
- Benefits: Fast writes, natural versioning
- Checkpoints — periodic summary of file system state
- Cleaning/Garbage Collection — reclaim space from obsolete blocks
- Segment Summary — track which blocks are valid
- Segment Cleaning — compact valid blocks, reclaim space

**Exam Questions:**
- How does LFS handle writes differently?
- What is the cleaning problem in LFS?
- Compare LFS vs traditional file system for write-heavy workloads

### Chapter 44: Flash-based SSDs
**Key Concepts:**
- Flash Memory Types: SLC, MLC, TLC, QLC
- NAND Flash: Pages (read/write unit), Blocks (erase unit)
- SSD Translation Layer (FTL) — maps logical to physical
- Write Amplification — writing more data than requested
- Garbage Collection in SSDs
- Wear Leveling — distribute writes evenly
- TRIM command — inform SSD of deleted blocks

**Exam Questions:**
- Why can't SSDs overwrite in place?
- What is write amplification?
- Wear leveling — how and why?
- TRIM command purpose

### Chapter 45: Data Integrity and Protection
**Key Concepts:**
- Checksums — detect data corruption
- RAID Checksums — parity for recovery
- End-to-End Checksums (ZFS, Btrfs)
- Data Scrubbing — periodic integrity check

### Chapter 46: Summary — Persistence
- Review of all persistence concepts

### Chapter 47: Dialogue — Distribution
- Conceptual discussion on distributed systems

### Chapter 48: Distributed Systems
**Key Concepts:**
- Distributed System = Multiple computers communicating over network
- Challenges: Partial failure, latency, consistency
- RPC (Remote Procedure Call) — call functions on remote machine
- Stub generation — client and server stubs
- Marshalling/Unmarshalling — serialize/deserialize parameters

### Chapter 49: Network File System (NFS)
**Key Concepts:**
- NFS = Remote file access over network
- NFS v2 vs v3 vs v4
- Stateless Protocol (NFS v2/v3) — server doesn't track client state
- Idempotent Operations — safe to retry
- Mount Protocol — client mounts remote directory
- Caching — client-side cache for performance
- Cache Coherence — close-to-open consistency
- Callback mechanism (NFS v4)

**Exam Questions:**
- Why is NFS stateless? What are the benefits?
- What is idempotence and why is it important?
- NFS caching and consistency model
- Close-to-open consistency — what does it mean?

### Chapter 50: Andrew File System (AFS)
**Key Concepts:**
- AFS = Callback-based distributed file system
- Callbacks — server notifies clients when data changes
- Session Consistency — writes visible after file close
- Whole-file caching — cache entire file locally
- Compare AFS vs NFS tradeoffs

**Exam Questions:**
- AFS callbacks vs NFS polling
- Session consistency vs close-to-open
- When is AFS better than NFS?

### Chapter 51: Summary — Distribution
- Review of distributed systems concepts

---

## 📝 Exam Preparation Checklist

### Must-Know Calculations
- [ ] Disk access time (seek + rotation + transfer)
- [ ] Maximum file size from inode structure
- [ ] RAID usable capacity and parity
- [ ] Disk scheduling algorithm traces

### Must-Know Structures
- [ ] Inode with direct/indirect pointers
- [ ] RAID layouts (0, 1, 4, 5)
- [ ] Disk geometry (tracks, sectors, cylinders)
- [ ] File system layout (boot block, superblock, inode table, data blocks)

### Must-Know Algorithms
- [ ] SSTF, SCAN, C-SCAN disk scheduling
- [ ] Journaling steps
- [ ] LFS segment cleaning

### Must-Know Protocols
- [ ] NFS stateless design
- [ ] AFS callback mechanism
- [ ] NFS consistency models

---

## 🎯 Common Exam Traps

1. **RAID 5 write penalty** — Each write requires 2 reads + 2 writes (read old data, read old parity, write new data, write new parity)
2. **Seek time dominates** — Seek time (~5ms) >> rotation latency (~4ms) >> transfer time
3. **Inode doesn't store filename** — Filename is in directory, not inode
4. **Hard link vs symlink** — Hard link = another name for same inode; Symlink = file containing path to target
5. **Journaling order** — Write intent → Write data → Write metadata → Commit (NOT data first)
6. **SSD can't overwrite** — Must erase entire block before writing; erase is slow

---

## 📚 Related Resources

- [Linux VFS Documentation](https://www.kernel.org/doc/html/latest/filesystems/vfs.html)
- [ext4 Documentation](https://www.kernel.org/doc/html/latest/filesystems/ext4/)
- [NFS RFC](https://tools.ietf.org/html/rfc7530)
