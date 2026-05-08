# Concurrency — Study Guide

**Chapters:** 25-34 | **Book Sections:** Threads, Locks, Condition Variables, Semaphores, Concurrency Bugs

---

## Overview

Concurrency is the second conceptual piece in OSTEP. It covers how the OS handles **multiple threads of execution** running simultaneously, and the challenges of ensuring correct behavior when they share data.

---

## Key Chapters & Study Areas

### Chapter 25: Dialogue — Concurrency
- Conceptual discussion on concurrent execution

### Chapter 26: Concurrency and Threads
**Key Concepts:**
- Thread = Unit of execution within a process
- Threads share: Memory (heap, globals), Open files
- Threads have: Registers, Stack, Program Counter (private)
- Thread vs Process: Threads share address space, processes don't
- Context Switch between threads is cheaper than between processes
- Thread Control Block (TCB)

**Exam Questions:**
- What do threads share vs what is private?
- Why is thread context switch cheaper than process context switch?
- Thread lifecycle and states

### Chapter 27: Thread API (POSIX Threads / Pthreads)
**Key Concepts:**
- `pthread_create()` — create new thread
- `pthread_join()` — wait for thread completion
- `pthread_exit()` — terminate thread
- `pthread_mutex_t` — mutex lock type
- Race Conditions — outcome depends on thread scheduling order
- Critical Section — code accessing shared data

**Code Patterns to Know:**
```c
void* worker(void* arg) {
    // Thread work
    return NULL;
}

pthread_t t1;
pthread_create(&t1, NULL, worker, NULL);
pthread_join(t1, NULL);
```

**Exam Questions:**
- Identify race conditions in code
- Write thread creation and join code
- What is a race condition? Give an example

### Chapter 28: Locks
**Key Concepts:**
- Mutual Exclusion — only one thread in critical section at a time
- Atomic Instructions (Hardware Support):
  - Test-and-Set (TAS)
  - Compare-and-Swap (CAS)
  - Load-Linked / Store-Conditional (LL/SC)
- Spinlocks — busy wait, wastes CPU
- Mutex — sleep when lock unavailable
- Ticket Lock — FIFO ordering, fair
- Test-and-Test-and-Set — reduce bus traffic

**Implementation Patterns:**
```c
// Test-and-Set Lock
int TestAndSet(int* lock) {
    int old = *lock;
    *lock = 1;
    return old;
}

void lock(int* lock) {
    while (TestAndSet(lock) == 1); // spin
}

void unlock(int* lock) {
    *lock = 0;
}
```

**Exam Questions:**
- Implement a spinlock using Test-and-Set
- Compare spinlock vs mutex
- What is the difference between TAS and CAS?
- Trace ticket lock execution

### Chapter 29: Locked Data Structures
**Key Concepts:**
- Lock-based concurrent data structures
- Linked List with locks
- Coarse-grained vs Fine-grained locking
- Hand-over-Hand Locking — lock each node during traversal
- Performance tradeoffs of different locking granularities

**Exam Questions:**
- Design a thread-safe linked list
- Coarse vs fine-grained locking tradeoffs

### Chapter 30: Condition Variables
**Key Concepts:**
- Condition Variable = synchronization primitive for waiting
- `pthread_cond_wait()` — release lock and sleep
- `pthread_cond_signal()` — wake one waiting thread
- `pthread_cond_broadcast()` — wake all waiting threads
- Always check condition in a while loop (spurious wakeups)
- Mesa vs Hoare semantics

**Classic Problems:**
```c
// Producer-Consumer with CV
pthread_mutex_t lock;
pthread_cond_t cond;
int buffer_full = 0;

// Producer
pthread_mutex_lock(&lock);
while (buffer_full)
    pthread_cond_wait(&cond, &lock);
// produce
buffer_full = 1;
pthread_cond_signal(&cond);
pthread_mutex_unlock(&lock);

// Consumer
pthread_mutex_lock(&lock);
while (!buffer_full)
    pthread_cond_wait(&cond, &lock);
// consume
buffer_full = 0;
pthread_cond_signal(&cond);
pthread_mutex_unlock(&lock);
```

**Exam Questions:**
- Implement producer-consumer with condition variables
- Why check condition in while loop, not if?
- What are spurious wakeups?
- Difference between signal and broadcast

### Chapter 31: Semaphores
**Key Concepts:**
- Semaphore = integer counter + wait/signal operations
- `sem_wait()` (P/down) — decrement, block if < 0
- `sem_post()` (V/up) — increment, wake if <= 0
- Binary Semaphore = Mutex (values 0 or 1)
- Counting Semaphore — allows N concurrent accesses
- Semaphores can replace condition variables

**Classic Problems:**
```c
// Bounded Buffer with Semaphores
sem_t empty, full, mutex;
sem_init(&empty, 0, N);  // N empty slots
sem_init(&full, 0, 0);   // 0 full slots
sem_init(&mutex, 0, 1);  // mutex for critical section

// Producer
sem_wait(&empty);
sem_wait(&mutex);
// produce
sem_post(&mutex);
sem_post(&full);

// Consumer
sem_wait(&full);
sem_wait(&mutex);
// consume
sem_post(&mutex);
sem_post(&empty);
```

**Exam Questions:**
- Implement producer-consumer with semaphores
- Implement readers-writers with semaphores
- Implement dining philosophers with semaphores
- Binary semaphore vs mutex — what's the difference?
- Semaphore initialization values for bounded buffer

### Chapter 32: Concurrency Bugs
**Key Concepts:**
- **Atomicity Violation** — intended atomic operation is interrupted
  - Fix: Add locks around critical section
- **Order Violation** — operations execute in wrong order
  - Fix: Use condition variables or semaphores
- **Deadlock** — circular wait for resources
  - Four Necessary Conditions (Coffman Conditions):
    1. Mutual Exclusion
    2. Hold and Wait
    3. No Preemption
    4. Circular Wait
  - Prevention: Break any of the four conditions
  - Avoidance: Banker's Algorithm
  - Detection: Resource Allocation Graph (cycle detection)
  - Recovery: Kill process, rollback

- **Livelock** — threads keep retrying but make no progress
  - Fix: Random backoff, exponential backoff

**Exam Questions:**
- Identify the bug type in code snippets
- List the four Coffman conditions for deadlock
- How to prevent deadlock?
- Draw a resource allocation graph, detect deadlock
- Deadlock vs Livelock — difference?
- Banker's Algorithm — how does it work?

### Chapter 33: Event-based Concurrency
**Key Concepts:**
- Event Loop — single thread, non-blocking I/O
- `select()` / `poll()` / `epoll()` — wait for events
- Advantages: No locks, no context switches
- Disadvantages: No parallelism, complex code
- Reactor Pattern
- Comparison with thread-based concurrency

**Exam Questions:**
- Compare event-based vs thread-based concurrency
- When is event-based better?

### Chapter 34: Summary — Concurrency
- Review of all concurrency concepts

---

## 📝 Exam Preparation Checklist

### Must-Know Problems
- [ ] Producer-Consumer (with locks + CVs, and with semaphores)
- [ ] Readers-Writers (reader-priority, writer-priority, fair)
- [ ] Dining Philosophers
- [ ] Sleeping Barber

### Must-Know Implementations
- [ ] Spinlock with Test-and-Set
- [ ] Spinlock with Compare-and-Swap
- [ ] Mutex with futex
- [ ] Condition Variable wait/signal
- [ ] Semaphore wait/post

### Must-Know Algorithms
- [ ] Banker's Algorithm (deadlock avoidance)
- [ ] Resource Allocation Graph (deadlock detection)
- [ ] Lock-free data structures

### Must-Know Concepts
- [ ] Race conditions
- [ ] Critical section
- [ ] Mutual exclusion
- [ ] Deadlock prevention/avoidance/detection
- [ ] Livelock
- [ ] Starvation
- [ ] Atomicity vs order violations

---

## 🎯 Common Exam Traps

1. **Condition variable wait releases lock** — `pthread_cond_wait()` atomically releases lock and sleeps
2. **While loop for condition check** — Always use `while`, not `if` (spurious wakeups)
3. **Deadlock vs starvation** — Deadlock = no progress at all; Starvation = some threads never get served
4. **Binary semaphore ≠ mutex** — Mutex has ownership (only locker can unlock), binary semaphore doesn't
5. **Signal vs Broadcast** — Signal wakes one thread; Broadcast wakes all
6. **Four conditions for deadlock** — ALL four must hold simultaneously for deadlock

---

## 📚 Related Resources

- [xv6 Book — Locking](https://pdos.csail.mit.edu/6.828/2018/xv6/book.pdf)
- [Linux Futex](https://man7.org/linux/man-pages/man2/futex.2.html)
- [POSIX Threads Programming](https://computing.llnl.gov/tutorials/pthreads/)
