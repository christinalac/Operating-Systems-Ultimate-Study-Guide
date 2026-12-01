# Chapters 18–19: Virtual Machines, Networks and Distributed Systems (Part 8, 15% of final)

---

## Chapter 18: Virtual Machines

### Overview and benefits
- **Virtualization**: provides a guest with a duplicate of the system's hardware; many guests run on one host, each believing it is in full control. Started with IBM mainframes (segregate users).
- **Host** = the physical system. **VMM / hypervisor** = software that creates and runs virtual machines. **Guest** = the OS running in a VM. **VCPU** = the virtual CPU state the VMM keeps for a guest.
- **Benefits**: **isolation/protection** (guests can't affect each other), **consolidation** (ten servers at 10% load onto one), **snapshots and cloning** (save and duplicate guest state), **live migration** (move a running guest between hosts), **templating**, safe OS research/development, **cloud computing** (IaaS).
- Virtualization lets operating systems run applications within other operating system environments.

### Building blocks (how a VMM runs a guest)
- The guest's "kernel mode" is really a **virtual kernel mode** running in physical **user mode**; the VMM runs in kernel mode.
- **Trap-and-emulate**: a privileged instruction executed by the guest **traps** to the VMM, which emulates it for the guest and returns control. Nonprivileged instructions run natively at full speed. Problem: some CPUs (x86 originally) had **special instructions** that behave differently in user vs kernel mode without trapping.
- **Binary translation**: VMM inspects the guest's instruction stream, translates the special instructions into safe equivalents, and **caches the translations** (VMware; about 5% overhead in the book's Windows boot test).
- **Hardware assistance**: Intel **VT-x** (root and non-root modes), AMD-V (host and guest modes) with VMCS state structures; **AMD RVI / Intel EPT** implement **nested page tables in hardware**.
- **Nested page tables (NPTs)**: the guest keeps its own page table (guest virtual → guest "physical"), and the VMM keeps NPTs that map guest physical → real physical. The VMM puts a pointer to the right NPT into the CPU when a guest runs.
  - **TLB concern (exam)**: NPTs **increase TLB misses**, and a miss is costlier because the page-table walk must go through the **guest table and then the VMM table** (two layers). The TLB must hold entries for the combined translation and be flushed or tagged (ASID-like) when switching between guests/VMM, so caching efficiency and TLB reach drop. Guest page-table changes (page faults) are intercepted by the VMM and also change the NPT. The book says "many other complexities need to be addressed to achieve reasonable performance".

### Types of VMMs (exam: define Type 1 and Type 2)
| Type | What it is | Examples | Notes |
|---|---|---|---|
| **Type 0** | **hardware-based**/firmware hypervisor; partitions the machine at boot, guests get dedicated resources | IBM LPARs, Oracle LDOMs | features in firmware; often needs OS modifications (paravirtualization) |
| **Type 1** | a **special-purpose operating system that runs natively on the hardware** (in kernel mode) and creates, runs and manages **guest operating systems**; "the data-center operating system" | VMware ESX, Citrix XenServer/Xen; general-purpose OSs that add VMM functionality (RedHat Enterprise Linux, Windows, Oracle Solaris), which offer fewer virtualization features | provides its own CPU scheduling, memory management, I/O, drivers, protection and security; supports snapshots, cloning, live migration |
| **Type 2** | an **application that runs on a standard host OS**; the host OS **does not know** virtualization is happening; it is just another process | VMware Workstation, VirtualBox, Parallels | little OS involvement; **poorer performance**; needs no changes to the host; good for learning/testing; needs admin privileges for hardware assistance |

- **Paravirtualization**: guest OS is **modified** to know it is virtualized and cooperates with the VMM (Xen). Smaller virtualization layer, more efficient.
- **Programming-environment virtualization**: part of the language design; programs run in a virtual environment (**Java Virtual Machine**, .NET CLR). Not a hypervisor.
- **Emulation**: the host has one architecture and the guest was compiled for another, so **every instruction is translated** (slow, but runs old programs/consoles). Emulation lets an OS run on non-native hardware.
- **Application containment** (containers, Solaris zones, Docker): one OS kernel, isolated user-space environments; much lighter than VMs; no separate guest OS.

### Virtualization and OS components
- **CPU scheduling**: VMM must schedule guests on physical CPUs; with **overcommitment** the guest's time quanta can be distorted (VMM may give each guest "virtual" time, steal time).
- **Memory management**: VMMs **overcommit memory**. Three ways to reclaim: **double paging** (VMM does its own paging; least efficient), **balloon driver** (a pseudo-device driver in the guest; VMM tells it to allocate/pin pages, creating memory pressure so the guest frees its least-used memory itself), **page deduplication** (hash/"thumbprint" samples, share identical pages).
- **I/O**: guests see virtual devices; VMM multiplexes physical devices. **Storage**: disk images as files, **P2V** and **V2P**. 
- **Live migration** (Type 0/1): (1) source VMM connects to target and gets permission; (2) target creates a new guest (VCPU, nested page table, state); (3) source sends all **read-only pages**; (4) sends all **read-write pages**, marking them clean; (5) repeats step 4 for pages dirtied meanwhile; (6) when the cycle is short, the source **freezes** the guest, sends the final VCPU state and last dirty pages, target resumes it, source terminates its copy. The network (MAC address) must be able to move; storage is typically network-attached (NFS/iSCSI) so it needn't move.
- Why VMMs do live migration easily: well-defined guest/VMM interface and little state per guest.

---

## Chapter 19: Networks and Distributed Systems

### Distributed systems: definitions
- **Distributed system** = a collection of **loosely coupled nodes** connected by a communication network; processors do not share memory or a clock (each has local memory). They can be **heterogeneous**.
- **Local resource** = a resource at the node that is using it. **Remote resource** = a resource at another node, accessed over the network.
- **Node** = a specific system (machine/host/processor). **Site** = the location of a machine; a site may hold one or more nodes.
- Configurations: **client–server**, **peer-to-peer** (no fixed server; equal responsibility), or hybrid.
- **Three reasons** to build one: **resource sharing**, **computation speedup** (including **load balancing**), **reliability** (one site fails, others continue).

### Network structure (exam: LAN vs WAN)
| | LAN (local-area network) | WAN (wide-area network) |
|---|---|---|
| Area | small: a building or a few adjacent buildings, home, office | large: a country or the world (the Internet) |
| Speed/error rate | **higher speed**, lower error rate | generally **slower**, higher error rate (backbone links can be very fast) |
| Technology | Ethernet (IEEE 802.3, 10 Mbps to 100 Gbps), WiFi (IEEE 802.11); **no central controller** (multiaccess bus); routers connect to other networks | telephone lines, leased lines, fiber, microwave, satellite; **routers** direct traffic among networks |
| Origin | early 1970s, substitute for mainframes | late 1960s, ARPANET (1968) |

### Communication structure (19.3)
- **Naming and name resolution**: remote processes are identified by the pair `<host name, identifier>`. A host name must be **resolved** to a host-id. Two ways: a file on every host listing all names and addresses (like compile-time binding; does not scale, the ARPANET's host file) or a distributed protocol (like execution-time binding): the Internet's **domain-name system (DNS)**. DNS resolves names such as `eric.cs.yale.edu` by examining the components in **reverse order** (the `edu` name server, then `yale.edu`, then `cs.yale.edu`). Hosts **cache** results, and secondary name servers back up primary ones.
- **ARP** maps an IP address to the Ethernet (MAC) address of a device on the local network (19.3.3).
- **Layered protocols**: the **OSI model** has 7 layers: 1 physical (bits), 2 data-link (frames, physical addresses), 3 network (packets, logical addresses, routing; **routers**), 4 transport (message transfer between nodes, ordering, flow control), 5 session, 6 presentation (format differences), 7 application. OSI is a teaching model that is not used in practice; **TCP/IP** is the stack the Internet uses. Each layer adds header information when sending and strips it when receiving.
- **Transport protocols**: **UDP** is unreliable (a bare-bones extension of IP plus a port number). **TCP** is **reliable and connection-oriented** and delivers a byte stream. Both use **port numbers** to direct packets to the waiting process (a socket is an IP address + port). Unique system-wide port numbers identify the process.
- Network OS vs distributed OS: in a **network operating system** users are aware of multiple machines and access remote resources by logging in (remote login) or transferring data (remote file copy, e.g., ftp, ssh); in a **distributed operating system** users access remote resources in the **same way as local resources**, and data and process migration are under OS control.

### Migration (exam: "list at least 4 things that could be migrated, what it is, how and why")
| What | How | Why |
|---|---|---|
| **Data migration** | transfer the **whole file** to the user's site (simple, wasteful), or only the **needed portions** (like demand paging; used by most modern systems); handle data translation between sites (character codes, integer sizes) and copy modified data back | file is needed locally; avoid repeated remote access |
| **Computation migration** | send the **computation** (RPC to a procedure at the remote site, or a message that creates a process at the remote site), return only the result | if transferring the data takes longer than running the remote command; e.g., summarizing many large files stored at different sites |
| **Process migration** | run an entire process, or parts, at another site; either hidden from the user (load balancing/speedup among homogeneous systems) or user-specified (hardware/software preference) | **load balancing**, **computation speedup**, **hardware preference** (e.g., GPU for matrix inversion), **software preference** (software only at one site), **data access** (data too large to move). Java applets/JavaScript are a Web form of process migration |
| **VM / guest live migration** (Ch18) | copy memory pages iteratively then freeze and switch | balance load, hardware maintenance with no downtime |
| **Files (replicas)** in DFSs (Ch19.7) | file migration to balance storage, location independence | balance storage utilization |

### Design issues (exam: "name and describe the three design issues the book mentions")
1. **Robustness**: the system must withstand failures (link, host, site, message loss). It must **detect** failures (a **heartbeat** "I-am-up" message at fixed intervals plus "Are-you-up?" probes with a timeout; you can detect that a failure occurred but not distinguish link failure, host failure and message loss with certainty), **reconfigure** (update routing tables, elect a new coordinator, avoid **two coordinators** after a network partition), and **recover** (integrate the repaired site: update its tables, undelivered messages, transaction log). **Fault tolerance** = continue to function, possibly degraded in proportion to the failure. Tools: redundant paths and hardware, **RAID**.
2. **Transparency**: users should not need to know whether a resource is local or remote, or where; also **user mobility** (log in anywhere and get your environment). Hides **location**, **migration**, **replication**, etc.
3. **Scalability**: the ability to adapt to increased load (more users, resources, data). A scalable system degrades gracefully and saturates later. Adding machines can clog the network; designs should **distribute control and data**; use **compression** and **deduplication** to reduce storage and network cost.

### Distributed file systems (DFS)
- **Service** (software entity on one or more machines providing a function), **server** (service software on a machine), **client** (process that invokes the service). A DFS's clients, servers, and storage are dispersed across machines. Ideal: looks like a conventional centralized file system; **performance** = time to satisfy requests.
- **Two models**: **client–server** (NFS, OpenAFS): the server stores files and metadata and authenticates; clients cache. **Cluster-based** (**Google File System, Hadoop HDFS**): a **metadata server** + many **data servers** that hold **chunks** of files, each chunk **replicated** (e.g., 3 times); built for large parallel data processing (MapReduce); HDFS allows append-only writes by a single writer; GFS allows random writes and concurrent writers; non-POSIX API.
- **Naming and transparency**: naming is a mapping between logical and physical objects. **Location transparency**: the name does not reveal the physical location. **Location independence**: the name need not change when the location changes (stronger; supports file migration). Most DFSs give static location transparency; OpenAFS supports location independence.
- **File replication** (exam: "problems it addresses, how it fixes them, problems it creates"):
  - **Addresses**: **availability/fault tolerance** (the file is still reachable if a server, disk or link fails) and **performance** (read from a nearby or lightly loaded replica; load balancing; fewer network hops; reads can be served in parallel).
  - **How**: keep several copies at different servers; the **naming mapping returns the set of replica locations** and hides the existence of multiple copies (transparency); the system picks a replica.
  - **Problems created**: **consistency** (an update to one replica must reach all others "as soon as possible"; concurrent updates can conflict), more **storage**, extra network traffic and **write cost**, **choosing** the replica and keeping the **mapping** itself consistent (replicating the mapping is hard because location independence means the mapping changes; OpenAFS uses location-independent low-level file identifiers), plus **failure during update** leaving replicas out of sync (for example a partitioned network or crashed server).
  ⚠ The book mentions replication in several places but has no single list of its drawbacks. The answer above combines Sections 1.x (replicas), 11.8.3 (replication), 19.6 (cluster DFS) and 19.7 (naming), so use your class notes for the professor's exact wording.
- **Remote file access** (19.8): **remote service** (each access goes to the server, like a disk access per request) vs **caching** (copy blocks or whole files to the client, work on the copy; reduces network traffic and disk I/O; like **network virtual memory**). Keeping caches consistent with the master copy = the **cache-consistency problem**.
  - **Cache location**: disk (reliable, survives crashes) vs main memory (faster, allows diskless workstations, one mechanism for server and client).
  - **Cache-update policy**: **write-through** (reliable, slow writes), **delayed write / write-back** (fast, unwritten data lost on a crash; flush on eviction or periodically as UNIX does), **write-on-close** (OpenAFS).
  - **Consistency check**: **client-initiated** (the client asks the server whether its cached copy is valid) vs **server-initiated** (the server tracks who caches what and reacts, e.g., disables caching on conflicting opens).
  - NFS = remote service augmented with client/server memory caching; OpenAFS caches whole files in large chunks (64 KB), write-on-close, session semantics.

### Final-exam style answers: quick versions
- **Type 1 vs Type 2 hypervisor**: Type 1 runs directly on hardware as a special-purpose OS managing guest OSs (VMware ESX, Xen). Type 2 is an application running on a host OS, which doesn't know about the virtualization (VirtualBox, VMware Workstation); more overhead and less feature support.
- **Why do nested page tables raise TLB concerns?** NPTs cause more TLB misses, and each miss costs a two-level walk (guest table, then VMM table). Switching between guests needs TLB tagging or flushing.
- **LAN vs WAN**: small area/high speed/low error rate vs wide area/slower/more errors, joined by routers.
- **Local resource, remote resource, node, site**: see definitions above.
