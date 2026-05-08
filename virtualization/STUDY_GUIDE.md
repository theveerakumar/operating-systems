# Virtualization — Study Guide

**Chapters:** 2-24 | **Book Sections:** Intro, Processes, CPU Scheduling, Memory Management

---

## Overview

Virtualization is the first of three conceptual pieces in OSTEP. It covers how the OS creates **virtual abstractions** of physical resources — giving each process the illusion of having its own CPU and its own private memory.

---

## Key Chapters & Study Areas

### Chapter 2: Introduction
- What is an OS? Resource manager + standard library
- Virtualization of CPU and Memory
- Concurrency and Persistence as other two pillars

### Chapter 3: Dialogue — Virtualization
- Conceptual discussion between author and reader
- **Exam Focus:** Why virtualization matters, abstraction benefits

### Chapter 4: Processes
**Key Concepts:**
- Process = running program (memory, registers, open files)
- Process State: Running, Ready, Blocked
- OS Data Structures: Process List, PCB (Process Control Block)
- Context Switch: saving/restoring registers, updating PCB
- System Calls: `fork()`, `exec()`, `wait()`, `exit()`

**Exam Questions:**
- What happens during a context switch?
- Difference between `fork()` and `exec()`?
- Process state transitions diagram

### Chapter 5: Process API
**Key Concepts:**
- `fork()` — creates child process, returns PID to parent, 0 to child
- `wait()` — parent waits for child to complete
- `exec()` family — replaces process image with new program
- `exit()` — terminates process, returns status

**Code Patterns to Know:**
```c
// Fork-Exec-Wait pattern
pid_t pid = fork();
if (pid == 0) {
    // Child
    execvp(argv[0], argv);
} else {
    // Parent
    wait(NULL);
}
```

**Exam Questions:**
- What does `fork()` return to parent vs child?
- Zombie processes — what causes them?
- Orphan processes — what happens to them?

### Chapter 6: Direct Execution
**Key Concepts:**
- User Mode vs Kernel Mode (Privilege Levels)
- Trap/Instruction — transition from user to kernel mode
- System Call Interface
- Limited Direct Execution
- Trap Tables (Interrupt Vector)
- Timer Interrupt — prevents runaway processes
- User/Kernel mode transitions

**Exam Questions:**
- How does the OS regain control from a user process?
- What is a trap? How is it different from an interrupt?
- Explain limited direct execution

### Chapter 7: CPU Scheduling
**Key Concepts:**
- Scheduling Policies: FIFO, SJF, RR
- Performance Metrics:
  - Turnaround Time = T_completion - T_arrival
  - Response Time = T_first_run - T_arrival
- FIFO (First In, First Out) — Convoy effect
- SJF (Shortest Job First) — Optimal for turnaround, requires future knowledge
- SJF with Preemption = STCF (Shortest Time-to-Completion First)
- Round Robin — Time slicing, good for response time

**Exam Questions:**
- Calculate turnaround and response time for given schedule
- Compare FIFO vs SJF vs RR tradeoffs
- When is RR better than FIFO?

### Chapter 8: Multi-Level Feedback Queue (MLFQ)
**Key Concepts:**
- Multiple queues with different priorities
- Rules:
  1. Priority(A) > Priority(B) → A runs
  2. Equal priority → RR
  3. New jobs enter highest priority
  4. Priority boost — all jobs moved to top periodically
  5. After using time quantum, priority drops
- Solves: Response time for short jobs + turnaround for long jobs
- Avoids: Starvation (via priority boost)

**Exam Questions:**
- Trace MLFQ execution for given job set
- What happens without priority boost? (Starvation)
- How does MLFQ handle interactive vs CPU-bound jobs?

### Chapter 9: Lottery Scheduling
**Key Concepts:**
- Each process gets lottery tickets
- Proportional share of CPU = tickets / total_tickets
- Fairness through randomness (law of large numbers)
- Ticket Transfer — process gives tickets to another
- Ticket Inflation — self-regulation (risky)

**Exam Questions:**
- Calculate expected CPU share given ticket distribution
- Compare proportional share vs fairness guarantees

### Chapter 10: Multi-CPU Scheduling
**Key Concepts:**
- Scheduling on Multiple CPUs
- Cache Affinity — keep process on same CPU
- Single Queue Multi-Processor (SQMP) — scalability bottleneck
- Multiple Queue Multi-Processor (MQMP) — load imbalance
- Load Balancing — migration between queues
- Linux CFS (Completely Fair Scheduler)

**Exam Questions:**
- What is cache affinity and why does it matter?
- SQMP vs MQMP tradeoffs
- How does Linux CFS work?

### Chapter 11: Summary — CPU Virtualization
- Review of all scheduling algorithms
- When to use which algorithm

---

## Memory Management (Chapters 12-24)

### Chapter 12: Dialogue — VM
- Conceptual discussion on memory virtualization

### Chapter 13: Address Spaces
**Key Concepts:**
- Address Space = Memory Layout of a Process
- Components:
  - Text (code)
  - Heap (dynamic data, grows up)
  - Stack (local variables, grows down)
- Physical vs Virtual Addresses

**Exam Questions:**
- Draw a process address space diagram
- What happens when heap and stack collide?

### Chapter 14: Memory API
**Key Concepts:**
- `malloc()` / `free()` — dynamic memory allocation
- Memory Leaks — forgetting to free
- Common Bugs:
  - Double free
  - Use after free
  - Buffer overflow

**Exam Questions:**
- What does `malloc()` do internally?
- Identify memory bugs in code snippets

### Chapter 15: Address Translation
**Key Concepts:**
- Base and Bounds Registers
- Relocation — virtual to physical address mapping
- Hardware Support: MMU (Memory Management Unit)
- Protection — kernel mode vs user mode memory access
- Context Switch → Update base/bounds registers

**Exam Questions:**
- Calculate physical address given virtual address + base + bounds
- What happens on out-of-bounds access?
- Why does context switch require updating base/bounds?

### Chapter 16: Segmentation
**Key Concepts:**
- Divide address space into segments: Code, Heap, Stack
- Segment Table: Base + Bounds per segment
- Benefits: Fine-grained protection, less wasted space
- Fragmentation: External fragmentation

**Exam Questions:**
- Calculate address translation with segmentation
- Compare segmentation vs base/bounds

### Chapter 17: Free Space Management
**Key Concepts:**
- Allocation Strategies:
  - Best Fit — smallest free block that fits
  - Worst Fit — largest free block
  - First Fit — first block that fits
  - Next Fit — first fit from last position
- Splitting and Coalescing
- Implicit Free Lists vs Explicit Free Lists
- Buddy Allocator — power-of-2 sizes

**Exam Questions:**
- Simulate allocation with different strategies
- Compare best fit vs first fit tradeoffs
- What is external fragmentation? How to reduce it?

### Chapter 18: Introduction to Paging
**Key Concepts:**
- Paging = Divide memory into fixed-size pages
- Page Table — maps virtual pages to physical frames
- Page Table Entry (PTE): Valid bit, Protection bits, Dirty bit, Referenced bit
- Internal Fragmentation — page size tradeoff
- Linear Page Table — simple but large

**Exam Questions:**
- Calculate physical address given page table
- What is a page fault?
- Page table size calculation

### Chapter 19: Translation Lookaside Buffers (TLB)
**Key Concepts:**
- TLB = Cache for page table entries
- TLB Hit vs TLB Miss
- TLB Miss → Page table walk
- TLB Shootdown — invalidate TLB on context switch
- Associativity: Fully Associative vs Set Associative
- Replacement Policies: LRU, FIFO, Random

**Exam Questions:**
- Calculate effective memory access time with TLB
- What happens on TLB miss?
- TLB shootdown problem and solutions

### Chapter 20: Advanced Page Tables
**Key Concepts:**
- Multi-Level Page Tables — save space for sparse address spaces
- Two-Level Page Table: Page Directory → Page Table
- Inverted Page Tables — one entry per physical frame
- Hashed Page Tables

**Exam Questions:**
- Draw two-level page table structure
- Calculate memory savings with multi-level page tables
- Compare linear vs multi-level vs inverted page tables

### Chapter 21: Swapping — Mechanisms
**Key Concepts:**
- Swap Space — disk area for evicted pages
- Page-out: Move page from RAM to disk
- Page-in: Load page from disk to RAM
- Page Fault Handler
- Demand Paging — load pages only when accessed

**Exam Questions:**
- What happens during a page fault?
- Difference between page fault and segmentation fault

### Chapter 22: Swapping — Policies
**Key Concepts:**
- Replacement Policies:
  - Optimal (MIN) — replace page used farthest in future (theoretical)
  - FIFO — first page in, first out (Belady's anomaly)
  - Random — simple but unpredictable
  - LRU — replace least recently used (good approximation)
  - Clock/Second Chance — approximates LRU
- Working Set Model
- Thrashing — too many page faults, system unresponsive

**Exam Questions:**
- Simulate page replacement with different policies
- What is Belady's anomaly?
- Calculate page fault rate
- What causes thrashing? How to prevent it?

### Chapter 23: Complete VM Systems
- Putting it all together: paging, TLBs, swapping, page tables

### Chapter 24: Summary — VM
- Review of all memory management concepts

---

## 📝 Exam Preparation Checklist

### Must-Know Algorithms
- [ ] FIFO, SJF, STCF, RR scheduling
- [ ] MLFQ rules and tracing
- [ ] Lottery scheduling
- [ ] Best/Worst/First Fit allocation
- [ ] LRU, FIFO, Clock page replacement
- [ ] Two-level page table address translation

### Must-Know Calculations
- [ ] Turnaround time, response time
- [ ] Effective memory access time (with TLB)
- [ ] Page table size
- [ ] Address translation (virtual → physical)
- [ ] Page fault rate

### Must-Know Diagrams
- [ ] Process state transition diagram
- [ ] Address space layout (text, heap, stack)
- [ ] Multi-level page table structure
- [ ] TLB hit/miss flow

---

## 🎯 Common Exam Traps

1. **Fork returns different values** — Remember: parent gets child PID, child gets 0
2. **Belady's anomaly** — FIFO can have MORE page faults with MORE frames
3. **TLB on context switch** — Must flush or use ASIDs
4. **Heap vs Stack growth** — Heap grows UP, Stack grows DOWN
5. **LRU vs Clock** — Clock approximates LRU but uses reference bit

---

## 📚 Related Resources

- [Linux Kernel Memory Management](https://www.kernel.org/doc/html/latest/admin-guide/mm/)
- [xv6 Book — Memory](https://pdos.csail.mit.edu/6.828/2018/xv6/book.pdf)
