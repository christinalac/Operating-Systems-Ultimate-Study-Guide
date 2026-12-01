# Chapters 6–10: Synchronization, Deadlocks, Memory

Covers Test 2 (Parts 3–4) and the "overall OS concepts" portion.

---

## Chapter 6: Synchronization Tools

### Race condition and the critical-section problem
- **Race condition**: several processes/threads access shared data concurrently and the result depends on the order of access.
- `count++` and `count--` are **not atomic** (load, modify, store). Two threads doing `x = x + 1` with x = 5 can leave x as **6 or 7**.
- **Critical section** = code that touches shared data. Structure: `entry section → critical section → exit section → remainder section`.
- **Requirements for a correct solution (exam: define the problem and the requirements):**
  1. **Mutual exclusion**: only one process at a time in its critical section.
  2. **Progress**: if no process is in its critical section, only processes that want in take part in deciding who goes next, and the decision cannot be postponed forever.
  3. **Bounded waiting**: there is a limit on how many times others can enter after a process has requested entry (no starvation).
- "Scheduling" is **not** one of the requirements (exam multiple choice).
- **Preemptive kernel** (may preempt in kernel mode): harder to design (race conditions on kernel data) but more responsive and **better for real-time**. **Nonpreemptive kernel**: free of race conditions on kernel data, but can hold the CPU too long.

### Software and hardware solutions
- **Peterson's solution** (two processes): shared `boolean flag[2]` and `int turn`. Process i sets `flag[i] = true; turn = j;` and waits `while (flag[j] && turn == j);`. Proves all three requirements, but **does not work reliably on modern hardware** because of instruction reordering.
- **Memory barriers** force other processors to see memory changes.
- **Hardware instructions** (atomic): `test_and_set()` and `compare_and_swap()` (CAS). **Atomic variables** are built on CAS.
- Under **low to moderate contention** CAS-based (lock-free) solutions are faster; under **very high contention**, traditional synchronization (mutex/semaphore) becomes faster.
- **Mutex lock**: `acquire()` and `release()`; a boolean `available`. Simple implementation uses **busy waiting** = **spinlock**. Spinlocks are good on multiprocessors when the lock is held for a short time (no context switch needed) and **not appropriate on a single-processor system**.
- **Semaphore** `S` = integer accessed only via atomic `wait()` (P) and `signal()` (V).
  - **Counting semaphore**: value over an unrestricted domain, **initialized to the number of resources available**.
  - **Binary semaphore**: 0 or 1, behaves like a mutex; **initialize to 1** when used as a mutex lock.
  - Without busy waiting: `wait()` puts the process on a **waiting queue** and blocks; `signal()` removes one and wakes it.
  - Mutex locks and counting semaphores are **not** the same thing (a semaphore can be used for ordering and counting resources).
- **Monitor**: abstract data type; only one process active inside at a time (implicit mutual exclusion). **Condition variables** `x.wait()` (suspends) and `x.signal()` (resumes one waiting process). Monitors are a language-level construct, not "based on semaphore implementation" in a defining sense (quiz T/F: False). A thread waits for a condition inside a monitor using a **condition variable**.
- **Liveness failures**: **deadlock** (waiting forever for an event only another waiting process can cause), **starvation/indefinite blocking**, **priority inversion** (high-priority process waits for a low one holding a lock; fix with **priority inheritance**). Deadlock does not imply starvation, and the reverse is not necessarily true.

---

## Chapter 7: Synchronization Examples

### Classic problems (exam: write the partial solution, see `07`)
**Bounded buffer**: semaphores `mutex = 1`, `empty = n`, `full = 0`. Producer: `wait(empty); wait(mutex); add; signal(mutex); signal(full)`. Consumer: `wait(full); wait(mutex); remove; signal(mutex); signal(empty)`.
- Swapping the order of `wait(empty)` and `wait(mutex)` can **deadlock**: a producer holding `mutex` would wait forever on `empty` when the buffer is full, and no consumer could get `mutex` to free a slot.
- Works with several producers and consumers because `mutex` guards the buffer.

**Readers–writers**: shared data set; many readers may read at once, a writer needs exclusive access.
- **First** readers–writers problem: no reader waits unless a writer already has access. **Writers may starve**.
- **Second**: once a writer is ready it writes as soon as possible. **Readers may starve**.
- Fairness vs. throughput (Midterm 2): allowing readers in whenever others are reading maximizes **concurrency/throughput** but lets a stream of readers **starve writers**. Making a waiting writer block new readers prevents writer starvation (more **fair**) but reduces reader concurrency and total throughput, and can starve readers. A solution that avoids starvation and still allows some concurrency among readers **is possible** (e.g., FIFO ordering).
- A **reader–writer lock** is useful when there are many more readers than writers (more concurrency) or when processes can be classified as only reading or only writing.

**Dining philosophers**: represents a class of problems in which several processes must share several resources (deadlock-free, starvation-free allocation).
- Semaphore solution (one semaphore per chopstick) can **deadlock** if all pick up their left chopstick at once.
- Fixes: allow at most n−1 philosophers to sit; pick up both chopsticks only if both are available (critical section); **asymmetric**: odd picks left then right, even picks right then left; **resource ordering** (number resources and always take the lower first).
- **Monitor solution**: philosopher states THINKING, HUNGRY, EATING; a philosopher eats only if neighbors are not eating. It is **deadlock-free** but a philosopher can **starve**.
- Your Midterm 2 console-and-controller question is the same idea. Resources = controllers, processes = pairs/students. The deadlock-free approach is a total ordering of resource acquisition, or allowing only n−1 users into the contention at a time. With fewer resources than needed (e.g., three controllers), the ordering/limit still guarantees at least one finishes and frees resources.

### Synchronization in the kernel and APIs
- **Windows**: on a **single-processor** system the kernel **masks interrupts** while it accesses a global resource; on multiprocessor it uses **spinlocks**, and a thread holding a spinlock is never preempted (the kernel never preempts a thread holding a spinlock). **Dispatcher objects** (mutex, semaphore, event, timer) can be **signaled** or **nonsignaled**. When an object becomes signaled: a **mutex** releases **one** waiting thread to ready; an **event** object releases **all** waiting threads. **Critical-section objects** are user-mode: they spin first and only enter the kernel when contended (so no kernel intervention when uncontended).
- **Linux**: atomic integers, spinlocks, mutex locks, semaphores; reader-writer variants; on a single processor spinlocks are replaced with enabling/disabling kernel preemption.
- **POSIX**: mutex locks (`pthread_mutex_*`), semaphores (named: shared by unrelated processes; unnamed: must be placed in shared memory), condition variables. A thread must hold the mutex when calling `pthread_cond_wait()`, and `pthread_cond_wait()` **releases the mutex** while waiting and reacquires it before returning. `pthread_cond_signal()` does **not** release the mutex (the signaler must unlock afterwards).
- **Java**: `synchronized` methods, `wait()` (releases the object lock, blocks, joins the **wait set**) and `notify()` (moves a thread from the wait set to the **entry set**), reentrant locks, semaphores, and condition variables (**named** condition variables via a ReentrantLock). Calling a synchronized method blocks only if the lock is owned by another thread, **not always**.
- **Alternatives**: **transactional memory** (a *memory transaction* is a sequence of read-write operations that are atomic; **STM** in software, **HTM** in hardware needs changes to cache hierarchy/coherence protocols; good for multicore), **OpenMP** (`#pragma omp critical`; critical sections need not be uniquely named), **functional languages** (no mutable state, no race conditions). These scale better than locks as thread counts rise and avoid deadlock, though developers still must identify what the critical region is.

---

## Chapter 8: Deadlocks

- **Deadlock**: every process in a set is waiting for an event that only another process in the set can cause.
- **Four necessary conditions (all must hold):**
  1. **Mutual exclusion**: at least one resource held in a nonsharable mode.
  2. **Hold and wait**: a process holds at least one resource while waiting for another.
  3. **No preemption**: a resource can be released only **voluntarily** by the process holding it.
  4. **Circular wait**: P0 waits for P1 … Pn waits for P0. (Circular wait **implies** hold and wait.)
  - Exam "sufficient conditions" wording: all four together make deadlock possible. For resources with a **single instance each**, a **cycle** in the resource-allocation graph is necessary **and sufficient**; with multiple instances, a cycle is only necessary.

### Resource-allocation graph (RAG)
- Nodes: processes (circles), resource types (rectangles with dots for instances). **Request edge** P → R. **Assignment edge** R → P. **Claim edge** (dashed) P → R = may request in the future (used for avoidance).
- No cycle ⇒ no deadlock. Cycle with single instances ⇒ deadlock. Cycle with multiple instances ⇒ **possible** deadlock (check whether any process outside the cycle can release an instance).

### Handling methods
1. **Ignore** (ostrich algorithm; Linux/Windows do this; programmers must avoid it).
2. **Prevent**: make at least one of the four conditions impossible.
3. **Avoid**: use advance information about maximum needs to stay in a safe state.
4. **Detect and recover**.
- A system **never** enters deadlock if it uses **avoidance** (or prevention).

### Prevention
| Condition attacked | Method | Problem |
|---|---|---|
| Mutual exclusion | make resources sharable (read-only files) | some resources are inherently nonsharable (mutex) |
| Hold and wait | request all resources before starting, or request only when holding none | low utilization, starvation |
| No preemption | if a request can't be granted, release held resources; or preempt from a waiting holder | works for CPU registers, memory, database transactions; **not** for mutex locks and semaphores |
| Circular wait | **impose a total ordering** of resource types; request in increasing order | **the only practical approach**; programmers must follow the order (example: lock-order witness in Linux/Solaris) |

### Avoidance
- **Safe state**: there exists a **safe sequence** <P1…Pn> where each Pi's remaining need can be met by Available plus resources held by earlier Pj. **Unsafe state** ≠ deadlock, but it may lead to one. Safe ⇒ no deadlock.
- If the sum of needs for a resource exceeds what's available, the state is **not necessarily** unsafe (False in quiz).
- RAG algorithm for single instances (convert a request edge to assignment edge only if no cycle).
- **Banker's algorithm** (multiple instances) — exam: name the data structures and algorithms. With `n` processes and `m` resource types:

| Structure | Size | Meaning |
|---|---|---|
| **Available** | vector m | free instances of each resource |
| **Max** | n × m | maximum demand of each process |
| **Allocation** | n × m | instances currently allocated |
| **Need** | n × m | `Need = Max − Allocation` (remaining possible requests) |

**Safety algorithm** (is the state safe?): 
1. `Work = Available`, `Finish[i] = false` for all i.
2. Find i with `Finish[i] == false` and `Need[i] ≤ Work`. If none, go to 4.
3. `Work = Work + Allocation[i]`, `Finish[i] = true`; go to 2.
4. If `Finish[i] == true` for all i the state is **safe**.
Cost is O(m × n²).

**Resource-request algorithm** (can Request[i] be granted?):
1. If `Request[i] ≤ Need[i]` go to 2, else error (exceeded maximum claim).
2. If `Request[i] ≤ Available` go to 3, else Pi must wait.
3. Pretend to allocate: `Available −= Request[i]; Allocation[i] += Request[i]; Need[i] −= Request[i]`. Run the safety algorithm. If safe, grant; if unsafe, Pi waits and the old state is restored.
(Worked example in `08`.)

### Detection and recovery
- **Single instance**: maintain a **wait-for graph** (remove resource nodes from the RAG; edge Pi → Pj means Pi waits for Pj). **A cycle = deadlock.** Searching for a cycle costs O(n²).
- **Several instances**: similar to the safety algorithm using **Available, Allocation, Request** matrices; Finish[i] is set true if Allocation[i] = 0; find i with `Request[i] ≤ Work`; any process left with Finish = false is deadlocked. O(m × n²).
- When to run it: after every request that can't be granted immediately (finds the cause) vs at intervals (e.g., when CPU utilization falls below 40%) — trade-off in overhead.
- **Recovery**: 
  - *Process termination*: abort all deadlocked processes (expensive), or abort one at a time until the cycle breaks (overhead of re-running detection). Recovery works best when **a single process** can be identified whose termination breaks the circular wait. 
  - *Resource preemption*: select a **victim** (minimize cost), **rollback** the victim to a safe state, and prevent **starvation** (the same process always chosen) by counting rollbacks in the cost.
- **John and Jane want to drive the Corvette** (Midterm 2 Spring 2025; the keys are in a bowl by the door). Answer by naming the four conditions in this story: **mutual exclusion** (only one person can drive the car, and a key can be held by one person at a time); **hold and wait** (John holds one needed item, for example a key, while waiting for another that Jane holds); **no preemption** (neither can force the other to give up what they hold); **circular wait** (John waits for what Jane holds, and Jane waits for what John holds). If both grab one of two things the drive requires and neither lets go, they wait forever. ⚠ Your scanned answer was only partly readable, so match it to the exact setup in the exam wording.

---

## Chapter 9: Main Memory

### Basics
- The CPU can access only registers and main memory directly. **Base register** (smallest legal physical address) and **limit register** (size of range) protect processes: CPU checks every user-mode address against `base ≤ addr < base + limit`; otherwise trap to the OS.
  - Example: base 12345, limit 1000 → legal range 12345 to 13344. 12500 is legal. 12200, 12344, and 13346 trap.
- **Logical (virtual) address** (generated by CPU) vs **physical address** (seen by memory). The **MMU** is hardware that translates logical to physical at run time (with a relocation register); the program never sees physical addresses.
- **Address binding** can happen at **compile time**, **load time** or **execution time**; execution-time binding needs MMU hardware.
- Dynamic loading (routine loaded only when called); dynamic linking and shared libraries.

### Contiguous allocation
- Variable partitions; **first fit** (first hole big enough), **best fit** (smallest adequate hole), **worst fit** (largest hole). First and best are better than worst in time and utilization.
- **External fragmentation**: free memory exists in total but not contiguous. **Internal fragmentation**: allocated block bigger than requested; unused memory inside the block. **50-percent rule**: with first fit, about 1/3 of memory may be unusable. **Compaction** reduces external fragmentation (needs run-time binding).
- Which have **external** fragmentation: **contiguous allocation / dynamic partitions** and **segmentation**. **Paging** has **no external fragmentation** but has **internal** (average half a page per process). Demand paging: same as paging.

### Paging
- Physical memory divided into fixed-size **frames**; logical memory into same-size **pages** (page size is a power of 2, typically 4 KB). Logical address = **page number p** (index into page table) + **page offset d**. Frame number + offset = physical address.
- With a 2^m-byte address space and 2^n-byte pages: page number has m − n bits, offset has n bits.
- **Page table**: per process, stored in main memory; PTBR points to it; per-entry: frame number, **valid–invalid bit**, protection bits (read-only/read-write/execute), plus in virtual memory a dirty (modified) bit and reference bit. **Number of entries = number of pages in the virtual address space** (2^(m−n)), not the number of frames.
- **Frame table**: one entry per physical frame; records whether it is **free or allocated** and, if allocated, to which page of which process (so it has the totals and which are allocated/free).
- A page table does **not** need to store a length per page for protection: pages are all one fixed size, so the frame number plus offset suffices. Protection comes from the valid bit, protection bits and the **page-table length register (PTLR)**. (Contrast with segments, which are variable-length.)
- **Shared pages**: **reentrant (read-only) code** can be shared among processes (reentrant code **can** be shared).
- **TLB**: small fast associative hardware cache of page-table entries (key = page number, value = frame number); typically 32–1,024 entries. Hit → frame immediately. Miss → read page table in memory (extra access), load entry into TLB (replacement policy LRU/random/round robin; some entries wired down).
  - **Effective access time (EAT)** = hit ratio × (TLB time + memory time) + (1 − hit ratio) × (TLB time + page-table accesses × memory time + memory time).
  - **ASID** (address-space identifier) tags each entry with the process; protects address spaces and lets entries of several processes live in the TLB. **Without ASIDs the TLB must be flushed on a context switch** (otherwise the new process could use old translations). The TLB is a **cache of page-table entries**; it doesn't have a 1:1 match with page-table entries (it's much smaller).
  - **TLB reach** = number of TLB entries × page size.
- **Hierarchical (multilevel) page tables**: page the page table (two-level: p1 indexes outer table, p2 indexes inner table, d offset). Avoids one huge contiguous table; a lookup costs more memory accesses on a TLB miss. 
- **Hashed page tables** (hash of virtual page number; chains of entries; good for > 32-bit). **Inverted page table**: one entry per **physical frame** (pid, page number); saves memory, slower lookup, hard to share pages.
- **Swapping**: move a process (standard swapping) or **pages** (swapping with paging) between memory and a backing store to raise the degree of multiprogramming. **Mobile OSs typically do not support swapping** (flash limits, small size) and instead ask apps to give up memory or terminate them.
- **Intel IA-32**: two-level paging; 4 KB or 4 MB pages; **PAE** gives 36-bit physical addresses. **x86-64**: 4-level hierarchy, **three page sizes** (4 KB, 2 MB, 1 GB); in practice 48-bit virtual addresses. ARMv8: four-level, up to 3 page sizes with 1-GB/2-MB regions.

### Segmentation
- Logical address = `<segment-number, offset>`. **Segment table**: each entry has **base** (starting physical address of the segment) and **limit** (length of the segment). Hardware check: if `offset < limit`, physical address = `base + offset`; else trap. Segments are variable length, so segmentation suffers from **external fragmentation**.
- Segment table used for the exam: translate each `<s, d>`; if `d ≥ limit[s]` → **trap/segmentation fault (addressing error)**.
- Segment table registers: **STBR** (segment-table base register), **STLR** (segment-table length register).

---

## Chapter 10: Virtual Memory

### Demand paging
- Execute a process that is only partially in memory; benefits: program larger than physical memory, programmers don't worry about size, more programs in memory (higher CPU utilization), less I/O to load/swap, shared memory and faster process creation.
- **Pure demand paging**: bring a page in only when referenced. **Valid–invalid bit**: valid = legal **and** in memory; invalid = not in logical address space **or** legal but on disk.
- **Page fault**: a reference to a page not in memory. **Handling steps:**
  1. Check an internal table (PCB): if the reference was **invalid** (outside the process's address space) **terminate** the process (this is what you see as a **segmentation fault**); if **valid** but not in memory, continue.
  2. Find a **free frame** (or run page replacement).
  3. Schedule a disk operation to read the page into the frame.
  4. When the read finishes, update the process's page table and internal table (valid bit = 1).
  5. **Restart the instruction** that caused the fault.
- A page fault must be preceded by a TLB miss (page not in memory ⇒ not in TLB). The instruction that faulted is re-executed.
- **Page fault vs. segmentation fault (exam, appears twice):**
  - **Page fault**: a *valid* reference to a page that is not currently in physical memory. It is **normal**; the OS handles it transparently by loading the page from backing store and restarting the instruction. The process continues.
  - **Segmentation fault (segfault)**: an *illegal* memory reference, i.e., access outside the process's allowed address space or with a wrong permission (invalid page/segment, offset beyond limit, write to read-only). The hardware **traps** to the OS, which **terminates** the process (UNIX sends `SIGSEGV`; a core dump may be produced).
- **EAT with page faults** = (1 − p) × memory access time + p × page-fault service time.
- Keep a **pool of free frames** (so a free frame is ready when a fault occurs).
- **Copy-on-write**: parent and child share pages after `fork()`; a page is copied only when either writes it. `vfork()` shares everything without copying (child must `exec` right away).

### Page replacement
1. Find the needed page on disk. 2. Find a free frame; if none, **select a victim** with a replacement algorithm, write victim to disk if its **dirty/modify bit** is set, update page and frame tables. 3. Read the page into the frame. 4. Restart. 
- Two disk transfers per fault without a free frame; the **modify bit** avoids the write if the page wasn't changed.

| Algorithm | Victim = page that… | Notes |
|---|---|---|
| **FIFO** | has been in memory the **longest** (oldest arrival) | simple; can show **Belady's anomaly** (more frames → more faults) |
| **OPT** | will **not be used for the longest time in the future** | lowest fault rate, never has Belady's anomaly, but needs future knowledge; used as a benchmark |
| **LRU** | has **not been used for the longest time** (looks at the past) | good approximation of OPT; a **stack algorithm** (never Belady); needs hardware support (counters or a stack) |

- **Belady's anomaly**: for some algorithms (FIFO), the page-fault rate may **increase** as the number of allocated frames increases. Example reference string 1,2,3,4,1,2,5,1,2,3,4,5 gives 9 faults with 3 frames but **10 faults with 4 frames** under FIFO. **Stack algorithms** (LRU, OPT) cannot exhibit it.
- **LRU approximation**: **reference bit** set by hardware on use. **Additional-reference-bits** (shift an 8-bit history). **Second-chance (clock)**: FIFO + reference bit; if bit = 1, clear it and give a second chance; if 0, replace. **Enhanced second chance** uses the pair (reference, modify):
  - (0,0) not recently used, not modified: **best to replace**
  - (0,1) not recently used but modified: needs write-back before replacing
  - (1,0) recently used, clean: probably used again soon
  - (1,1) recently used and modified: **worst to replace** (likely reused, and must be written)
  - So choosing a (1,1) page "doesn't make sense" while a (0,0) page exists; choosing a (0,0) page does make sense.
- **Counting-based**: LFU, MFU. Not common: **expensive to implement and do not approximate OPT well**.
- **Page buffering**: keep a pool of free frames; keep a list of modified pages and write them out when the disk is idle.

### Frame allocation
- Minimum frames per process depends on architecture. **Equal** vs **proportional** allocation (proportional to size or priority).
- **Global replacement**: a process can take a frame from **any** process (more throughput, execution time of a process depends on other processes). **Local replacement**: a process replaces only its **own** frames (consistent per-process behavior, may leave frames unused). Exam (Spring 2025 Q5): define both and give pros/cons. **Reapers** (kernel routines that reclaim pages when free memory falls below a minimum threshold, stop at a maximum threshold) use a **global** policy; they do not swap pages out when free frames are plentiful. **Solaris** uses both local and global ideas.
- **NUMA**: allocate frames close to the CPU running the thread.

### Thrashing
- A process spends more time **paging than executing**. Cause: not enough frames for its **locality** (set of pages being actively used together); global replacement + high multiprogramming makes it worse (low CPU utilization → OS admits more processes → more faults).
- **Working-set model**: working set = pages referenced in the most recent Δ references. If total demand D = Σ working-set sizes > total frames, thrashing: suspend a process. **Page-fault-frequency (PFF)**: set upper and lower bounds on fault rate per process; allocate/deallocate frames.
- **Best current practice**: include enough physical memory.
- **Diagnosis table** (Spring 2026 exam style):

| CPU utilization | Paging-disk utilization | Diagnosis | Action |
|---|---|---|---|
| low (e.g., 13%) | high (e.g., 97%) | **Thrashing** | **decrease** degree of multiprogramming; add RAM; do **not** add more processes; larger disk or CPU doesn't help |
| high (e.g., 87%) | low (e.g., 3%) | Healthy, CPU is used well | maybe more multiprogramming is possible but not needed |
| low (e.g., 13%) | low (e.g., 3%) | CPU underused, processes mostly waiting or too few | **increase** degree of multiprogramming; faster CPU won't help |

### Other topics
- **Memory compression**: compress several pages into one instead of swapping (used on mobile systems that don't page).
- **Kernel memory**: allocated in contiguous chunks of various sizes. **Buddy system**: power-of-2 sized segments, split/coalesce; **internal fragmentation** likely. **Slab allocator**: caches of preallocated objects; **no fragmentation**, fast.
- **Prepaging** (bring in pages before they're needed; easier for executable programs than text files). **Page size** trade-off (small = less internal fragmentation, big = smaller table, fewer faults, better I/O). **TLB reach** = entries × page size; increase with bigger pages. **Program structure**: array access in row-major vs column-major order changes the fault count; avoid placing functions across page boundaries; place frequently interacting components close together. **I/O interlock**: lock bit (pin pages being used for I/O, some OS pages; a **new page just brought in** also needs protection from being replaced before use).
- **Swap space** preference: demand-page from the file system at first and write to swap space as pages are replaced.
- Linux, Windows, Solaris: demand paging, copy-on-write, clock (LRU approximation).
