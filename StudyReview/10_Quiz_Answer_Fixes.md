# Quiz Answers: Missing, Unsure, and Questionable Keys

Only items that had no key, that you marked as unknown or wrong, or whose marked answer disagrees with the textbook. Everything else in `AllQuizzes` matched the book when I checked it. Confidence: **High** = stated in the book; **Medium** = my reasoning from the book.

## Quiz 1 (no key)
| Q | Answer | Why |
|---|---|---|
| 1 | True | firmware bootstrap loads the kernel |
| 2 | True | an OS is a control program (controls execution of user programs) |
| 3 | False | in **symmetric** multiprocessing every processor performs **all** tasks |
| 4 | False | in **asymmetric** multiprocessing each processor is assigned a **specific** task |
| 5 | False | a single-threaded process has one program counter |
| 6 | True | DMA: one interrupt per block |
| 7 | False | in blocking I/O the process waits; "continues in the same program" describes nonblocking |
| 8 | True | asymmetric clustering has a hot-standby host |
| 9 | Medium: "both spatial and temporal locality" | caching relies on both; check your notes |
| 10 | "It can detect errors in a program" | benefits listed in Ch1 are convenience, efficient hardware use, running user programs; the OS does not debug your program (it handles errors at run time) |
| 11, 12, 14, 16, 17 | True | |
| 13 | Virtual memory | |
| 15 | Creation and deletion of **files** | file management, not process management |

## Quiz 3
- **Q10 (Mach):** "All messages have the same priority" (book 3.7.2: messages are delivered reliably and have the same priority; FIFO per sender but no absolute ordering across senders; Mach **is** designed for distributed systems; a full mailbox gives the sender four options, not a mandatory return). **High.**
- Q7: Linux keeps `task_struct` in a **doubly linked list**, so "linked list" is right. **High.**

## Quiz 4
- **Q23 (signal delivery):** the book lists **all four** options: deliver to the thread to which the signal applies, to every thread, to certain threads, or assign one thread to receive all signals for the process. **High.**

## Quiz 6
- **Q10 "Spinlocks are not appropriate for single-processor systems": True.** On a single processor spinning wastes the CPU while the lock holder cannot run; Linux replaces spinlocks with enabling/disabling kernel preemption (book 7.2.2). Your answer "false" is wrong. **High.**
- Q8 (monitor is based on a semaphore implementation): False, a monitor is a language-level ADT. **Medium.**

## Quiz 7
- **Q1:** "masks all interrupts" (Windows on a single-processor system). **High.**
- **Q3 (monitor dining philosophers):** the philosopher eats **after exiting `pickup()` and before entering `putdown()`**, because the state is set to EATING inside the monitor and the eating happens outside it. **Medium.**
- **Q15:** the Java condition-variable `signal()` unblocks the thread that **may be blocked on `await()`** (a signal to a thread that isn't waiting has no effect). **Medium.**
- **Q17:** unverified. The book's reasons for transactional memory/OpenMP: they scale better, and the **developer no longer needs to design lock-based protocols**. Check 7.5.
- **Q20:** memory transaction. **High.** **Q26:** event object → **all** waiting threads; mutex → **one**. **High.**

## Quiz 8
- **Q2 and Q14:** the tables did not make it into the file. Practice the method in `08` section 6 instead.

## Quiz 10
- **Q3 (page fault preceded by TLB miss):** True. **Q4 (reapers):** "They may swap out pages even when there are ample free frames" is the false statement, because reapers run only when free memory is below the minimum threshold. **Q9:** frames end with {1, 2, 3}. **High** (all match your keys).

## Quiz 11
- **Q10 (Solaris swap):** the book says this about **Solaris 1**; later Solaris allocates swap only when a page is forced out. Your key says False; keep that.
- **Q12 (SSD advantages):** SSDs are faster and (usually) more reliable and lower power, but **more expensive** per MB; the option "B and C" depends on the lost letters. **Medium.**

## Quiz 14
- **Q6 (bit vector of a 1 TB disk with 512-byte blocks):** 2^40 / 2^9 = 2^31 bits = 2^28 bytes = **256 MB = 2^8 MB**. The options "28 MB" in your copy are almost certainly **2^8 MB with the superscript lost**, so pick the option that reads "28 MB" (and the "2 MB" marked is wrong). **High** (same method as the book's 32 MB example).
- **Q4 (WAFL):** the book says WAFL is "meant for use as a distributed file system" and serves NFS, CIFS, iSCSI, FTP, HTTP, so your marked answer matches the book.

## Quiz 15
- **Q3 (inodes and vnodes):** the book (15.5) says **vnodes are network-wide unique** file designators and **UNIX inodes are unique only within a single file system**. The option your key marked ("both unique within a single file system only") contradicts that; the matching option is "Vnodes are wide network unique file designators." **High.**
- **Q9:** the NFS protocol does **not** provide concurrency-control mechanisms. **High.**
