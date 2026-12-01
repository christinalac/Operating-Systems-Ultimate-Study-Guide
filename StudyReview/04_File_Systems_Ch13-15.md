# Chapters 13–15: File Systems (Part 6, 15% of final)

---

## Chapter 13: File-System Interface

### File concept
- A file is a named collection of related information on secondary storage; the OS maps it to physical storage. It is a **sequence of logical records** (a byte, a line, or a structured item). The set of attributes **differs between OSs**.
- **Attributes** (exam: "list attributes that need to be stored and where they are stored"):
  - **Name** (human-readable), **identifier** (unique tag, usually a number, identifies the file within the file system), **type**, **location** (pointer to device and location on it), **size**, **protection** (who can read/write/execute), **time, date, user identification** (creation, last modification, last use), and sometimes extended attributes (checksum, etc.).
  - Typically stored in the **directory structure** (which itself lives on secondary storage) or in a per-file structure (**FCB/inode**) that the directory entry points to by identifier.
- **Operations**: create, write, read, reposition within file (**seek**), delete, truncate; plus open/close.
  - Reading and writing use the **same current-file-position pointer** (kept per process per open file).

### Open-file tables (exam: "where is it stored and what attributes?")
- `open()` searches the directory, copies the entry into the **open-file table**, and returns a pointer/index (UNIX **file descriptor**, Windows **file handle**). `create()` and `delete()` act on closed files.
- **Two levels** in kernel memory (RAM, not on disk):
  - **System-wide open-file table**: process-independent info. A **copy of the FCB**, file location on disk, size, dates, **open count** (how many processes have it open; entry removed when it reaches 0).
  - **Per-process open-file table**: entry per file this process has open, pointing to the system-wide entry. Holds the **current file position (file pointer)**, **access mode** (read/write/etc. as opened), access rights, accounting info.
- What is stored in the open-file table that is **not** already stored in the file system on disk: **open count**, **current file pointer/position**, **access mode** of this open, pointer to the system-wide entry, lock information, a cached copy of the FCB. The file name may not even be stored (not needed once the FCB is found).
- **File locks**: shared (reader) vs exclusive (writer). **Mandatory** (OS enforces) vs **advisory** (programmers must check; Linux).

### File types
- Common implementation: type in the **extension** (name.extension); extensions are only "hints" for applications in UNIX/Windows. The OS recognizing a type lets it operate on the file sensibly.
- Book table: executable (exe, com, bin), object (obj, o), source code (c, java, perl, asm), batch (bat, sh), markup (xml, html, tex), word processor (docx, rtf), library (lib, a, so, dll), print/view (gif, pdf, jpg), archive (rar, zip, tar), multimedia (mpeg, mov, mp3, mp4, avi).
- macOS: file has a **creator attribute** set by the OS. UNIX uses a **magic number** at the start of some binary files.
- ⚠ **Linux/UNIX file types** (the exam asks this twice; the book does not list them in one place, so these come from `ls -l` conventions; confirm with your class notes):

| First char of `ls -l` | Type | Description |
|---|---|---|
| `-` | regular file | ordinary data/text/executable |
| `d` | directory | file holding a list of names and file identifiers |
| `l` | symbolic (soft) link | file containing the path to another file |
| `c` | character special file | device read/written byte by byte (terminal, keyboard) |
| `b` | block special file | block device (disk) |
| `p` | named pipe (FIFO) | IPC channel with a name in the file system (book 3.7.4.2) |
| `s` | socket | local IPC endpoint (UNIX-domain socket) |

  In code, `stat()` and the `S_ISREG`, `S_ISDIR` macros distinguish them (exam coding question allowed "regular, directory, other").

### File structure and access
- **Internal structure**: files are made of logical records mapped to physical blocks; **internal fragmentation** happens in the last block. Logical record length is **not** fixed by an OS (it may be a byte, a line, or a bigger item).
- **Access methods**: **sequential** (read next, write next, reset; most common), **direct/relative** (read n, write n; random access; database), **index** (index with pointers to blocks; binary search the index, then access).

### Directory structure
Operations: search, create, delete, list, rename, traverse the file system.

| Structure | Features | Problems |
|---|---|---|
| **Single-level** | all files in one directory | name collisions, grouping is hard |
| **Two-level** | **MFD** (master file directory) → one **UFD** (user file directory) per user; the MFD is searched when a user logs in | no sharing between users, hard to group |
| **Tree-structured** | arbitrary-depth subdirectories; **absolute path** (from root) and **relative path** (from the **current directory**) | no sharing |
| **Acyclic-graph** (UNIX) | **shared files and directories** through **links** (hard links, symbolic links) | **aliasing** (two names for one file), deletion (dangling pointers; use reference counts or back-pointers) |
| **General graph** | cycles allowed | need cycle detection and **garbage collection** to reclaim space |

- **UNIX uses an acyclic-graph directory.** Windows also allows links/shortcuts.
- **Mounting** (Ch15) joins file systems into one tree.

### Protection
- Types of access: read, write, execute, append, delete, list. Controlled with **access-control lists (ACL)** (per file: user and permitted operations), or UNIX **owner/group/others × rwx** (9 bits).
- Other methods: passwords (per file; hard to manage).

### Memory-mapped files (exam: "performance problem with read()/write() that memory mapping solves")
- **Problem**: every `read()`/`write()` is a **system call** (context switch into the kernel) and data is **copied twice** (device → kernel buffer → user buffer). That is slow for lots of small accesses.
- **Memory-mapped file** (`mmap()`): map the file's disk blocks to pages in the process's address space. The first access causes a **page fault** that demand-pages a block from the file system into a **page frame**; later accesses are **ordinary memory reads/writes** (no system call, no extra copy) via the page cache. The file I/O is treated as routine memory access. It **simplifies and speeds up** file access, and several processes can map the same file to **share data**. Writes are flushed to disk periodically or on `close()`/`munmap()`.
- Memory-mapped I/O is also used for device registers (Ch12).

---

## Chapter 14: File-System Implementation

### Layers of a file system (from the hardware up)
1. **I/O control**: device drivers and interrupt handlers.
2. **Basic file system**: issues generic commands to the drivers to **read and write physical blocks** on the storage device; manages buffers and caches.
3. **File-organization module**: knows files and their logical blocks, translates **logical block addresses to physical blocks**, and handles **free-space management**.
4. **Logical file system**: manages **metadata** (directory structure, **FCB**), protection, and passes requests down.
(Then application programs.) Layering reduces code duplication but adds overhead. Common file systems: FAT, ext4, NTFS, UFS, ZFS, APFS, WAFL.

### On-disk and in-memory structures (exam: "briefly list and describe the file system structures")
**On disk:**
- **Boot control block** (per volume): information needed to boot an OS from the volume (UFS: boot block; NTFS: partition boot sector).
- **Volume control block** (per volume): number of blocks, block size, free-block count and pointers, free-FCB count and pointers (UFS: **superblock**; NTFS: master file table).
- **Directory structure** (per file system): organizes files (UFS: names + inode numbers; NTFS: master file table).
- **Per-file file control block (FCB)**: permissions, dates, owner/group/ACL, size, data-block pointers (UFS: **inode**; NTFS: row in the **MFT**).

**In memory:**
- **Mount table** (each mounted volume), **directory-structure cache**, **system-wide open-file table**, **per-process open-file table**, **buffers** holding file-system blocks.
- Loaded at **mount** time, updated during operations, discarded at **dismount**.
- Creating a file: logical file system allocates an FCB, reads the directory into memory, adds name + FCB, writes it back.

### Directory implementation
- **Linear list**: simple, linear search (slow). **Hash table**: fast lookup; fixed size, collisions; damage to the table or a crash can make the directory inconsistent.

### Allocation methods

| Method | Idea | Pros | Cons |
|---|---|---|---|
| **Contiguous** | each file occupies consecutive blocks; directory has start + length | simple; **fast sequential and direct access** (few seeks) | **external fragmentation**; file growth hard (need to know size); **extents** (a contiguous chunk plus links to further extents) help |
| **Linked** | each block holds a pointer to the next block; directory has first (and last) block | **no external fragmentation**; files can grow | **poor direct access** (follow pointers); space for pointers; **reliability** (lost pointer breaks the chain); clusters mitigate |
| **FAT** (variant of linked) | a **file-allocation table** at the start of the volume, one entry per block holding the next block number; **unused blocks have value 0** | direct access better because the table is cached; **incorporates free-block accounting into the allocation data structure** | extra seeks to the table if not cached |
| **Indexed** | an **index block** holds all block pointers of a file | **direct access**, no external fragmentation | index-block overhead (even for tiny files); large files need linked index blocks, **multilevel index**, or **combined scheme** |

- **UNIX inode** = **indexed allocation** (combined scheme): the inode holds attributes plus **direct pointers** (first 12 blocks), a **single indirect**, a **double indirect**, and a **triple indirect** pointer.
- **Pointer size limits file size**: 32-bit pointers can address 2^32 = **4 GB** of data (quiz); 64-bit pointers remove the limit in practice.

### Free-space management
- **Bit vector (bitmap)**: 1 bit per block (1 = free, 0 = allocated in the book). Simple, efficient to find the first or n consecutive free blocks, but must be kept in memory to be fast.
  - **Size = disk size / block size, in bits**. 1 TB disk with **4 KB** blocks: 2^40 / 2^12 = 2^28 bits = 2^25 bytes = **32 MB** (book). 1 TB disk with **512-byte** blocks: 2^40 / 2^9 = 2^31 bits = 2^28 bytes = **256 MB**. 1.3 GB with 512-byte blocks: about 332 KB.
- **Linked list** of free blocks (no wasted space, slow to traverse). **Grouping** (a free block stores addresses of n−1 free blocks and one pointer to the next group). **Counting** (store start + count of contiguous free blocks). **Space maps** (ZFS: metaslabs, logs of changes, balanced trees). **TRIM**: tells SSDs which blocks are free so the device can erase them.

### Efficiency and performance
- Efficiency depends on allocation method, directory algorithms, and what is stored in the directory entry (e.g., last-access time).
- **Caching**: **buffer cache** (disk blocks) vs **page cache** (pages, used for memory-mapped files). **Unified virtual memory** uses **page caching** to cache **both process pages and file data** (avoids **double caching**, where a file is cached in both caches). **Unified buffer cache** does the same for read()/write().
- **Synchronous** writes (immediately, in order; metadata) vs **asynchronous** (buffered; most writes).
- **Sequential access optimizations**: **free-behind** (remove a page from the buffer as the next is requested) and **read-ahead** (read the requested page plus the next several into the cache).

### Recovery
- **Consistency checking** (`fsck`, chkdsk): compare directory structure with disk contents, repair; can be slow.
- **Log-structured (journaling) file systems**: metadata changes are written to a **log (journal)** as transactions; when committed they are replayed to the file system. After a crash, **replay uncommitted/committed transactions** instead of scanning the whole disk. Faster recovery, better metadata performance.
- **Backups**: full and incremental. **Snapshots**: view of the file system before the last update.

### WAFL (Write Anywhere File Layout)
- NetApp's file system for network file servers. Block-based, **never overwrites** blocks (writes anywhere), can take **snapshots** cheaply, runs on **RAID 4**, uses an **NVRAM cache**. It is meant for use as a **distributed file system** (a file server) and can serve files via **NFS, CIFS, iSCSI, FTP, and HTTP**.

---

## Chapter 15: File-System Internals

### File systems and mounting (exam: define partitions, volumes, mount point, file system)
- **Partition**: a contiguous group of blocks on a storage device, treated by the OS as a separate device (a disk can have **many partitions**, each with a different file system or used raw).
- **Volume**: a unit of storage holding a file system; can be one partition or **several partitions/devices combined** by a **volume manager** (RAID, striping).
- **File system**: the structures and code that organize files and directories in a volume (ext4, NTFS, UFS, ZFS, FAT...).
- **Mount**: attach a file system to the name space. The OS needs the device name and the **mount point** (the **location in the directory structure where the file system is attached**, typically an **empty directory**, for example `/home`). The OS verifies the device holds a valid file system, then records the mount in its mount table. **Unmounted file systems cannot be accessed.** Mounting over a non-empty directory hides its existing files until unmount.
- Layouts: **seamless** (one tree; UNIX) vs **distinct** (separate designators; Windows drive letters).
- **Root partition**: contains the **OS kernel** and is **mounted at boot time**. The system needs at least **one bootable file system**; a **boot loader** finds and loads the kernel; multiple bootable partitions let the administrator choose.
- **Raw partitions** (no file system) are used for swap space and some databases.

### File sharing
- Multi-user systems need sharing and protection: **owner, group, others** with user ID and group ID in the metadata.
- **Remote file systems**: ftp (manual transfer), **distributed file system (DFS)** (transparent, remote directories mounted), WWW (anonymous access). **Client–server** model: server specifies what is available; the client mounts and accesses. Client identification by IP address or credentials is insecure (spoofing) so systems use **encrypted keys / Kerberos**; **distributed information systems** (DNS, NIS, LDAP, Active Directory) unify user name space.
- **Failure modes**: local FS can fail (disk, directory corruption, cable); remote FS adds network failure and server failure. Handled by **stateless** protocol (NFS v3: each request carries all needed information, so the client can just retry after a server crash) or state recovery.

### Virtual file system (VFS)
- Three layers: **file-system interface** (open, read, write, close, file descriptors) → **VFS layer** → **file-system implementations** (local types, remote NFS).
- VFS (1) separates generic operations from implementation, so several file-system types coexist, and (2) uses a **vnode** as a **network-wide unique** file designator. (**UNIX inodes are unique only within a single file system.**)
- Linux VFS objects: **inode** (a file), **file** (an open file), **superblock** (a file system), **dentry** (a directory entry), each with a function table.

### Consistency semantics (exam style: define and compare)
| Semantics | Behavior | Example |
|---|---|---|
| **UNIX** | writes to an open file are **immediately visible** to other users that have it open; processes can share the **file pointer**; a single image of the file | local UNIX FS |
| **Session** | writes are **not visible** to others who have the file open; after close, changes are visible **only in sessions that start later**; a file can have **several images at once** | Andrew File System (AFS) |
| **Immutable-shared-files** | once declared shared, the file **cannot be modified**; its name cannot be reused | simple in distributed systems |
- **NFS** is **not fully consistent with UNIX semantics** (client caching delays).

### NFS (Network File System)
- Implementation and specification for accessing remote files over LANs/WANs; independent machines with independent file systems; sharing on explicit request, transparent. Any directory can be **mounted remotely on top of a local directory**.
- **Built on RPC** (and XDR) over TCP or UDP/IP. **Mount protocol** sets up the initial logical connection; the **NFS protocol** provides RPCs (search a directory, read directory entries, manipulate links, read/write, get attributes). 
- NFS v3 is **stateless** (server keeps no information about clients between requests; each RPC is self-contained and **idempotent**). A single NFS write RPC is atomic, but a `write()` system call may be split into several RPC writes, and the NFS protocol does **not** provide concurrency-control mechanisms (quiz answer). Path-name translation is done one component at a time. Client-side name, attribute and data caches speed things up. Statelessness makes NFS **resilient and easy to implement** but **insecure** (forged read or write requests could be accepted).
- Mnemonic: NFS = RPC based, stateless, mount protocol, client + server layers inside the VFS, no concurrency control, not strict UNIX semantics.
