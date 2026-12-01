# Chapters 11–12: Mass Storage and I/O Systems (Part 5, 15% of final)

---

## Chapter 11: Mass-Storage Structure

### Hard disk drives (HDD)
- **Platters** (double-sided; a **read–write head** per surface on a common **disk arm**). Each surface is divided into circular **tracks**, tracks into **sectors** (512 B traditionally, 4 KB now). The tracks at one arm position on all platters make a **cylinder**.
- Drives spin at 5,400 / 7,200 / 10,000 / 15,000 RPM.
- **Positioning time (random-access time)** = **seek time** (move arm to the cylinder) + **rotational latency** (wait for the sector to rotate under the head).
- **Transfer rate** = rate data flows between drive and computer. Stated rates are higher than effective rates.
- A **head crash** = head touches the surface; data is lost unless backed up or RAID protected.
- Disk is addressed as a 1-D array of **logical blocks**.
- **Constant angular velocity (CAV)**: disk spins at constant RPM; outer tracks hold more sectors per track (zoned), so the data rate is higher at the outer edge. Number of sectors per track increases from inner to outer zone while angular velocity stays constant.

**Calculations (exam: capacity and transfer rate):**
- `capacity = surfaces × cylinders × sectors per track × bytes per sector`; surfaces = 2 × platters if double-sided.
- `rotations per second = RPM / 60`.
- `transfer rate (sustained, one track per rotation) = sectors/track × bytes/sector × rotations per second`.
- `average rotational latency = ½ × (60 / RPM)` seconds.
- Example from your exam style: 6000 RPM, 4 double-sided platters (8 surfaces), 1024 cylinders, 256 sectors/track, 4096 B/sector. **Capacity** = 8 × 1024 × 256 × 4096 = 8,589,934,592 B = **8 GiB**. **Transfer rate** = 256 × 4096 × 100 rev/s = **104,857,600 B/s = 100 MiB/s**. ⚠ The cylinder count in your scan was unreadable ("1021" or "1024"); redo with the printed value.
- At **12,000 RPM**: capacity does **not** change; transfer rate **doubles** (200 MiB/s); each rotation takes half as long (5 ms instead of 10 ms), so average rotational latency halves (2.5 ms instead of 5 ms). Seek time unchanged. More heat/vibration/power, and the controller/bus must keep up.

### Nonvolatile memory (NVM) / SSD
- Electrical, no moving parts: no seek time or rotational latency; **faster, more reliable, lower power**; **more expensive per MB**, less capacity than HDD.
- NAND flash is read and written in **pages**, but **cannot be overwritten**: it must be **erased** first, and erase works on a **block** (several pages). Read fastest, write slower, erase slowest. Cells wear out after about 100,000 program-erase cycles; lifespan measured in **drive writes per day (DWPD)**.
- Controller algorithms: **flash translation layer (FTL)** maps logical blocks to valid physical pages and tracks which blocks can be erased; **garbage collection** copies good data out of mixed blocks so they can be erased; **over-provisioning** (often 20%) reserves space for this; **wear leveling** spreads erases evenly; ECC per page. **Write amplification** = extra internal I/O caused by garbage collection.
- Interfaces: SATA (most common), SAS, USB, fibre channel; **NVMe** attaches to the PCIe bus: **both higher throughput and lower latency** than other methods.
- **Volatile memory as storage**: RAM drives (`tmpfs`, `/tmp`) = fastest, lost on power-off.
- **Magnetic tape**: slow random access, used for backup and archives.

### Disk scheduling (HDD) — exam: "discuss the algorithms, fairness and timeliness, for HDDs and SSDs"
Request queue (book example): 98, 183, 37, 122, 14, 124, 65, 67; head starts at 53; cylinders 0–199.

| Algorithm | Rule | Total head movement | Notes |
|---|---|---|---|
| **FCFS** | serve in arrival order | **640** cylinders | intrinsically **fair**; wild swings (122 → 14 → 124); does **not** consider head position (the only one that doesn't) |
| **SCAN (elevator)** | head sweeps to one end servicing requests, reverses at the end | **236** (53 → 0, then 0 → 183) | a request just ahead of the head is served quickly, one just behind it waits for a full sweep; **less total head movement than C-SCAN** |
| **C-SCAN** | sweep one way servicing requests; at the end jump back to start without servicing; treat cylinders as a circular list | **382** when the return jump (199 → 0) is counted | **more uniform wait time** than SCAN |
| LOOK / C-LOOK | like SCAN/C-SCAN but turn around at the last request, not the disk end | LOOK = 208 for this example | what is actually implemented |

- SCAN and C-SCAN do better under **heavy load** (less starvation), but starvation is still possible.
- When the queue has one request, all algorithms behave like FCFS.
- Linux: **deadline** scheduler (separate read and write queues sorted by LBA, plus FCFS queues with an age limit of 500 ms to avoid starvation; reads get priority because processes block on reads), **NOOP** (FCFS with merging of adjacent requests, preferred for fast NVM), **CFQ** (default for SATA; real-time, best-effort, idle queues).
- ⚠ **SSTF** (shortest seek time first) is a standard algorithm, but this edition of the book only covers FCFS, SCAN, C-SCAN. Mention SSTF only as "serves the closest request; can starve far requests" if you want the extra detail.
- **NVM scheduling**: no head to move, so scheduling mostly **FCFS**; NOOP merges adjacent requests. Read service time is uniform; write time is not. **SSDs commonly use FCFS (or NOOP), not SCAN** (quiz answer: "none of the above"). Fairness is easy for SSDs since position doesn't matter; for timeliness the scheduler can favor reads. 

### Error detection and correction
- **Parity bit** (XOR of bits; detects any single-bit error; a double-bit error may go undetected). **Checksum** (modular arithmetic). **CRC** (hash, detects multi-bit errors, common in networking). **ECC** corrects as well as detects: if few bits are wrong it's a recoverable **soft error**; if too many, an **uncorrectable hard error**. Disks use per-sector ECC; flash uses per-page ECC.

### Storage device management
- **Low-level (physical) formatting**: write header/data/trailer for each sector (done at the factory). **Partition** the device (groups of blocks, treated as separate devices), create a **volume** with a file system (**logical formatting**). Raw I/O (no file system) is used by some databases.
- **Boot**: bootstrap loader in firmware loads the **boot block/boot loader** from the boot partition (**MBR**) which loads the kernel.
- **Bad blocks**: sector sparing (remap to a spare), sector slipping.

### Swap-space management
- Swap space is an extension of main memory for virtual memory. Placed in a **raw partition** (fast) or a **file in the file system** (flexible).
- Linux **swap map**: array of counters, one per page slot. **0 = slot is available**; **N > 0 = slot is occupied and the page is shared by N processes**. 
- Solaris 1: swap space is only used as backing store for pages of **anonymous memory** (stack, heap, uninitialized data); code pages are re-read from the file system. Later Solaris allocates swap space only when a page is forced out of memory.

### Storage attachment
- **Host-attached** (SATA, USB, FC, NVMe). **Network-attached storage (NAS)**: shared via RPC over a LAN with **NFS** (UNIX/Linux) or **CIFS** (Windows), appears as a file system. **Cloud storage**: API-based. **Storage-area network (SAN)**: private network (FC, iSCSI, InfiniBand) sending **logical blocks**, lets multiple hosts share storage arrays.

### RAID (exam: advantages, read/write performance, why they exist)
RAID = redundant arrays of independent disks: improve **reliability** (redundancy) and **performance** (parallel access). More drives → more failures, so redundancy is needed. **Striping** spreads data across drives (performance); **mirroring** duplicates data (reliability); **parity** (XOR) saves space compared with mirroring.

| Level | Method | Usable capacity (N drives) | Reliability | Performance |
|---|---|---|---|---|
| **0** | block-level striping, **no redundancy** | N | none; any drive failure loses data | best read/write speed; high-performance apps where data loss is OK |
| **1** | mirroring | N/2 | survives one failure (per pair) | reads can come from either copy (faster reads); write goes to both (write speed like one drive); 100% storage overhead |
| **4** | striping + one dedicated **parity** drive | N − 1 | survives one failure | big reads/writes fast; **small write = read-modify-write: 4 drive accesses**; the parity drive is a bottleneck |
| **5** | striping + **distributed parity** | N − 1 | survives one failure | like 4 without a parity bottleneck; **most common parity RAID** |
| **6** | P + Q double redundancy (extra ECC, Galois field math) | N − 2 | survives **two** failures | slower writes than 5 |
| **0+1** | stripe the drives, then mirror the stripe | N/2 | one drive failure takes out a whole stripe | high performance + reliability, 2× drives |
| **1+0** | mirror pairs, then stripe the pairs | N/2 | **better than 0+1**: a single failure leaves the mirror partner and all others | high performance + reliability, 2× drives |

- RAID 4 vs 1: less storage overhead; N-way striping gives N× transfer rate. Parity computation can make writes slower, mitigated by hardware controllers/NVRAM.
- Implemented in volume-management software, in the host bus adapter, in the storage array, or in the SAN layer. **Hot spare**: drive reserved to rebuild automatically.
- **Replication** (copy writes between sites). **Synchronous** replication: each block is written **locally and remotely before the write completes** (safe, slower). **Asynchronous**: writes are grouped and sent later (faster, possible data loss if the primary fails; quiz T/F "async writes both before completing" = False).
- **Object storage** (self-describing objects, big data), **snapshots**.

---

## Chapter 12: I/O Systems

### I/O hardware
- Devices connect via **ports**, **buses** (PCIe; **expansion bus** connects relatively **slow** devices, not high-speed; high-speed devices attach to the main bus), and **controllers** (device controller = circuit board for a device; e.g., **serial-port controller is simple** while a **fibre-channel bus controller is complex** and is often a separate board/host-bus adapter).
- CPU talks to controllers via **I/O instructions** or **memory-mapped I/O** (control registers mapped into address space).
- A controller's registers: data-in, data-out, status, control.
- **Polling (busy-wait handshake)**: host reads the **busy** bit until clear, sets **write** and puts data, sets **command-ready**; controller sets busy, does the work, clears command-ready/busy. Inefficient when polling repeatedly rarely finds the device ready.
- **Interrupts**: CPU has an **interrupt-request line**; **maskable** interrupts can be disabled (a maskable interrupt can be disabled; **nonmaskable** ones cannot) for critical sections; **interrupt vector** dispatches to the handler; **interrupt chaining**; priority levels; the same mechanism handles **exceptions/traps** (page faults, system calls: software interrupts).
- **DMA**: CPU gives the **DMA controller** a source, destination, and count; the controller moves the whole block and interrupts **once when done**. **Cycle stealing**: the DMA controller takes the memory bus from the CPU briefly (slows CPU computation) but total performance is better. DMA can transfer to/from several blocks (scatter-gather).
- **Dedicated devices** (like a tape drive/printer in use) cannot be shared by many processes at once; **sharable** devices (disks) can.

### Application I/O interface
- Device drivers hide differences behind a standard interface (block, character-stream, network, clocks and timers). 
- **Block devices** (`read`, `write`, `seek`; memory-mapped files layer on this). **Character devices** (`get()`, `put()`). **Network devices** (sockets, `select()`). **Clocks/timers** (current time, elapsed time, programmable interval timer).
- **Blocking** I/O: process suspended until I/O completes (easy to use). **Nonblocking**: returns immediately with whatever is available. **Asynchronous**: starts the I/O and continues; completion signaled later.
- **Vectored I/O** (scatter-gather): one system call performs **multiple I/O operations involving multiple locations** (quiz: "single location" is False).
- **Escape (back-door) interface** (`ioctl()`): transparently passes arbitrary commands from an application to a device driver.
- A UNIX path name does **not** include a device name (devices appear as files in `/dev`; MS-DOS uses a separate device name space like `C:`).
- An I/O system call returns more than one bit of status (an error code or amount transferred, etc.).
- Trend: an increasingly **broad variety** of I/O devices; drivers encapsulate oddities and present a **standard** interface to the I/O subsystem.

### Kernel I/O subsystem (services)
- **I/O scheduling** (queue per device). **Buffering** (store data during transfer to cope with speed mismatch, different transfer sizes, copy semantics). **Caching** (a *copy* of data kept in faster storage for repeated access; buffer may hold the only copy). **Spooling** (a buffer holding output for a device that can't interleave requests, e.g., a printer). **Device reservation**. **Error handling**. **I/O protection** (all I/O instructions are privileged; users use system calls). Kernel data structures (open-file table, etc.).
- Principles to improve I/O efficiency: reduce the number of context switches; reduce the number of times data is **copied** in memory between device and application; reduce frequency of interrupts (large transfers, smart controllers, polling when appropriate); **increase concurrency** with DMA; move processing primitives into **hardware** (controllers) so they run concurrently with the CPU and bus; balance CPU, memory, bus, and I/O performance.
- **Power management on mobile devices** (techniques): **component-level power management**, **wakelocks** (prevent a device from sleeping), **power collapse** (put a device into a deep sleep state with minimal power).

### Transforming I/O requests and STREAMS
- A request (e.g., read a file): check the buffer cache; if not found, system call → I/O subsystem → driver → controller → DMA → interrupt → handler → return data. **Name translation** maps names (path → device).
- **STREAMS**: modular, incremental way to build drivers and protocols; stackable modules (stream head, modules, driver end) passing messages in both directions.
- **Performance**: I/O calls are costly because of context switches across the protection boundary, interrupt handling, and copying between kernel buffers and application space.
