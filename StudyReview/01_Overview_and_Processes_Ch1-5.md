# Chapters 1–5: Overview and Process Management

Covers Test 1 (Parts 1–2) and the "overall OS concepts" portion.

---

## Chapter 1: Introduction

### What an OS is
- Software that manages hardware and gives programs an environment to run in.
- Roles: **resource allocator** (CPU time, memory, storage, I/O), **control program** (controls execution of user programs to prevent errors and misuse).
- **Kernel** = the one program always running. 
- Goals differ by system: mainframe OSs maximize **resource utilization**; PC OSs maximize **responsiveness/ease of use**; mobile OSs add battery life. (Exam: "why would a mainframe OS and PC OS differ in their goals?")

### Interrupts (exam fill-in-the-blank)
1. A device controller signals the CPU on the interrupt-request line.
2. The CPU stops what it is doing and **saves state** (at least the program counter).
3. The CPU uses the interrupt number as an index into the **interrupt vector** and jumps to the **interrupt service routine (ISR)**.
4. The handler saves other state it changes, determines the cause, services it, restores state.
5. The CPU executes a **return from interrupt** and resumes the interrupted work.
- **Maskable** interrupts can be disabled during critical work; **nonmaskable** ones signal unrecoverable errors.
- **Interrupt chaining**: each vector entry points to a list of handlers.
- **Trap** = software interrupt (error, or a system call).

### Bootstrap program
- Stored in firmware (ROM/EEPROM). On power-on it initializes hardware, then locates the OS kernel, loads it into memory, and starts it.

### Storage hierarchy (Fig 1.14). Exam Q: "compare and contrast the levels of storage"

| Level | Type | Size | Access time | Bandwidth | Volatile? | Managed by |
|---|---|---|---|---|---|---|
| 1 | Registers | < 1 KB | 0.25–0.5 ns | 20,000–100,000 MB/s | Yes | compiler |
| 2 | Cache (SRAM) | < 16 MB | 0.5–25 ns | 5,000–10,000 MB/s | Yes | hardware |
| 3 | Main memory (DRAM) | < 64 GB | 80–250 ns | 1,000–5,000 MB/s | Yes | OS |
| 4 | Solid-state disk (flash NVM) | < 1 TB | 25,000–50,000 ns | ~500 MB/s | No | OS |
| 5 | Magnetic disk (HDD) | < 10 TB | 5,000,000 ns | 20–150 MB/s | No | OS |
| (tertiary) | optical, tape | huge | slowest | – | No | OS |

- Moving down: cost per bit falls, size grows, speed falls.
- **Primary** storage = registers, cache, main memory (CPU can access directly). **Secondary** = SSD/HDD (nonvolatile, extension of main memory). **Tertiary** = tape/optical, archival and backup.
- Main memory is the only large storage the CPU can access directly.
- **Caching**: copy data from slower to faster storage temporarily; check the faster one first. Needs a replacement policy and a coherence strategy.

### I/O and DMA
- **Programmed I/O**: CPU moves every byte, interrupted per byte.
- **DMA**: controller moves a whole block between device and memory. Only **one interrupt per block**, not per byte.
- Blocking I/O: process waits (CPU runs something else). Nonblocking: returns immediately.

### Architecture
- **Single-processor**, **multiprocessor** (more throughput, economy of scale, reliability).
- **Symmetric multiprocessing (SMP)**: every processor performs **all** tasks, shares memory.
- **Asymmetric multiprocessing**: each processor is **assigned a specific task**; a boss processor schedules.
- **Multicore**: several cores on one chip. **NUMA**: memory access time depends on which CPU.
- **Clustered systems**: asymmetric clustering = one machine in **hot-standby** while the other runs applications; symmetric clustering = all run applications and monitor each other.

### OS operations
- **Multiprogramming**: several jobs in memory so the CPU always has one to run.
- **Multitasking (time sharing)**: CPU switches rapidly for fast response.
- **Dual mode**: mode bit distinguishes **user mode** and **kernel mode**. **Privileged instructions** (switch to kernel mode, I/O control, timer management, interrupt management) only run in kernel mode. System call → trap → kernel mode → return → user mode.
- **Timer**: guarantees the OS regains control (prevents infinite loops).

### Resource management summary
- **Process management**: create/delete processes, suspend/resume, synchronization, communication, deadlock handling.
- **Memory management**: track what is in use and by whom, decide what to load/remove, allocate/free.
- **File system/mass storage**: create/delete files and directories, map files to storage, backup, free-space and disk scheduling.
- **Cache management, I/O system, protection and security.**
- **Protection** = controlling access to resources (internal). **Security** = defending against internal and external attacks.

### Misc
- **Virtualization**: run OSs as applications of other OSs. **Emulation**: run on non-native hardware (translate each instruction).
- Kernel data structures: lists, stacks, queues, trees, hash maps, bitmaps.
- Environments: traditional, mobile, client–server, peer-to-peer, cloud, real-time embedded.
- Process = "a program in execution"; a process is **active**, a program is **passive**.

---

## Chapter 2: Operating-System Structures

### OS services
**For users/programs:** user interface (CLI, GUI, touch), program execution, I/O operations, file-system manipulation, communications, error detection.
**For system efficiency:** resource allocation, logging/accounting, protection and security.
(Exam: "list and describe at least 5 / 10 services". Name, then one sentence each.)

### System calls
- The API a program uses to request OS services (via API such as POSIX/Win32, which calls the system-call interface).
- **Six categories** (exam: "group by function and give an example"):

| Category | Examples (UNIX/Windows) |
|---|---|
| Process control | `fork()`, `exec()`, `wait()`, `exit()`, `abort()`; CreateProcess() |
| File management | `open()`, `read()`, `write()`, `close()`, `create()`/`delete()` |
| Device management | `ioctl()`, `read()`, `write()`, request/release device |
| Information maintenance | `getpid()`, `time()`, `alarm()`, `sleep()` |
| Communications | `pipe()`, `shm_open()`, `mmap()`, socket calls |
| Protection | `chmod()`, `chown()`, `umask()` |

- **Parameter passing**: registers; a block/table in memory with its address in a register (Linux); the stack. Block and stack methods do not limit the number or length of parameters.
- Mode switch: a system call is a trap through the interrupt vector, mode bit set to kernel.

### Linkers and loaders
- **Linker**: combines relocatable object files into one executable. **Loader**: loads the executable into memory so it can run.
- Applications are OS-specific because of different binary formats, CPU instruction sets, and system calls.

### Policy vs. mechanism
- **Policy** = *what* will be done. **Mechanism** = *how* to do it. Separate them so policy can change without redoing mechanism. Example: the timer is a mechanism; how long each process gets is policy.

### OS structures (exam: advantages/disadvantages, T/F)

| Structure | Idea | Pros | Cons |
|---|---|---|---|
| Monolithic | everything in one kernel address space (original UNIX, Linux) | fastest, little overhead on system calls | hard to implement/extend/debug, one bug can crash all |
| Layered | layer N uses only layers below it (layer 0 = hardware) | easy to build and debug layer by layer, clean abstraction | hard to define layers, lower **performance** (each request passes many layers), less efficient |
| Microkernel (Mach) | minimal kernel, services in user space, **message passing** | easy to extend without changing the kernel, **easier to port**, more secure and reliable (less code in kernel mode) | performance overhead of user↔kernel message copying |
| Modular (loadable kernel modules) | core kernel + modules loaded at runtime | flexible, efficient (no message passing) | – |
| Hybrid | mix (Linux = monolithic + modules; macOS/iOS = Mach + BSD; Windows) | – | – |

- Layered T/F from the exam: easier to debug **T**; more secure **F**/not primarily; more efficient **F**; higher performance **F**; layers easy to define **F** (hard); monolithic/other kernels more tightly coupled **T**.
- A layer-3 call in a pure layered OS may call layers **0, 1, 2** (layers below it), not 4.
- MS-DOS: ROM BIOS, device drivers, resident system program, application programs (little structure; apps can access hardware directly). Original UNIX: layered-ish, kernel + system programs.

### Booting (exam: "why is starting an OS called booting?" and "describe what has to happen to boot")
- Called **bootstrapping/booting**: like "pulling yourself up by your bootstraps". The computer must load the OS using only a tiny program already in hardware.
- Steps: power on → CPU starts at a fixed address in firmware (BIOS/UEFI) → firmware does hardware self-test and finds the **bootstrap program** → bootstrap locates the **kernel**, loads it into memory (often through a **boot loader** like GRUB, which can choose between kernels) → kernel starts, initializes hardware/devices, mounts the root file system, starts system services/first process.
- **SYSGEN** builds a system-specific compiled kernel.

### Debugging
- Log files, core dump (memory), crash dump, tracing and profiling tools (e.g., strace, perf, BCC/DTrace).

---

## Chapter 3: Processes

### Process in memory (exam: draw and describe the sections)
```
high addresses  +-------------+
                |    stack    |  function parameters, return addresses, local variables. Grows toward lower addresses
                |      ↓      |
                |             |
                |      ↑      |
                |    heap     |  dynamically allocated memory (malloc/new), grows upward
                +-------------+
                |    data     |  global and static variables (initialized + uninitialized)
                +-------------+
                |    text     |  the executable code (and program counter points here)
low addresses   +-------------+
```
- Stack grows from high memory to low memory. Text section is fixed size.

### Process states
`new → ready → running → terminated` and `running → waiting → ready`

| Transition | Cause |
|---|---|
| new → ready | admitted by the long-term scheduler |
| ready → running | scheduler dispatch |
| running → ready | **interrupt** (e.g., timer / time slice expires, or higher priority arrives) |
| running → waiting | I/O request or wait for event (`wait()`, `sleep()`, blocking read) |
| waiting → ready | I/O or event completes |
| running → terminated | `exit()` or killed |

- On a single-processor system, at most one process is **running** at a time.
- Interrupt on a running process moves it to **ready**.

### PCB (process control block) contents
Process state, program counter, CPU registers, scheduling info (priority, queue pointers), memory-management info (page tables/base-limit), accounting info, I/O status (open files, devices). Linux's PCB is `task_struct`, kept in a doubly linked list. **One PCB per process**; a process may have many threads sharing it.

### Scheduling queues and schedulers
- **Ready queue** (processes waiting for the CPU), **wait queues** (waiting for an event, e.g., I/O device queue).
- **Long-term (job) scheduler**: selects which processes are brought into memory; controls degree of multiprogramming. **Short-term (CPU) scheduler**: picks the next process to run; runs often, must be fast. **Medium-term scheduler**: swaps processes out/in.
- **I/O-bound** processes: many short CPU bursts. **CPU-bound**: few long CPU bursts.

### Context switch (exam: "what is it for and what happens")
- Switching the CPU from one process to another. Purpose: multitasking, so the CPU is shared and always busy.
- Steps: (1) interrupt/system call enters the kernel; (2) kernel **saves the state** (registers, PC, etc.) of the old process into **its PCB**; (3) scheduler selects the next process; (4) kernel **loads the saved state from the new process's PCB**; (5) memory-management state switched (page-table pointer, TLB flush or ASID change); (6) return to user mode and run.
- It is **pure overhead**; no useful work is done. Time depends on hardware (multiple register sets reduce it).

### Process creation and termination (UNIX)
- `fork()` creates a child that is a **copy** of the parent. Returns **0 in the child**, the **child's PID in the parent**, −1 on error.
- `exec()` **replaces** the process's memory image with a new program (does NOT create a new process).
- `wait()` makes the parent wait for the child to terminate and collects its exit status.
- `exit()` terminates and returns status to the parent.
- **Zombie**: a process that has terminated but whose parent has not yet called `wait()`; its PCB/exit-status entry remains. **All terminated processes are briefly zombies** until the parent reaps them.
- **Orphan**: parent terminated without `wait()`. In UNIX/Linux `init`/`systemd` is assigned as the new parent and reaps it.
- To make a zombie for 2 minutes: parent forks, child exits right away, parent does `sleep(120)` before calling `wait()`. (Code in `07`.)

### IPC
Two models:
| | Shared memory | Message passing |
|---|---|---|
| Speed | fast (after setup, no kernel for each access) | slower (system call per message) |
| Use | large data, same machine | smaller data, easy across machines, no conflicts to avoid |
| Sync | processes must coordinate themselves | kernel provides send/receive |

- POSIX shared memory: `shm_open()`, `ftruncate()`, `mmap()`. Only the **setup** needs system calls; ordinary memory accesses after that are normal reads and writes.
- Producer–consumer circular buffer with `in` (next free) and `out` (first full): **empty** when `in == out`; **full** when `((in + 1) % BUFFER_SIZE) == out`. Only BUFFER_SIZE − 1 elements can be used.
- Message-passing design questions: direct vs indirect (mailboxes/ports), synchronous (blocking) vs asynchronous, buffering (zero, bounded, unbounded).
- **Mach**: mailboxes (ports); messages from one sender are queued FIFO but there is no absolute ordering across senders; all messages have the same priority; designed for distributed systems.
- **Pipes**
  - **Ordinary pipes** (`pipe()`): unidirectional, need a **parent–child relationship**, exist only while the processes exist, same machine only. Two pipes needed for two-way.
  - **Named pipes (FIFOs, `mkfifo()`)**: bidirectional-capable but half-duplex on UNIX, **no parent–child relationship needed**, persist after processes finish, several processes can use them, same machine.
- **Sockets**: endpoints identified by IP address + port; low-level (unstructured byte stream), work across machines. **RPC**: calling a procedure on another machine; stubs marshal parameters.
- "Which processes are likely cooperating?" Look for processes with the same parent chain that were started together, or share a pipe/shared memory. Example from your exam:

```
PID PPID CMD
2   1    a
3   2    b
4   2    c
5   2    d
6   0    e
7   6    a
8   6    a
```
Cooperating = processes that can affect or be affected by each other, typically siblings/relatives under the same parent (b, c, d under a; the two `a` copies under e). Say why: shared parent, likely connected by pipes/shared memory.
- **Process-tree question**: draw one node per `PID/command`, one edge from each PPID to its PID. Example: `ls` typed in a shell: `sshd → bash → ls` (the shell forks a child and the child does `exec("ls")`; the PID of `ls` is the PID of that forked child). Your exam wants real PIDs from the compute server, so write the chain you can see with `ps -ef` (login daemon → sshd → shell → ls).

---

## Chapter 4: Threads and Concurrency

### Basics
- **Thread** = basic unit of CPU use: thread ID, PC, register set, **stack**. Threads of a process **share** code, data, open files (and heap). Each thread has its own **stack** and registers (threads cannot share a stack safely).
- Benefits: **responsiveness, resource sharing, economy, scalability**.
- **Concurrency** (progress on multiple tasks, possible on one core) vs **parallelism** (simultaneous, needs multiple cores). Parallelism cannot be achieved on a single-processor system; concurrency can.
- **Data parallelism**: same operation on subsets of the data on different cores. **Task parallelism**: different operations (tasks) on different cores.
- Challenges: identifying tasks, balance, data splitting, data dependency, testing/debugging.

### Amdahl's Law
`speedup ≤ 1 / (S + (1 − S)/N)`; S = serial fraction, N = cores. As N→∞ speedup → 1/S. (75% parallel, 2 cores = 1.6×; 4 cores = 2.28×.)

### Multithreading models
| Model | Mapping | Notes |
|---|---|---|
| Many-to-one | many user → 1 kernel thread | one blocking call blocks all, no parallelism (Green threads in Solaris) |
| One-to-one | each user thread → 1 kernel thread | more concurrency, blocking call doesn't block others; limited by thread count (Linux, Windows) |
| Many-to-many | many user → ≤ as many kernel | flexible, hard to implement |
| Two-level | many-to-many + allows binding to one kernel thread | |

- User threads (managed by a library) cannot run without kernel threads; they are mapped to kernel threads. Almost all current OSs support kernel threads.
- **Upcall**: kernel informs application of events in scheduler activations (via LWP).

### Thread libraries
Pthreads (`pthread_create`, `pthread_join`; POSIX), Windows threads, Java threads.

### Implicit threading
Developers identify tasks, not threads: **thread pools** (prevent unlimited threads, reuse threads, faster than creating), **fork-join**, **OpenMP** (compiler directives, `#pragma omp parallel`), **Grand Central Dispatch (GCD)** (Apple, dispatch queues), Intel TBB.

### Threading issues
- `fork()`/`exec()` in multithreaded process: some systems have two versions of fork (duplicate all threads vs only the calling thread). `exec()` replaces the whole process.
- **Signals**: synchronous (caused by the process itself, e.g., illegal memory access, divide by zero → deliver to the thread that caused it) vs asynchronous (external, e.g., ctrl-C). Four delivery options: to the thread it applies to; to every thread; to certain threads; to one designated thread. Default handler or user-defined handler (user-defined can override the default).
- **Cancellation**: **asynchronous** (stops immediately, may leave resources inconsistent) vs **deferred** (target checks periodically at cancellation points; **preferred**). Pthreads supports off, asynchronous, deferred modes.
- **Thread-local storage (TLS)**: per-thread data that persists across function calls (unlike local variables, which exist only during one function call). Useful to give each thread a unique ID (transaction ID in thread pool).
- **Linux**: no distinction between process and thread (both are "tasks"); `clone()` flags (CLONE_FS, CLONE_VM, CLONE_SIGHAND, CLONE_FILES) decide how much is shared. CLONE_VM shares the memory space.

---

## Chapter 5: CPU Scheduling

### Basics
- CPU burst / I/O burst cycle. **Dispatcher**: gives CPU control to the process picked (context switch, switch to user mode, jump to the proper location); **dispatch latency** = time to do that.
- **Nonpreemptive (cooperative)**: scheduling only when a process switches running→waiting or terminates. **Preemptive**: also when running→ready (interrupt) or waiting→ready. Preemption needs care with shared data.

### Criteria (exam: "name and describe five metrics")
| Metric | Definition | Goal |
|---|---|---|
| **CPU utilization** | % of time the CPU is busy | maximize (40% light … 90% heavy) |
| **Throughput** | processes completed per unit time | maximize |
| **Turnaround time** | completion time − arrival time (waiting to get in memory + ready queue + running + I/O) | minimize |
| **Waiting time** | total time spent in the ready queue (= turnaround − burst, for CPU-only jobs) | minimize |
| **Response time** | time from request submission to the **first response** (not output complete) | minimize; for interactive systems minimize the **variance** in response time |

### Algorithms
| Algorithm | Rule | Pre-emptive? | Starvation? | Notes |
|---|---|---|---|---|
| FCFS | first to arrive runs first | no | no | convoy effect (short jobs behind a long one), average wait often long |
| SJF | shortest next CPU burst first | no (SRTF is the preemptive form) | **yes** (long jobs) | **provably optimal** average waiting time, but next burst is not knowable; estimate with exponential average τₙ₊₁ = α·tₙ + (1−α)·τₙ |
| SRTF | preemptive SJF: run the process with shortest remaining time | yes | yes | |
| Priority | highest priority first | either | **yes** | solve with **aging** (raise priority over time) |
| Round robin | each process gets a time quantum q, then goes to the back of the queue | yes | **no** | if q is huge it degenerates to FCFS; if q is tiny, context-switch overhead dominates; usually 80% of bursts should be < q |
| Multilevel queue | separate queues per class, each with its own algorithm | | | foreground RR, background FCFS; fixed priority between queues or time-sliced |
| Multilevel feedback queue | processes move between queues based on behavior | | | most general and most complex; aging done by promoting |

- **Starvation exam T/F** (Fall 2026 and Spring 2026 midterm 1): starvation CAN occur without preemption (e.g., nonpreemptive priority/SJF) **T**; CAN occur with preemption (SRTF, preemptive priority) **T**; in FCFS **F**; in SJF **T**; does not occur in round robin **T**. Starvation is easy to prevent in FCFS and RR; in SJF and priority scheduling it needs **aging**. For two round-robin schedulers with quanta X and 2X: neither starves any process, since every process gets the CPU within (n−1)×q time units. The smaller quantum (X) gives a shorter worst-case wait for the next turn, so it is the one where starvation is "easier to prevent" in that sense. ⚠ The exam's key for that statement was unreadable in the scan, so check with your notes.
- If the quantum gets too large, RR becomes FCFS.

### Thread scheduling and multiprocessing
- **Process-contention scope (PCS)**: user-level threads compete among threads of the same process (many-to-one, many-to-many). **System-contention scope (SCS)**: kernel threads compete with all threads in the system. One-to-one systems (Windows, Linux, Solaris) use **SCS only**.
- **SMP scheduling**: common ready queue or per-CPU queues. **Processor affinity** (soft/hard): keep a thread on one CPU to preserve its cache. **Load balancing**: **push** and **pull** migration; migration invalidates caches, hence the tension with affinity.
- Multicore: **memory stall** → hardware threads (hyperthreading) hide it by switching threads.
- NUMA and heterogeneous multiprocessing (ARM big.LITTLE) also matter.

### Real-time
- **Soft** real-time: no guarantee, just gives priority to critical tasks. **Hard** real-time: must meet deadlines. Interrupt latency and **dispatch latency** must be bounded. Real-time processes usually have the highest priority.
- **Rate-monotonic**: static priority, shorter period = higher priority, preemptive. **EDF**: earlier deadline = higher priority (dynamic). **Proportional share**: allocate T shares, N shares → N/T of CPU time.
- POSIX: SCHED_FIFO (FCFS, **no** time slicing among equal-priority threads), SCHED_RR (time slicing).

### OS examples
- **Linux CFS**: default scheduler. It does **not** use fixed time slices tied to priority. It assigns each task a **proportion** of CPU time based on its **nice value** (−20 to +19, lower = higher priority; nice −20 maps to priority 100, +19 to 139). It identifies a **targeted latency** (an interval in which every runnable task should run at least once) and splits it by proportion. It tracks **vruntime** (virtual run time, decays slower for higher-priority tasks) and always runs the task with the **smallest vruntime** (kept in a red-black tree). Quiz T/F "CFS time quantum depends on relative priority" is **False** because there is no fixed quantum.
- **Windows**: preemptive, 32-level priority scheme (variable class 1–15, real-time class 16–31); highest-priority thread always runs; relative priorities within a class (e.g., NORMAL_PRIORITY_CLASS + HIGHEST = **10**).
- **Solaris**: six scheduling classes; **higher-priority threads get SHORTER quanta** in the interactive/time-sharing classes (lower priority = longer quantum), I/O-bound threads get higher priority after waiting for I/O. (From quizzes: interactive priority 35 → 80 ms quantum; priority 25 returning from sleep → 52.) Windows and Solaris do **not** give higher-priority tasks longer quanta (quiz T/F is False).
- **Algorithm evaluation**: deterministic modeling, queueing models, simulation, implementation.
