# Operating Systems

[← Home](../README.md) · Part A weight: **7.5%**

## Checklist

- [ ] System calls
- [ ] Processes and threads
- [ ] CPU scheduling
- [ ] Synchronisation
- [ ] Deadlocks
- [ ] Paging, segmentation, virtual memory
- [ ] File systems and disk scheduling

## Quick notes

- Threads of a process share code, data and heap; each has its own stack and registers.
- Deadlock needs all four: mutual exclusion, hold and wait, no preemption, circular wait.
- SJF gives the minimum average waiting time when all jobs arrive together.
- Thrashing: more time paging than executing.

## Common traps

- A semaphore is a counter; a mutex has an owner
- Belady's anomaly affects FIFO, not LRU
- Waiting time = turnaround time − burst time

## Practice

**Q1. Bursts 6, 2, 4 arrive together. Average waiting time under SJF?**

- A) 2.67
- B) 4
- C) 6
- D) 8

<details><summary>Answer</summary>

**A.** Order 2,4,6 waits 0,2,6; average 8/3.

</details>

**Q2. Breaking which prevents deadlock through resource ordering?**

- A) Mutual exclusion
- B) Hold and wait
- C) No preemption
- D) Circular wait

<details><summary>Answer</summary>

**D.** A global order makes a cycle impossible.

</details>

**Q3. Page size 4 KB. Offset bits?**

- A) 10
- B) 11
- C) 12
- D) 14

<details><summary>Answer</summary>

**C.** 4096 = 2^12.

</details>

**Q4. Threads of one process do NOT share:**

- A) Heap
- B) Code
- C) Stack
- D) Open files

<details><summary>Answer</summary>

**C.** Each thread has its own stack.

</details>

## Resources

- [OS: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Gate Smashers](https://www.youtube.com/@GateSmashers)
- [Practice MCQs](https://nsctexam.com/nsct-mcqs/operating-systems/)
