# OS Final Study Review: Start Here

Source: *Operating System Concepts*, 10th ed. (Silberschatz, Galvin, Gagne), the text file in this folder.
Exam style source: your past finals and midterms (`Operating_Systems_Study_Materials.md`) and quizzes (`AllQuizzes`).
Anything that is **not** in the textbook is marked with ⚠.

## Files

| File | Covers | Final weight |
|---|---|---|
| `01_Overview_and_Processes_Ch1-5.md` | Ch 1–5: OS basics, structure, processes, threads, CPU scheduling | Test 1 (15%) + Overall (15%) |
| `02_Sync_Deadlock_Memory_Ch6-10.md` | Ch 6–10: synchronization, deadlock, main memory, virtual memory | Test 2 (15%) + Overall |
| `03_Storage_and_IO_Ch11-12.md` | Ch 11–12: disks, scheduling, RAID, I/O | Part 5 (15%) |
| `04_File_Systems_Ch13-15.md` | Ch 13–15: file interface, implementation, mounting, NFS | Part 6 (15%) |
| `05_VMs_and_Distributed_Ch18-19.md` | Ch 18–19: virtual machines, networks, distributed systems | Part 8 (15%) |
| `06_Security_Protection_Bonus_Ch16-17.md` | Ch 16–17 | Part 7 (bonus) |
| `07_Coding_Templates.md` | fork/exec/wait, pipes, pthreads, semaphores, readers-writers, bounded buffer | all parts |
| `08_Worked_Calculations.md` | Gantt charts, page replacement, EAT, disk, Banker's, Amdahl, address translation | all parts |
| `09_Past_Exam_Question_Bank.md` | Every question type from your past exams with a model answer | all parts |
| `10_Quiz_Answer_Fixes.md` | Quiz questions you missed or that had no key, answered from the book | all parts |
| `11_Cheat_Sheet.md` | One-page formulas and lists | all parts |

## What the exams actually ask

- All short answer, 22–24 questions, a few calculations, a few code questions. A few multiple choice may appear.
- The professor repeats questions across years. These appeared in two or more exams:
  1. Process-tree graph from a PID/PPID table and the `ls` command graph (`07`, `09`)
  2. Which processes are cooperating (`09`)
  3. List and describe Linux/UNIX file types (`04`)
  4. Five metrics for CPU schedulers (`01`)
  5. Gantt charts for SRTF, SJF, RR and average wait time (`08`)
  6. Page fault vs. segmentation fault (`02`)
  7. What happens to the TLB on a context switch (`02`)
  8. Readers-writers and bounded-buffer partial solutions (`07`)
  9. Banker's algorithm: data structures and algorithms (`02`, `08`)
  10. Segment table values and translation (`02`, `08`)
  11. Amdahl's Law / speedup (`08`)
  12. List 6+ OS mappings and 10 caches (`09`)
- Coding focus: `fork()`/`wait()` output tracing, zombies, a function that forks children, pthread race conditions, semaphore pseudo-code.

## Study order (highest payoff first)

1. `09_Past_Exam_Question_Bank.md` (read each question, cover the answer, try it)
2. `08_Worked_Calculations.md` (redo each calculation by hand)
3. `07_Coding_Templates.md`
4. Parts 5, 6, 8 files (each is 15% and most students skip them)
5. `01` and `02` for Test 1/Test 2 material and the "overall" 15%
6. `06` last (bonus)

## Conventions used

- "Book" = the textbook text file. Section numbers are given so you can look things up.
- Page-fault, scheduling and disk numbers in `08` were computed with a script and checked against the book's own examples where one exists.
- OCR on your scanned exams was damaged in places (handwriting, tables). Where I could not read a number, I say so and give the method plus my own example.
