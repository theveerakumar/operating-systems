# Operating Systems: Three Easy Pieces (OSTEP) — Study Guide

Complete study companion for **Operating Systems: Three Easy Pieces** by Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau.

Reference: https://pages.cs.wisc.edu/~remzi/OSTEP/

---

## Book Structure

The book is organized around three conceptual pieces:

| Part | Chapters | Focus |
|---|---|---|
| **Virtualization** | 1-24 | CPU, processes, memory, address spaces, paging |
| **Concurrency** | 25-34 | Threads, locks, condition variables, semaphores, bugs |
| **Persistence** | 35-51 | I/O, disks, RAID, file systems, distributed systems |
| **Security** | 52-57 | Authentication, access control, cryptography |
| **Appendices** | — | Virtual machines, monitors, lab tutorials |

---

## Quick Navigation

### 📖 Part I: Virtualization
- [Processes & APIs](virtualization/processes/) — Ch 4-6
- [CPU Scheduling](virtualization/scheduling.md) — Ch 7-11
- [Memory Management](virtualization/memory-management/) — Ch 12-24
- [Virtual Machines](virtualization/virtual-machines/) — Appendix

### 🔒 Part II: Concurrency
- [Threading & APIs](concurrency/threading/) — Ch 26-27
- [Locks & Synchronization](concurrency/locks-synchronization/) — Ch 28-31
- [Concurrency Bugs](concurrency/concurrency-bugs/) — Ch 32-33

### 💾 Part III: Persistence
- [I/O & Disks](persistence/io-devices/) — Ch 36-38
- [File Systems](persistence/file-systems/) — Ch 39-46
- [Distributed Systems](persistence/distributed-systems/) — Ch 47-51

### 🛡️ Part IV: Security
- [Security](security/) — Ch 52-57

### 📝 Practice
- [Practice Exams](practice-exams/) — Mock exam questions by topic

---

## How to Use This Guide

1. **Read the chapter** from OSTEP first
2. **Review the study guide** for that topic — highlights exam-critical concepts
3. **Attempt practice questions** in `practice-exams/`
4. **Deep-dive sub-repos** for complex topics (e.g., paging, locks, file systems)
5. **Review exam tips** at the bottom of each study guide

---

## Exam-Focused Study Strategy

### High-Yield Topics (Most Frequently Tested)

| Topic | Chapters | Exam Weight |
|---|---|---|
| CPU Scheduling (MLFQ, Lottery, Multi-CPU) | 7-10 | ★★★★★ |
| Paging & TLBs | 18-21 | ★★★★★ |
| Locks (Test-and-Set, Compare-and-Swap) | 28 | ★★★★★ |
| Condition Variables & Semaphores | 30-31 | ★★★★☆ |
| File System Implementation | 40-42 | ★★★★☆ |
| RAID Levels | 38 | ★★★★☆ |
| Address Translation & Segmentation | 15-16 | ★★★★☆ |
| Concurrency Bugs (Deadlock, Race Conditions) | 32 | ★★★★☆ |

### Study Order (Recommended)

1. Processes → CPU Scheduling → Memory API → Address Translation
2. Paging → Swapping → Virtual Machines
3. Thread API → Locks → Condition Variables → Semaphores
4. Disks → RAID → File System Implementation → Journaling
5. Distributed Systems → NFS → AFS
6. Security

---

## Prerequisites

- **C Programming Language** — Kernighan & Ritchie
- **APUE** — Advanced Programming in the UNIX Environment
- Basic data structures and algorithms

---

## Additional Resources

- [OSTEP Homework Simulators](https://github.com/remzi-arpacidusseau/ostep-code)
- [OSTEP Projects](https://github.com/remzi-arpacidusseau/ostep-projects)
- [xv6 Labs](https://github.com/remzi-arpacidusseau/ostep-projects)
- [HackTricks](https://book.hacktricks.xyz/)
- [Linux Kernel Development](https://www.kernel.org/doc/html/latest/)

---

> ⚠️ These notes are for educational purposes. Always verify with the official OSTEP text.
