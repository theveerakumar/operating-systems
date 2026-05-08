# Practice Exams — Operating Systems

Mock exam questions organized by topic. Based on OSTEP chapters and typical university exam patterns.

---

## Part I: Virtualization

### CPU Scheduling

**Q1.** Given the following processes:

| Process | Arrival Time | Burst Time |
|---|---|---|
| P1 | 0 | 10 |
| P2 | 1 | 3 |
| P3 | 2 | 5 |
| P4 | 3 | 2 |

Calculate turnaround time and response time for:
a) FIFO
b) SJF (non-preemptive)
c) STCF (preemptive SJF)
d) Round Robin (quantum = 2)

**Q2.** Explain the convoy effect. Which scheduling algorithm is most susceptible to it?

**Q3.** Trace MLFQ execution for the following jobs over 20 time units. Use 3 queues, quantum = 4 for Q3, 2 for Q2, 1 for Q1. Priority boost every 10 units.

**Q4.** In lottery scheduling, P1 has 40 tickets, P2 has 30 tickets, P3 has 30 tickets. What is the expected CPU share for each process? What happens if P1 donates 10 tickets to P3?

### Memory Management

**Q5.** Given a system with:
- 32-bit virtual address space
- 4 KB page size
- 2-level page table
- Page directory and page table entries are 4 bytes each

Calculate:
a) Number of bits for page offset
b) Number of bits for first-level index
c) Number of bits for second-level index
d) Size of page table for a process using only 1 MB of memory

**Q6.** A system has a TLB with hit rate of 95%. Memory access time is 100ns. TLB lookup time is 10ns. Calculate effective memory access time.

**Q7.** Given the following page reference string:
`7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1`

With 3 frames, calculate page faults for:
a) FIFO
b) LRU
c) Optimal
d) Clock

**Q8.** Explain Belady's anomaly. Give an example where increasing frames increases page faults with FIFO.

**Q9.** A process has the following segments:
- Text: 64 KB
- Heap: 128 KB (growing)
- Stack: 32 KB (growing)

Total virtual address space = 4 GB. Draw the address space layout.

### Address Translation

**Q10.** Given base = 3000, bounds = 8000. What is the physical address for virtual address 4000? What happens for virtual address 12000?

---

## Part II: Concurrency

### Threading & Locks

**Q11.** What is the output of the following code if both threads execute concurrently without synchronization?

```c
int counter = 0;

void* increment(void* arg) {
    for (int i = 0; i < 100000; i++) {
        counter++;
    }
    return NULL;
}
```

Explain why and how to fix it.

**Q12.** Implement a spinlock using Compare-and-Swap (CAS). Explain the difference between Test-and-Set and CAS.

**Q13.** Compare coarse-grained vs fine-grained locking for a hash table. When would you choose one over the other?

### Condition Variables & Semaphores

**Q14.** Implement the bounded-buffer producer-consumer problem using:
a) Mutex + Condition Variables
b) Semaphores

**Q15.** Why must condition variable checks use `while` instead of `if`? What are spurious wakeups?

**Q16.** Solve the readers-writers problem with reader-priority using semaphores.

**Q17.** Solve the dining philosophers problem without deadlock using semaphores.

### Concurrency Bugs

**Q18.** Identify the bug type and fix:

```c
// Thread 1
lock(&A);
lock(&B);
// critical section
unlock(&B);
unlock(&A);

// Thread 2
lock(&B);
lock(&A);
// critical section
unlock(&A);
unlock(&B);
```

**Q19.** List the four Coffman conditions for deadlock. How can each be broken?

**Q20.** Given the following resource allocation graph, is there a deadlock?

```
P1 → R1 → P2 → R2 → P1
P3 → R3 → P4
```

**Q21.** Compare deadlock vs livelock. Give an example of each.

---

## Part III: Persistence

### Disks & RAID

**Q22.** A disk has:
- 10,000 cylinders
- 400 sectors per track
- 512 bytes per sector
- 8ms average seek time
- 6ms average rotational latency
- 100 MB/s transfer rate

Calculate the time to read a 512 KB file stored contiguously.

**Q23.** Given the following disk requests (cylinder numbers):
`98, 183, 37, 122, 14, 124, 65, 67`

Current head position = 53. Calculate total seek distance for:
a) FCFS
b) SSTF
c) SCAN (moving toward 0)
d) C-SCAN (moving toward highest)

**Q24.** A RAID 5 array has 5 disks, each 1 TB.
a) What is the usable capacity?
b) If disk 3 fails, how is data reconstructed?
c) Calculate the write penalty for a 4 KB write.

### File Systems

**Q25.** An inode has:
- 12 direct pointers
- 1 single indirect pointer
- 1 double indirect pointer
- Block size = 4 KB
- Each pointer = 4 bytes

Calculate the maximum file size.

**Q26.** Explain the difference between a hard link and a soft link. What happens to each when the original file is deleted?

**Q27.** Describe the journaling process for a file write operation. What happens if power fails during:
a) Step 2 (writing data blocks)?
b) Step 4 (committing journal)?

**Q28.** Compare LFS and traditional file systems for:
a) Write-heavy workload
b) Read-heavy workload
c) Random access patterns

### Distributed Systems

**Q29.** Why is NFS stateless? What are the advantages and disadvantages?

**Q30.** Explain close-to-open consistency in NFS. How does it differ from AFS session consistency?

**Q31.** Compare NFS and AFS. When would you choose one over the other?

---

## Part IV: Mixed / Comprehensive

**Q32.** Explain the difference between:
a) Process and thread
b) Mutex and semaphore
c) Hard link and soft link
d) Paging and segmentation
e) FIFO and SJF scheduling
f) RAID 0 and RAID 1
g) Symmetric and asymmetric encryption
h) Polling and interrupts

**Q33.** A system has 3 processes and 3 resources. Draw a resource allocation graph that shows deadlock. Now modify it to show no deadlock.

**Q34.** Design a file system for a camera that writes large video files continuously. Consider block size, allocation strategy, and journaling.

**Q35.** Compare virtual machines and containers in terms of:
a) Isolation
b) Performance overhead
c) Resource utilization
d) Use cases

---

## 📝 Answer Guidelines

When answering exam questions:

1. **Show your work** — For calculations, show each step
2. **Draw diagrams** — For algorithms, draw step-by-step traces
3. **State assumptions** — If unclear, state what you're assuming
4. **Be specific** — "It depends" without explanation earns no points
5. **Time management** — Allocate time proportional to marks

---

## 📊 Difficulty Rating

| Topic | Difficulty | Exam Frequency |
|---|---|---|
| CPU Scheduling | ★★☆☆☆ | ★★★★★ |
| Paging & TLBs | ★★★★☆ | ★★★★★ |
| Locks & CVs | ★★★★☆ | ★★★★★ |
| Semaphores | ★★★★★ | ★★★★☆ |
| File Systems | ★★★☆☆ | ★★★★☆ |
| RAID | ★★☆☆☆ | ★★★☆☆ |
| Disk Scheduling | ★★☆☆☆ | ★★★☆☆ |
| Distributed Systems | ★★★☆☆ | ★★☆☆☆ |
| Security | ★★☆☆☆ | ★★☆☆☆ |
