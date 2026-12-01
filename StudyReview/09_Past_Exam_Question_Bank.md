# Past Exam Question Bank with Model Answers

Cover the answer, write your own, then compare. Model answers are built from the textbook; "see `0x`" points to the file with the full explanation. ⚠ = outside the book or uncertain.

Exams in your file: **Final Spring 2026 (24 Qs)**, **Final Spring 2025 (22 Qs)**, **Midterm 1** (Fall 2026, Spring 2025, Spring 2026), **Midterm 2** (Fall 2026, Spring 2025, Spring 2026).

---

## Part A: Final, Spring 2026

1. **Compare and contrast the levels of storage** (cost, size, speed, use, device types, data type, volatility). → table in `01` (registers, cache, main memory, SSD, HDD, tertiary). Say: top levels are small, fast, expensive and **volatile** (registers, cache, DRAM); lower levels are large, slow, cheap and **nonvolatile** (SSD, HDD, tape). Registers/cache hold the data being computed on now; main memory holds running programs and data; secondary storage holds files and swap; tertiary storage holds backups/archives.
2. **Scheduling requests to secondary storage (fairness, timeliness; disks and SSDs).** → `03`. HDD: **FCFS** (fair, slow, lots of head movement), **SCAN/elevator** (sweeps; good under load; far-side requests wait longest), **C-SCAN** (more uniform waits); Linux **deadline** (age limit 500 ms guards against starvation; reads first), **CFQ**. SSD: no head, so **FCFS/NOOP** (merge adjacent requests); reads uniform, writes vary.
3. **Interrupt fill in the blanks.** → "An interrupt is **a signal sent by a device to the CPU**; the CPU **stops and saves its state**, **uses the interrupt number to index the interrupt vector** and **runs** the interrupt service routine, which **restores the state and returns** after it processes the interrupt." (`01`)
4. **Performance problem of read()/write() that memory mapping solves.** → every access is a system call and data is copied between the kernel buffer and the user buffer; `mmap` maps the file into the address space, uses demand paging, and turns file I/O into ordinary memory accesses (`04`).
5. **At least four Linux file types.** → regular, directory, symbolic link, character device, block device, named pipe (FIFO), socket (`04`, ⚠ from `ls -l`).
6. **File attributes and where stored.** → name, identifier, type, location, size, protection, time/date/user id; kept in the **directory structure** / **FCB (inode)** on secondary storage (`04`).
7. **Advantages/disadvantages of storing files as blocks, and block size.** → Blocks (fixed-size units) let the OS allocate any free block (no external fragmentation, easy free-space management, matches the device's transfer unit). Disadvantages: **internal fragmentation** in the last block, and per-block overhead (pointers/metadata). **Large blocks**: faster sequential throughput, fewer pointers/less metadata, but more wasted space for small files. **Small blocks**: less waste, but more metadata and more seeks/I/O operations.
8. **File system structures that store information about the file system itself.** → on disk: boot control block, volume control block (superblock), directory structure, per-file FCB; in memory: mount table, directory cache, system-wide and per-process open-file tables, buffers (`04`).
9. **Nested page tables with a hypervisor: TLB concerns.** → more TLB misses; each miss walks guest table then VMM table; tagging/flush on guest switches (`05`).
10. **Type 1 and Type 2 hypervisors.** → `05` table.
11. **Three design issues in distributed systems.** → **robustness, transparency, scalability** (`05`).
12. **DFS replication: what it solves, how, and the new problems.** → `05`.
13. **Page fault vs segfault.** → page fault = valid reference to a page not in memory; handled by loading the page and restarting the instruction. Segfault = illegal reference (outside the address space or violating protection); trap, and the OS terminates the process (SIGSEGV) (`02`).
14. **Function `Foo`.** → `07`, section 3.
15. **List at least 6 mappings (name, from → to).** Examples:
    1. **Page table**: virtual page number → physical frame number (**MMU**).
    2. **Segment table**: (segment, offset) → physical address.
    3. **TLB**: page number → frame number (cache of the page table).
    4. **Interrupt vector**: interrupt number → interrupt service routine.
    5. **Directory**: file name → file identifier/FCB (inode).
    6. **File index/FAT/inode**: logical file block → physical disk block.
    7. **Per-process open-file table**: file descriptor → system-wide open-file table entry (→ FCB).
    8. **DNS**: host name → IP address. **ARP**: IP address → MAC address.
    9. **Flash translation layer**: logical block → physical NAND page.
    10. **Device name resolution** (UNIX): path in `/dev` → device driver and device.
    11. **Process table**: PID → PCB.
    12. **VFS**: path/file → vnode; **nested page table**: guest physical → host physical.
16. **Ten different things the OS caches.** 1) CPU instruction/data **cache** (hardware, but OS aware), 2) **TLB** (page-table entries), 3) disk blocks in the **buffer cache**, 4) file pages in the **page cache** (unified virtual memory), 5) **directory entries** (directory-structure cache, dentry cache), 6) **file-control blocks/inodes** in the system-wide open-file table, 7) **DNS** results, 8) **ARP** entries, 9) **free pool of frames/pages** and **slab caches** of kernel objects, 10) disk-controller DRAM cache, 11) client-side **DFS cache** (NFS name, attribute and data caches), 12) **translated code** in a binary-translation cache (VMM), 13) swap-space/page-buffering lists of modified pages, 14) **password/credential** caches. Choose 10 that are plainly different kinds of thing.
17. **Layered vs monolithic T/F.** → easier to debug **T**; more secure **F**; more efficient **F**; higher performance **F**; layers easy to define **F**; kernels (monolithic) more tightly coupled **T** (`01`).
18. **Five metrics for CPU schedulers.** → CPU utilization, throughput, turnaround time, waiting time, response time (definitions in `01`). Give the "MPG" style meaning: what it measures and whether high or low is good.
19. **Process graph for `ls`.** → draw `sshd (PID) → bash (PID) → ls (PID)`, where each arrow is parent → child. The shell forks a child, the child execs `ls`. Use the actual PIDs from `ps -ef` on the compute server (`01`).
20. **Option A vs B speedup.** → `08` section 2: Option B (disk 2×) wins.
21. *(page unreadable in the scan; probably missing from the file.)*
22. **Banker's algorithm: name data structures and algorithms, and give one algorithm.** → Available, Max, Allocation, Need (definitions); algorithms: **safety algorithm** and **resource-request algorithm** (`02`, `08`). Give the safety algorithm's four steps for the "give the algorithm" part.
23. **Paging address translation (3 sub-questions).** → `08` section 5. (Note the first sub-question's printed options do not contain the correct value by my calculation.)
24. **TLB on a context switch.** → The TLB holds page → frame mappings of the old process. If entries are **not tagged with ASIDs**, the TLB must be **flushed** (erased) on a context switch so the new process cannot use the old process's translations; if entries carry an **ASID**, the entries can stay and the hardware compares the current ASID, so no flush.

## Part B: Final, Spring 2025

1. **LRU, OPT, FIFO: which page is replaced ("longest" in time).** → LRU: the page **not used for the longest time** (past); OPT: the page that **will not be used for the longest time** (future); FIFO: the page that has been **in memory the longest**.
2. **Seg fault vs page fault; what the OS does.** → see above; OS for page fault: find the page on disk, get a free frame (replace if none), read it in, update tables, restart the instruction. For segfault: trap, terminate the process (signal, core dump).
3. **Belady's anomaly.** → more frames can give **more** page faults under some algorithms (FIFO). Example 9 vs 10 faults (`08`).
4. **Reference string, 4 frames, two algorithms.** → `08` section 3 (FIFO 9, LRU 8, OPT 7).
5. **Local vs global page replacement.** → local: victim from the faulting process's own frames (per-process performance independent of others; may waste frames); global: victim from any process (better overall throughput, a process's fault rate depends on others, can steal from low-priority processes). Algorithm can be either (FIFO, LRU, etc. just select the victim from the allowed set).
6. **6000 RPM disk capacity and transfer rate.** → `08` section 7.
7. **12,000 RPM?** → transfer rate doubles, rotational latency halves, capacity unchanged.
8. **RAID 0, 1, 1+0, 0+1: advantages, read/write performance, why they exist.** → `03` table. RAID 0: fastest, no protection; RAID 1: mirroring, fast reads, writes at single-drive speed; 0+1/1+0: both, double the drives; 1+0 survives a single failure better.
9. **Where is the open-file table and what attributes are in it that are not in the file system?** → `04`: kernel memory; open count, current file pointer, access mode, pointer to the system-wide entry.
10. *(question not readable in the scan: the page was mostly blank.)*
11. **WAN vs LAN.** → `05` table.
12. **Define partitions, volumes, mount point, file system.** → `04`.
13. **Define local resource, remote resource, node, site.** → `05`.
14. **At least 4 things that can be migrated in a distributed OS.** → `05` migration table (data, computation, process, plus live migration of VMs).
15. **Which processes are likely cooperating?** (PID/PPID table) → processes related by parent/child that share communication (see `01`).
16. **Linux file types.** → `04`.
17. **Partial readers–writers solution.** → `07` section 9.
18. **Two values in a segment table and their use.** → **base** (starting physical address of the segment) and **limit** (length, used for the bounds check: offset must be < limit; otherwise trap).
19. **15-bit physical addresses, 512-byte pages, TLB.** → `08`: **841 = 0x349**.
20. **T/F "I am currently taking the final".** → True.
21. **Internal vs external fragmentation (define and describe).** → internal: unused space *inside* an allocated block (the last page of a process, fixed-size blocks); external: free memory in total is enough but is split into holes that are too small and not contiguous (contiguous allocation, segmentation). Fix: paging (removes external), compaction (reduces external), smaller pages (reduces internal).
22. **Process opened a file and reads a 4-byte integer into variable X: describe EVERYTHING the OS does.** → Model answer (single machine, not distributed):
    1. The `read()` call is a **system call**: a **trap** switches to **kernel mode** and the kernel runs the system-call handler.
    2. The kernel uses the **file descriptor** to find the entry in the **per-process open-file table**, then the **system-wide open-file table** and the **FCB/inode**; checks the access mode was open-for-read.
    3. It uses the **file pointer** to compute the logical file block, and maps it to a **physical block** with the allocation method (contiguous/linked/FAT/index/inode).
    4. It checks the **buffer/page cache**. **Cache hit**: copy the bytes. **Miss**: the file system issues the request to the **device driver**; the **disk scheduler** orders it; the driver programs the controller; the process is **blocked** (moved to a wait queue; **context switch** to another process); the controller does a **DMA** transfer of the block into a kernel buffer; an **interrupt** signals completion; the handler moves the process to the **ready queue**.
    5. When the process is scheduled again, the kernel **copies the 4 bytes from the kernel buffer into the process's variable X** (the user-space address is translated by the MMU/page table; if X's page is not resident, a **page fault** brings it in), **advances the file pointer** by 4, updates the access time, and **returns to user mode**.
    6. Possibly **read-ahead** of the next blocks.

---

## Part C: Midterm 1 (all versions)

**Fall 2026**
1. Code that forks a child that becomes a zombie for 2 minutes → `07` section 2.
2. Give 6 different OS services/instructions/etc. → (OCR unreadable; the question asks for six distinct items: use the services list in `01`.)
3. **List and describe the modes of an OS and how the OS can change between them** → **user mode** and **kernel (supervisor) mode**, **mode bit** (1 = user, 0 = kernel on Intel). Switch **to kernel** by an **interrupt, trap, or system call**; switch **to user** by executing a **return-from-interrupt / mode-bit set** instruction after the handler finishes (also when the OS starts a user process).
4. **Why is it called booting?** → bootstrapping (`01`).
5. **Gantt charts SRTF, FCFS, RR(2) with average wait.** → `08` section 1 (follow the same method on the printed table).
6. Six resources the OS manages (OCR partly readable): CPU, memory, files/storage, I/O devices, network, protection and security; processes.
7. **Three sequential sections A, B, C; which to speed up?** → Amdahl, `08`.
8. **Starvation T/F.** → `01`.
9. **5 process state changes with example** → `01` table (new→ready, ready→running, running→ready (interrupt), running→waiting (I/O request), waiting→ready (I/O done), running→terminated (exit)). Give start state, end state, and an event for each.
10. **Which processes are likely cooperating** (PID table) → `01`.
11. **Describe the memory layout of a process.** → `01` diagram: text, data, heap, stack; where each is stored and what grows which way.

**Spring 2025**
1. **fork/wait output.** → `07` section 1: child prints first.
2. **Mainframe OS vs PC OS goals** → mainframe: **resource utilization and throughput** for many users/batch work; PC: **ease of use and responsiveness** for a single user.
3. **Policy vs mechanism.** → `01`.
4. **System call groups with an example.** → `01` six categories.
5. **ROM BIOS, device drivers, resident system program, application program: which OS structure?** → **MS-DOS** (b) (not macOS/Linux/UNIX).
6. **Layer 3 can call which layers?** → layers **0, 1, 2** (only lower layers).
7. **Microkernel T/F:** extend OS without changing the kernel **T**; easier to port (only the kernel needs porting) **T**; "easier to port since small changes to kernel if needed" is worded as the same advantage; **less security and reliability since most services are in user space: F** (the opposite is true: more reliable and secure).
8. **60% / 15% Amdahl choice.** → `08`.
9. **A program can have the following number of processes (0, 1, many?).** → a program (passive) can have **0, 1, or many** processes (several instances).
10. **A process can be part of the following number of programs.** → exactly **1** (a process is one program in execution; `exec` replaces it).
11. **A process can have how many PCBs?** → exactly **1**.
12. **A process can have how many threads?** → **1 or more** (at least one; never 0 while it exists).
13. **Kernel threads and user threads relationships.** → many-to-one, one-to-one, many-to-many (and two-level) (`01`).
14. **Linux filetypes.** → `04`.
15. **Process graph from PID/PPID/CMD table.** → draw a node per command with edges parent → child (PID 2 `a` has children 3, 4, 5, etc.).
16. **Thread T/F:** threads are used to take advantage of **data parallelism** T (and task parallelism); threads **can't** share the same stack F; implicit threading is **simpler** (not very complex) F; pthreads has **several** ways to handle signals (not just one) F; **user threads can be used without kernel threads** F (they must map to kernel threads).
17. **Five OS services.** → `01`.
18. **List process states and a system call that puts a process in each** *(answer one of two Qs)*: new → `fork()`; ready → process created or wakes/preempted (`wait()` returns); running → scheduler dispatch (`exec` begins); waiting → `read()`, `wait()`, `sleep()`; terminated → `exit()`. **Or** describe two IPC methods in detail (`01`: shared memory vs pipes/message passing/sockets: naming, direction, relationship, number of communicators, persistence, sync).

**Spring 2026**
1–2. fork program and "unique answer?" → `07` (answer: (3):5, (4):5, (5):4, (6):4; 24 orderings).
3. `ls` process graph. 4. 100 s program with 8 cores → `08` (**30 s**).
5. **Why does it make sense or not to have threads share the same heap/data?** → Makes sense: threads share code, data and files, which gives **resource sharing, cheap communication, and fast creation/switching** (the book's benefits). Heap sharing lets threads pass data without IPC. The cost is **race conditions**, so you need **synchronization**.
6. **Why share (or not) the same stack?** → Does **not** make sense to share a stack: the stack holds **per-thread function calls, return addresses and local variables**; if shared, threads would **overwrite each other's frames** and could not run independently. Each thread has its own stack and registers.
7. **Gantt charts SRTF, SJF, RR.** → `08`.
8. **(code) compute an average of N array values** *(handwriting only; the question is partially unreadable)*: write a loop summing the array into a `float`/`double` then divide by N (use floating-point division, guard against N = 0).
9. **Layered approach advantages/disadvantages and microkernel.** → layered: **pros** easy construction and debugging (each layer uses only lower layers), clear roles; **cons** hard to define layers, performance overhead (requests pass through many layers). Microkernel: **pros** easy to extend and port, secure and reliable; **cons** performance overhead of message passing between user-space services.
10. **Context switch purpose and what happens.** → `01`.
11. **T/F starvation (with quanta X and 2X).** → `01`.
12. **Five scheduler metrics.** → `01`.
13. **Ten OS operations/services.** → services list in `01` (user interface, program execution, I/O operations, file-system manipulation, communication, error detection, resource allocation, accounting, protection/security, plus process management, memory management, logging).
14. **How an OS boots from powered off.** → `01`.

---

## Part D: Midterm 2 (all versions)

**Fall 2026**
1. **Fairness vs throughput in readers–writers.** → `02`.
2–4. **Smash Bros/controller problem with semaphores, then with only three controllers; why the solution works.** → resources = controllers; assign and acquire in a **fixed order** or limit the number of contenders to avoid circular wait; with only three controllers the **same ordering rule** still prevents deadlock but fewer groups play at once; justify with the four deadlock conditions (circular wait is broken). See `02`/`07`.
5. **Multiple choice:** Banker's algorithm is used for **deadlock avoidance** (not detection or recovery); **not a critical-section requirement: scheduling** (mutual exclusion, progress and bounded waiting are); a semaphore initialized to n is a **counting semaphore**; waiting for a condition inside a monitor uses a **condition variable**; two threads doing `x = x + 1` with x = 5: **x could become 6 or 7**.
6. **Segment table translation.** → `08` section 5; check the offset against the limit.
7. **Critical-section problem: define and give requirements.** → `02`.
8. **FIFO / OPT / LRU page faults for a given string.** → `08` section 3.
9. **Multiple choice (fragmentation, page fault, Belady, working set):** external fragmentation: **segmentation** and **contiguous/dynamic partitions** (not paging); page fault occurs when **a referenced page is not in memory**; Belady's anomaly is associated with **FIFO** (not LRU/OPT); hardware support to isolate a process during execution: **base and limit registers** (⚠ the choice letters were unreadable).
10. **12-bit virtual address, hierarchical paging, fill-in-the-blanks.** → `08` section 5.
11. **Describe what the memory-management unit/TLB/page-fault process does.** → MMU translates virtual → physical; TLB checked first; hit → frame; miss → page-table walk; if the page is not present → page fault: OS picks a frame (replacing if needed), reads the page, updates the page table/TLB, restarts the instruction.

**Spring 2025**
1–2. **pthread counter race** → `07` section 6 (all values 1 … N; atomicity discussion).
3. **Readers–writers partial solution** → `07`.
4. **Gantt charts (SRTF, SJF, RR) for A–E.** → method in `08`.
5. **Deadlock prevention: describe one method per condition with pros/cons** (your page was partly readable): mutual exclusion (make sharable; not always possible), hold-and-wait (request all up front; low utilization, starvation), no preemption (preempt; only for state that can be saved/restored), circular wait (order resources; practical, needs discipline).
6. **John and Jane Corvette deadlock.** → `02`.
7. **Resource-allocation graph: is the system in deadlock? If not, describe a safe order** → draw the graph; check for a cycle; with single instances a cycle = deadlock; with multiple instances, see if some process can finish, release its resources and let others continue (the answer on your page said "no, it's safe as long as ...").
8. **Segment table: two values.** → base and limit.
9. **Which of these are things that happen in a system that is thrashing?** *(list of thrashing, deadlock, starvation, swapping)* → thrashing relates to **page-fault rate and low CPU utilization**, swapping can happen alongside; deadlock/starvation are different problems (`02`).
10. **24-bit physical address, 4 KB pages: address translation.** → offset = 12 bits; physical = frame number (12 bits for 24-bit PA) concatenated with the offset; convert the frame number to binary and append the 12-bit offset (as in the `08` examples).
11. **TLB: function and benefit.** → hardware cache of page-table entries; makes translation fast (avoids the extra memory access), so paging costs almost nothing when hit ratio is high.
12. **Does a page table need both start address and length for protection?** → no (`02`).
13. **Bounded-buffer partial solution.** → `07` section 8.

**Spring 2026**
1. **Modified second-chance (reference, modify) pair: does it make sense to select that page?** → `02` table: choose (0,0) first; (1,1) is the worst choice.
2. **Sufficient conditions for deadlock** → the four conditions together (`02`).
3. **Bounded-buffer: what if the wait order is swapped?** → deadlock (`07`).
4. **Page table, 1 KB pages, 16-bit VA** → `08`: 0x000F → 0x140F; 0x1234 → page fault.
6. **What needs to be stored in a page table and how many entries?** → frame number per page, valid/invalid bit, protection bits, dirty/reference bits; number of entries = **virtual address space ÷ page size** (not the number of physical frames).
7. **Thrashing diagnosis table** → `02`.
8. **What does the MMU do?** → hardware that translates logical (virtual) addresses generated by the CPU to physical addresses at run time (using page table/TLB or base/limit relocation register).
9. **Virtual memory diagram:** shows main memory + secondary storage backing store; pages brought on demand.
10. **Banker's algorithm structures and algorithms (20 points).** → `02` and `08`.
11. **TLB on a context switch.** → flush unless ASIDs.
