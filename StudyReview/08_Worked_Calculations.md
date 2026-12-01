# Worked Calculations

Every number here was computed by script and cross-checked with the textbook's own examples where one exists. Where your scanned exam was unreadable, I give the method and my own numbers. Redo each one by hand before the exam.

---

## 1. CPU scheduling (Gantt charts and average waiting time)

**Formulas** (for jobs with arrival time `a`, burst `b`, completion time `c`):
- Turnaround = `c − a`. Waiting = `c − a − b`. Response = `first time on CPU − a`.
- Context-switch time assumed 0 on your exams.

**Tie-breaking rules to state on the exam**: ties go to the earlier arrival. In round robin, a process that arrives at the same moment a quantum ends goes into the queue **before** the preempted process.

### Book examples (verify your method on these first)
| Example | Schedule | Average wait |
|---|---|---|
| FCFS: P1=24, P2=3, P3=3 (all arrive at 0) | P1 0–24, P2 24–27, P3 27–30 | waits 0, 24, 27 → **17** |
| SJF: P1=6, P2=8, P3=7, P4=3 (all at 0) | P4 0–3, P1 3–9, P3 9–16, P2 16–24 | waits 3, 16, 9, 0 → **7** |
| SRTF: P1 (a=0, 8), P2 (1, 4), P3 (2, 9), P4 (3, 5) | P1 0–1, P2 1–5, P4 5–10, P1 10–17, P3 17–26 | waits 9, 0, 15, 2 → **6.5** |
| RR q=4: P1=24, P2=3, P3=3 | P1 0–4, P2 4–7, P3 7–10, P1 10–30 | waits 6, 4, 7 → **5.66** |

### Practice problem (your exam format)
| Process | Arrival | Burst |
|---|---|---|
| A | 0 | 5 |
| B | 1 | 3 |
| C | 2 | 1 |
| D | 3 | 4 |

Time-by-time (one letter per time unit, t = 0 … 12):

| Time | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **FCFS** | A | A | A | A | A | B | B | B | C | D | D | D | D |
| **SJF** (nonpreemptive) | A | A | A | A | A | C | B | B | B | D | D | D | D |
| **SRTF** | A | B | C | B | B | A | A | A | A | D | D | D | D |
| **RR, q = 2** | A | A | B | B | C | A | A | D | D | B | A | D | D |

| Algorithm | Wait A | Wait B | Wait C | Wait D | **Average wait** | Avg turnaround |
|---|---|---|---|---|---|---|
| FCFS | 0 | 4 | 6 | 6 | **4.00** | 7.25 |
| SJF | 0 | 5 | 3 | 6 | **3.50** | 6.75 |
| SRTF | 4 | 1 | 0 | 6 | **2.75** | 6.00 |
| RR (q = 2) | 6 | 6 | 2 | 6 | **5.00** | 8.25 |

Observations to write if asked "which is best": SRTF gives the lowest average wait (SJF/SRTF are provably optimal for average waiting time) but needs burst-length knowledge and can starve long jobs; RR is fairest and best for response time but has higher average wait here.

---

## 2. Amdahl's Law and speedup

`speedup = 1 / (S + (1 − S)/N)`; for improving **one part** with fraction `f` of runtime sped up by factor `k`: `speedup = 1 / ((1 − f) + f/k)`.

| Problem | Work | Answer |
|---|---|---|
| Book: 75% parallel, 2 cores | 1/(0.25 + 0.75/2) | **1.6×** |
| Book: 75% parallel, 4 cores | 1/(0.25 + 0.75/4) | **2.28×** |
| Max speedup with S = 0.5, any N | 1/S | **2.0×** |
| **Spring 2026 midterm 1 Q4**: 100 s on one thread (8 cores available), a 80 s piece splits into 1000 independent chunks | serial 20 s + 80 s / 8 cores = 20 + 10 | **30 s** (speedup 3.33×); it can't beat 20 s because the serial 20% remains. |
| **Spring 2026 final Q20**: 15% page faults, 24% disk wait, 60% CPU. Option A: page-fault handling 5% faster. Option B: disk I/O 2× faster | A: time saved = 0.15 × 0.05 = 0.75% (≈ 1.008×). B: saved = 0.24 × ½ = 12% → new time 0.88 (≈ **1.136×** if the other 1% is unchanged; the three listed parts add to 99%) | **Option B** is far better. Amdahl: speed up the part that is the **largest fraction** of time. |
| **Spring 2025 midterm 1 Q8**: process A = 60% of time, B = 15%. Team 1: 1.25–1.5× on A (likely 1.25). Team 2: 5× | A at 1.25: 1/(0.4 + 0.6/1.25) = **1.136×**; A at 1.5: **1.25×**; **5× on A**: 1/(0.4 + 0.6/5) = **1.92×**; **5× on B**: 1/(0.85 + 0.15/5) = **1.136×** | If team 2's 5× is on **A**, choose team 2 (1.92× vs ≤ 1.25×). If it is on **B** (the OCR is ambiguous: check the page image), team 1 is at least as good (1.136× likely, 1.25× best case) and **more than** team 2's 1.136×. Say which assumption you used. |

Midterm 1 Fall 2026 Q7 (A = 30%, B and C unreadable): apply the same formula to each section and pick the section with the biggest gain from the planned speedup. A 2× speedup of a 30% section gives 1/(0.7 + 0.15) = 1.176×.

---

## 3. Page replacement

**Rules**
- FIFO: replace the page that has been in memory the **longest** (arrival order).
- LRU: replace the page **not used for the longest time** (look backward).
- OPT: replace the page that **will not be used for the longest time** (look forward); ties → any.
- Count a fault every time the page is not in a frame (including the first fills with empty frames).

**Spring 2025 final Q4** (reference string 7, 0, 1, 2, 0, 4, 0, 4, 8, 2, 3, 0, 3, 2; **4 frames**):

FIFO = **9 faults**
| ref | 7 | 0 | 1 | 2 | 0 | 4 | 0 | 4 | 8 | 2 | 3 | 0 | 3 | 2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| fault | F | F | F | F |  | F |  |  | F |  | F | F |  | F |
| frame 1 | 7 | 7 | 7 | 7 | 7 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 2 |
| frame 2 |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 8 | 8 | 8 | 8 | 8 |
| frame 3 |  |  | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 3 | 3 | 3 | 3 |
| frame 4 |  |  |  | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 0 | 0 | 0 |

LRU = **8 faults**
| ref | 7 | 0 | 1 | 2 | 0 | 4 | 0 | 4 | 8 | 2 | 3 | 0 | 3 | 2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| fault | F | F | F | F |  | F |  |  | F |  | F | F |  |  |
| frame 1 | 7 | 7 | 7 | 7 | 7 | 4 | 4 | 4 | 4 | 4 | 4 | 0 | 0 | 0 |
| frame 2 |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 3 | 3 | 3 |
| frame 3 |  |  | 1 | 1 | 1 | 1 | 1 | 1 | 8 | 8 | 8 | 8 | 8 | 8 |
| frame 4 |  |  |  | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |

OPT = **7 faults** (the minimum)
| ref | 7 | 0 | 1 | 2 | 0 | 4 | 0 | 4 | 8 | 2 | 3 | 0 | 3 | 2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| fault | F | F | F | F |  | F |  |  | F |  | F |  |  |  |
| frame 1 | 7 | 7 | 7 | 7 | 7 | 4 | 4 | 4 | 8 | 8 | 3 | 3 | 3 | 3 |
| frame 2 |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| frame 3 |  |  | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| frame 4 |  |  |  | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
(At the 4→8 and 8→3 steps OPT has ties among pages never used again; any choice with the same fault count is correct.)

**Book string** (7,0,1,2,0,3,0,4,2,3,0,3,2,1,2,0,1,7,0,1; 3 frames): FIFO **15**, LRU **12**, OPT **9** (matches the book).

**Quiz 10 checks**: string 1 2 3 4 2 3 4 1 2 1 1 3 1 4 with 3 frames → FIFO **8** faults (quiz answer ✓). OPT on 1 2 3 4 2 3 4 1 2 1 1 3 1 3 (3 frames) ends with frames {1, 2, 3} (quiz answer ✓).

**Belady's anomaly** (FIFO, string 1 2 3 4 1 2 5 1 2 3 4 5): **9 faults with 3 frames, 10 faults with 4 frames**.

---

## 4. Effective access time (EAT)

**With a TLB** (page table in memory, `m` = memory access time, `t` = TLB lookup time, `h` = hit ratio, `L` = number of page-table levels):
- Hit: `t + m`. Miss: `t + L × m + m`. `EAT = h(t + m) + (1 − h)(t + L·m + m)`.
- **Quiz 9 Q1**: two-level paging, h = 0.90, t = 15 ns, m = 85 ns: hit = 100 ns; miss = 15 + 2×85 + 85 = 270 ns; EAT = 0.9×100 + 0.1×270 = **117 ns** ✓.
- Book: no TLB-lookup cost, h = 0.80, m = 10 ns: 0.80×10 + 0.20×20 = **12 ns**; h = 0.99: **10.1 ns**.

**With page faults** (demand paging): `EAT = (1 − p) × ma + p × fault service time`.
- Example: ma = 200 ns, fault service = 8 ms, p = 1/1000 → 0.999×200 + 0.001×8,000,000 = 199.8 + 8000 ≈ **8,200 ns (8.2 µs)**: a 40× slowdown from just 0.1% faults.
- To keep the slowdown under 10%: p < 0.0000025 for these numbers.

**TLB reach** = entries × page size (e.g., 64 entries × 4 KB = 256 KB).

---

## 5. Address translation

### Paging
For a 2^m address space and 2^n page size: page number = high m − n bits, offset = low n bits. `physical = frame × page size + offset`.

**Example (your final's format: 16-bit virtual address, 2 KB pages)** → 11 offset bits, 5 page-number bits, **32 pages**.
This is the actual table from your Spring 2026 final, Q23 (I read it from the page image):
| Page | Frame | Valid | Dirty |
|---|---|---|---|
| 0 | 5 | 1 | 1 |
| 1 | 8 | 1 | 1 |
| 2 | 2 | 0 | 0 |
| 3 | 12 | 1 | 0 |
| 4 | 1 | 1 | 0 |
| 5 | 16 | 1 | 0 |
- VA `0x0031` = 49: page 0, offset 0x31 → frame 5 → 5×0x800 = 0x2800, plus 0x31 = **0x2831** (option c on the exam).
- VA `0x2FBC` = 12,220: page 5 (12,220 ÷ 2048 = 5 rem 1,980 = 0x7BC) → frame 16 = 0x10 → 0x8000 + 0x7BC = **0x87BC** (option b).
- VA `0x2213` = 8,723: page 4 (8,192), offset 531 = 0x213 → frame 1 → 0x0800 + 0x213 = **0x0A13**. ⚠ That value is **not among the printed options** (a page fault, 0x0213, 0x0013, 0x0113, 0x0513). Page 4 is valid, so "page fault" is not right by this method either. This looks like an error in the exam or a different intended page size. Ask your professor, or show your work and state your assumption.
- A reference to page 2 (valid = 0) is a **page fault**.

**Midterm 2, Spring 2026, Q5** (16-bit virtual address, **1 KB pages**, table 0→5, 1→8, 2→2, 3→12; read from the page image): offset = 10 bits.
- VA `0x000F`: page 0, offset 15 → 5 × 1024 + 15 = 5,135 = **0x140F** (option a). (Your handwritten circle was 0x050F; the correct choice is 0x140F, since frame 5 = 0x5 shifted left by 10 bits is 0x1400.)
- VA `0x1234` = 4,660: page = 4,660 ÷ 1,024 = **4**, but the table has only pages 0–3 → **page fault** (option b, correct).

**Final, Spring 2025, Q19** (15-bit physical addresses, **512-byte pages**; logical address `101010101001001`; TLB: page 21 → frame 0, page 42 → frame 1, empty → frame 2):
- Offset = 9 bits = `101001001` (329); page number = remaining bits `101010` = **42** → TLB hit, frame **1**.
- Physical address = frame 1 (6 bits: `000001`) followed by the offset: `000001 101001001` = 512 + 329 = **841 = 0x349**.
- If the page had not been in the TLB or page table, the first empty frame (2) would be used.
- Hex shortcut: with 2 KB pages, page number = VA ÷ 0x800 and offset = VA mod 0x800. With 1 KB pages use 0x400. Convert the frame number to hex and multiply by the page size: frame 16 = 0x10 → 0x10 × 0x800 = 0x8000.

### Segmentation
`<s, d>` → if `d < limit[s]` then `base[s] + d`, else **trap (addressing error)**.
| Segment | Base | Limit |
|---|---|---|
| 0 | 2000 | 256 |
| 1 | 5000 | 512 |
| 2 | 9000 | 1024 |
| 3 | 32000 | 128 |
- `<0, 25>` → 2000 + 25 = **2025**. `<1, 512>` → offset 512 is not < 512 → **trap**. `<2, 1023>` → **10,023**. `<3, 100>` → **32,100**. `<3, 128>` → trap.
- Offsets are compared with the **limit**, never with the base.

### Hierarchical paging (Midterm 2, Spring 2026: "fill in the blanks")
Example: 12-bit virtual address, 2 bits for the level-1 index, 4 bits for the level-2 index, so the offset is 12 − 2 − 4 = **6 bits**; TLB has 8 entries.
- Page size = 2^6 = **64 bytes**. Virtual address space = 2^12 = **4,096 bytes**. Number of pages = 2^6 = 64.
- Level-1 table: 2^2 = **4 entries**. Each level-2 table: 2^4 = **16 entries**; at most 4 level-2 tables.
- Total entries in page tables (all levels, if every level-2 table exists) = 4 + 4×16 = **68** entries.
- TLB reach = 8 × 64 = **512 bytes**.
- Bytes in a page table depends on the entry size you are given; if one entry is 4 bytes, one level-2 table = 16 × 4 = 64 bytes = exactly one page (the usual design goal).
- **Number of page-table entries needed (single level)** = 2^(address bits − offset bits), never the number of frames.

### Internal fragmentation (book)
Process of 72,766 bytes, page size 2,048: 35 full pages (71,680) + 1,086 bytes → needs 36 frames; internal fragmentation = 2,048 − 1,086 = **962 bytes**. Worst case = page size − 1, average = half a page.

### Base/limit check (quiz 9 Q8)
Base 12345, limit 1000 → legal addresses 12,345 … 13,344. Legal: 12500. Trap: 12200 (< base), 12344 (< base), 13346 (> base + limit − 1).

---

## 6. Deadlock: Banker's algorithm

Book example (5 threads, A = 10, B = 5, C = 7 instances). Available = (3,3,2).

| | Allocation (A B C) | Max | Need = Max − Allocation |
|---|---|---|---|
| T0 | 0 1 0 | 7 5 3 | **7 4 3** |
| T1 | 2 0 0 | 3 2 2 | **1 2 2** |
| T2 | 3 0 2 | 9 0 2 | **6 0 0** |
| T3 | 2 1 1 | 2 2 2 | **0 1 1** |
| T4 | 0 0 2 | 4 3 3 | **4 3 1** |

**Safety algorithm, step by step** (Work starts at Available = (3,3,2)):
1. T1: Need (1,2,2) ≤ Work (3,3,2) ✓ → Work = (3,3,2) + (2,0,0) = **(5,3,2)**.
2. T3: Need (0,1,1) ≤ (5,3,2) ✓ → Work = (5,3,2) + (2,1,1) = **(7,4,3)**.
3. T4: Need (4,3,1) ≤ (7,4,3) ✓ → Work = (7,4,3) + (0,0,2) = **(7,4,5)**.
4. T0: Need (7,4,3) ≤ (7,4,5) ✓ → Work = (7,4,5) + (0,1,0) = **(7,5,5)**.
5. T2: Need (6,0,0) ≤ (7,5,5) ✓ → Work = (7,5,5) + (3,0,2) = **(10,5,7)** = all resources.
**Safe, safe sequence ⟨T1, T3, T4, T0, T2⟩** (the book lists ⟨T1, T3, T4, T2, T0⟩; any valid order is correct).

**Request check**: T1 requests (1,0,2). (1) (1,0,2) ≤ Need[T1] (1,2,2) ✓. (2) ≤ Available (3,3,2) ✓. (3) Pretend: Available = (2,3,0), Allocation[T1] = (3,0,2), Need[T1] = (0,2,0). Run the safety algorithm → safe (sequence ⟨T1, T3, T4, T0, T2⟩) → **grant**.
In that new state: T4 requests (3,3,0) → exceeds Available (2,3,0) → **must wait**. T0 requests (0,2,0) → available, but the resulting state is **unsafe** → **denied**.

**Practice 8.3 from the book** (A B C D): Available (1,5,2,0).
| | Allocation | Max | **Need** |
|---|---|---|---|
| T0 | 0 0 1 2 | 0 0 1 2 | **0 0 0 0** |
| T1 | 1 0 0 0 | 1 7 5 0 | **0 7 5 0** |
| T2 | 1 3 5 4 | 2 3 5 6 | **1 0 0 2** |
| T3 | 0 6 3 2 | 0 6 5 2 | **0 0 2 0** |
| T4 | 0 0 1 4 | 0 6 5 6 | **0 6 4 2** |
Safe? Yes, e.g., ⟨T0, T2, T3, T4, T1⟩. T1 request (0,4,2,0): ≤ Need, ≤ Available; after granting the state is still safe (same sequence works) → **can be granted**.

**Deadlock detection** (several instances): same as the safety algorithm but use **Request** instead of Need and start with `Finish[i] = true` for any process whose Allocation is 0. Any process left with `Finish = false` at the end is **deadlocked**. For a single-instance system, draw the **wait-for graph** and look for a cycle.

---

## 7. Storage and file system calculations

**Disk capacity and rate** (8 surfaces = 4 double-sided platters, 1024 cylinders, 256 sectors/track, 4096 B/sector, 6000 RPM):
- Capacity = 8 × 1024 × 256 × 4096 = 8,589,934,592 B = **8 GiB**.
- 6000 RPM = 100 rev/s. Track = 256 × 4096 = 1 MiB. Transfer rate = 1 MiB × 100 = **100 MiB/s**.
- At 12,000 RPM: capacity unchanged; transfer rate **200 MiB/s**; average rotational latency drops from 5 ms to **2.5 ms**.

**Disk scheduling** (queue 98, 183, 37, 122, 14, 124, 65, 67; head at 53; cylinders 0–199):
| Algorithm | Service order | Total movement |
|---|---|---|
| FCFS | 98, 183, 37, 122, 14, 124, 65, 67 | **640** |
| SCAN (moving toward 0 first) | 37, 14, (0), 65, 67, 98, 122, 124, 183 | **236** (53 → 0 = 53, then 0 → 183 = 183) |
| C-SCAN (moving up) | 65, 67, 98, 122, 124, 183, (199), (0), 14, 37 | **382** including the 199 → 0 return; some courses count only serviced moves |
| LOOK (toward 0 first) | 37, 14, 65, 67, 98, 122, 124, 183 | **208** |

**Bit vector size**: `disk size / block size` bits. 1 TB, 4 KB blocks = 2^28 bits = **32 MB**. 1 TB, 512 B blocks = 2^31 bits = **256 MB** (quiz 14 Q6: see `10_Quiz_Answer_Fixes.md`; the marked "2 MB" is wrong by this method).

**RAID capacity** with N identical drives: RAID 0: N; RAID 1: N/2; RAID 4/5: N − 1; RAID 6: N − 2; RAID 0+1/1+0: N/2. Small write on RAID 4/5 = 4 I/Os (read data, read parity, write data, write parity).

**Pointer size and file size**: a 32-bit block pointer addresses 2^32 blocks. With the quiz's wording "limits the size of a file to 4 GB" the answer is **32** bits (2^32 bytes = 4 GB).

**Segmentation fault vs page fault** and other short answers are in `09_Past_Exam_Question_Bank.md`.
