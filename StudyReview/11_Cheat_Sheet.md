# Cheat Sheet (memorize these)

## Formulas
| Topic | Formula |
|---|---|
| Waiting time | completion − arrival − burst |
| Turnaround | completion − arrival |
| Response | first run − arrival |
| Amdahl | 1 / (S + (1−S)/N); one part: 1 / ((1−f) + f/k) |
| Paging | page # = VA ÷ page size; offset = VA mod page size; PA = frame × page size + offset |
| Page table entries | 2^(address bits) ÷ page size |
| EAT with TLB | h(t + m) + (1−h)(t + L·m + m) |
| EAT with faults | (1−p)·ma + p·fault time |
| TLB reach | entries × page size |
| Disk capacity | surfaces × cylinders × sectors/track × bytes/sector |
| Disk transfer rate | sectors/track × bytes/sector × (RPM/60) |
| Avg rotational latency | ½ × 60/RPM |
| Bit vector size | disk size ÷ block size, in bits |
| Need (Banker's) | Max − Allocation |
| Circular buffer | empty: in == out; full: (in+1) % N == out |
| Internal fragmentation | last-page waste (average half a page) |

## Lists
- **Critical section**: mutual exclusion, progress, bounded waiting.
- **Deadlock conditions**: mutual exclusion, hold and wait, no preemption, circular wait.
- **Deadlock handling**: ignore, prevent, avoid (Banker's), detect and recover.
- **CPU metrics**: utilization, throughput, turnaround, waiting, response.
- **Process states**: new, ready, running, waiting, terminated.
- **Process memory**: text, data, heap, stack.
- **System-call types**: process control, file management, device management, information maintenance, communications, protection.
- **OS structures**: monolithic, layered, microkernel, modular, hybrid.
- **Thread models**: many-to-one, one-to-one, many-to-many.
- **Implicit threading**: thread pools, fork-join, OpenMP, GCD.
- **Page replacement**: FIFO (oldest), LRU (unused longest, past), OPT (unused longest, future); Belady = FIFO only.
- **Thrashing fixes**: working-set model, page-fault frequency, more RAM, fewer processes.
- **File allocation**: contiguous, linked (FAT), indexed (inode).
- **Free space**: bit vector, linked list, grouping, counting, space maps.
- **Consistency semantics**: UNIX, session (AFS), immutable shared.
- **Disk scheduling**: FCFS, SCAN, C-SCAN (SSD: FCFS/NOOP).
- **RAID**: 0 stripe, 1 mirror, 4 dedicated parity, 5 distributed parity, 6 double parity, 0+1, 1+0.
- **Distributed design issues**: robustness, transparency, scalability.
- **Migration types**: data, computation, process.
- **Hypervisors**: Type 0 firmware, Type 1 bare metal OS, Type 2 an application.
- **Name resolution**: DNS (name → IP), ARP (IP → MAC).

## Quick contrasts
| | A | B |
|---|---|---|
| Page fault vs segfault | valid page not in memory, OS loads it | illegal access, OS kills the process |
| Mutex vs semaphore | binary, ownership | integer, counts resources, ordering |
| Safe vs deadlock | safe ⇒ no deadlock | unsafe ⇒ may deadlock |
| Spinlock vs mutex | busy waits (multiprocessor, short hold) | blocks the thread |
| Process vs thread | own address space, PCB | shares code/data/heap/files; own stack/registers |
| Shared memory vs message passing | fast, needs synchronization | slower, kernel mediated |
| Ordinary vs named pipe | parent–child, unidirectional | any processes, persists in file system |
| Internal vs external fragmentation | wasted inside allocated block | free space split in holes |
| Paging vs segmentation | fixed size, no external fragmentation | variable size, base + limit, external fragmentation |
| Local vs global replacement | victim from own frames | victim from any process |
| Preemptive vs nonpreemptive | CPU can be taken away | process keeps CPU until it yields |
| Type 1 vs Type 2 | runs on hardware | runs as an app on a host OS |
| LAN vs WAN | small, fast | large, slower |
| Synchronous vs asynchronous replication | write remote and local before completing | batch later, possible loss |
| Write-through vs write-back | safe, slow | fast, risk of loss |
| Hard vs symbolic link | ⚠ same inode, second name | file holding a path |

## Code reminders
- `fork()` returns 0 in the child; `exec()` replaces the image; `wait()` reaps; zombie = terminated but not reaped.
- Semaphores: resource-count wait first, mutex second; initial values mutex=1, empty=n, full=0.
- `pthread_cond_wait` releases the mutex while waiting; `pthread_cond_signal` does not.
