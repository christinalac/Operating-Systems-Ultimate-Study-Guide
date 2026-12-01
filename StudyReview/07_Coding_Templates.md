# Coding Templates and Code-Tracing Practice

Your professor stresses coding. His exams say "you do not need to include headers". These are written to match the textbook's patterns (Ch 3, 4, 6, 7). ⚠ I could not compile them here (no C compiler on this machine), so type them into a Linux shell once to confirm. `stat()`, `strrchr()` and `dirname()` are standard POSIX but not covered in the textbook.

Headers if you ever need them: `<stdio.h> <stdlib.h> <string.h> <unistd.h> <sys/types.h> <sys/wait.h> <sys/stat.h> <fcntl.h> <pthread.h> <semaphore.h> <libgen.h>`

---

## 1. `fork()`, `wait()`, `exec()` essentials

```c
pid_t pid = fork();
if (pid < 0)        { /* error: no child created */ }
else if (pid == 0)  { /* CHILD: pid is 0 here */      execlp("/bin/ls", "ls", NULL); }
else                { /* PARENT: pid = child's PID */ wait(NULL); }
```
- `fork()` returns **0 in the child**, the **child's PID in the parent**, −1 on failure. Child gets a **copy** of the parent's memory (separate variables after the fork).
- `exec*()` replaces the process image and does **not** return on success; it does **not** create a new process.
- `getpid()` = my PID, `getppid()` = my parent's PID. `wait(&status)` blocks until a child terminates and reaps it.
- After `fork()`, parent and child run **concurrently**; the output order is **not defined** unless the parent calls `wait()`.

### Counting processes
- `n` consecutive `fork()` calls (not in an if/else): **2^n** processes in total including the original.
- `fork()` inside a loop `for (i = 0; i < n; i++) fork();` = 2^n processes.
- `if (fork() == 0) { fork(); }` creates 3 processes in total (parent, child, grandchild).

### Trace practice (Midterm 1, Spring 2025, Q1)
```c
int global = 10;
int main(void) { func1(); func2(); }
void func1(void) {
    int i_local = 20, s_local = 30;
    if (fork() != 0) {                       /* parent */
        wait(NULL);
        printf("i_local = %d and process id = %d.\n", i_local, getpid());
        printf("s_local = %d and process id = %d.\n", s_local, getpid());
    } else {                                 /* child */
        global++; i_local++; s_local++;
    }
}
void func2(void) { printf("global = %d and process id = %d.\n", global, getpid()); }
```
Parent PID 345, child PID 346. The child skips the parent's block, increments **its own copy** (global = 11), returns from `func1`, and runs `func2` (prints first). The parent waits, then prints its values, then runs `func2`.
```
global = 11 and process id = 346.
i_local = 20 and process id = 345.
s_local = 30 and process id = 345.
global = 10 and process id = 345.
```
Why: fork duplicates the address space, so the child's changes do not affect the parent. `wait()` forces the child's `func2` line first.

### Trace practice: Midterm 1, Spring 2026, Q1–Q2 (read from the page image)
```c
int main(void) {
    int n = 3;
    pid_t pid;
    fork();
    if (!(pid = fork()))  n = n + 1;      /* pid == 0: this is the child of the 2nd fork */
    else                  n = n + 2;      /* pid != 0: this is a parent of the 2nd fork */
    printf("(%d) :%d\n", getpid(), n);
    return (0);
}
```
First PID is 3; each new process gets the next number.
- The first `fork()` creates PID 4 (child of 3). Now two processes (3 and 4) each run the second `fork()`.
- Second `fork()`: PID 3 creates a child, PID 4 creates a child. The two new PIDs are 5 and 6 (which parent gets 5 vs 6 depends on scheduling).
- The two **parents** of the second fork (3 and 4) get a nonzero `pid` → `n = 3 + 2 = 5`. The two **children** (5 and 6) get `pid == 0` → `n = 3 + 1 = 4`.
- Four processes, each prints once:
```
(3) :5
(4) :5
(5) :4
(6) :4
```
**Q2 answer**: the **set of lines is fixed** (each process always prints its own PID and n; the two children both print n = 4, so it does not matter which child got 5 or 6), but the **order of the four lines is not defined** because there is no `wait()` and the OS schedules the processes freely. Any of the 4! = **24 orderings** can occur. (Your handwritten answer said 4 possibilities; the number of orderings of four distinct lines is 24. It depends on the number of forks: n forks in a row make 2^n processes, hence up to (2^n)! orderings.)

---

## 2. Zombie process for 2 minutes (Midterm 1, Fall 2026, Q1)

```c
pid_t pid = fork();
if (pid == 0) {
    exit(0);              /* child terminates immediately */
} else {
    sleep(120);           /* parent does not call wait() for 2 minutes: child is a zombie */
    wait(NULL);           /* now reap it */
}
```
Explain: the child has terminated but its entry (PCB/exit status) remains in the process table until the parent calls `wait()`, so it shows as `Z` (defunct) in `ps`. A parent that ends without waiting leaves an **orphan** that `init`/`systemd` adopts and reaps.

---

## 3. The `Foo(char *filepath)` function (Final, Spring 2026, Q14)

Spec: (1) print own PID and the parent's PID; (2) create a process that prints the file name (without path), the file type, and one other attribute from a system call; (3) create a process that prints its PID and its parent's PID. Bonus: a process that does the same as (2) for the parent directory. File types only: regular, directory, other.

```c
void Foo(char *filepath) {
    /* 1 */
    printf("PID = %d, parent PID = %d\n", getpid(), getppid());

    /* 2 */
    pid_t c1 = fork();
    if (c1 == 0) {
        struct stat sb;
        stat(filepath, &sb);                           /* system call that gathers the attributes */
        char *name = strrchr(filepath, '/');           /* last slash */
        name = (name != NULL) ? name + 1 : filepath;   /* name without path */
        const char *type = S_ISREG(sb.st_mode) ? "regular"
                         : S_ISDIR(sb.st_mode) ? "directory" : "other";
        printf("name = %s, type = %s, size = %lld bytes\n", name, type, (long long) sb.st_size);
        exit(0);
    }

    /* 3 */
    pid_t c2 = fork();
    if (c2 == 0) {
        printf("child PID = %d, parent PID = %d\n", getpid(), getppid());
        exit(0);
    }

    /* Bonus: same as 2 for the parent directory */
    pid_t c3 = fork();
    if (c3 == 0) {
        char *copy = strdup(filepath);
        char *dir  = dirname(copy);                    /* parent directory path */
        struct stat sb;
        stat(dir, &sb);
        char *name = strrchr(dir, '/');
        name = (name != NULL && name[1] != '\0') ? name + 1 : dir;
        const char *type = S_ISREG(sb.st_mode) ? "regular"
                         : S_ISDIR(sb.st_mode) ? "directory" : "other";
        printf("name = %s, type = %s, size = %lld bytes\n", name, type, (long long) sb.st_size);
        exit(0);
    }

    for (int i = 0; i < 3; i++) wait(NULL);            /* reap the children */
}
```
- Common mistakes: forgetting `exit(0)` in a child (the child then continues and forks more), not checking `fork()` returned 0, printing the full path instead of the name, using `wait()` before all forks are done (serializes the children).

---

## 4. Pipes (ordinary pipe, parent writes, child reads)

```c
int fd[2];                    /* fd[0] = read end, fd[1] = write end */
pipe(fd);
pid_t pid = fork();
if (pid > 0) {                /* parent: writer */
    close(fd[0]);                                   /* close unused read end */
    write(fd[1], "Greetings", 10);
    close(fd[1]);
    wait(NULL);
} else {                      /* child: reader */
    char buf[25];
    close(fd[1]);                                   /* close unused write end */
    read(fd[0], buf, 25);
    close(fd[0]);
}
```
- Call `pipe()` **before** `fork()` so both processes inherit the descriptors. Unidirectional; for two-way use two pipes. Needs a parent–child (or otherwise related) pair. A **named pipe**: `mkfifo("/tmp/f", 0666);` then `open()`, `read()`, `write()` from unrelated processes.

---

## 5. POSIX shared memory (producer writes, consumer reads)

```c
/* producer */
int fd = shm_open("/OS", O_CREAT | O_RDWR, 0666);
ftruncate(fd, 4096);
char *ptr = mmap(0, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
sprintf(ptr, "Hello"); 
/* consumer */
int fd = shm_open("/OS", O_RDONLY, 0666);
char *ptr = mmap(0, 4096, PROT_READ, MAP_SHARED, fd, 0);
printf("%s", ptr);
shm_unlink("/OS");
```
System calls are needed only for setup; later reads and writes are normal memory accesses (so "all access to POSIX shared memory requires a system call" is **False**).

---

## 6. Pthreads

```c
int sum;                                  /* shared by threads */
void *runner(void *param) {
    int upper = atoi(param);
    sum = 0;
    for (int i = 1; i <= upper; i++) sum += i;
    pthread_exit(0);
}
int main(int argc, char *argv[]) {
    pthread_t tid;
    pthread_attr_t attr;
    pthread_attr_init(&attr);
    pthread_create(&tid, &attr, runner, argv[1]);
    pthread_join(tid, NULL);              /* wait for the thread */
    printf("sum = %d\n", sum);
}
```
Compile with `-lpthread`. Threads share globals and the heap; each has its own stack.

### Race-condition question (Midterm 2, Spring 2025, Q1–Q2)
Program: global `int a = 0`; N threads each run
```c
void *increment(void *arg) { int b; usleep(t); b = a; usleep(t); a = b + 1; }
```
- Each thread **reads** `a`, sleeps, then **writes** `b + 1`. If all threads read before any writes, they all write 1. If they run strictly one after another, `a` ends at N.
- **Possible final values: every integer from 1 to N** (circle all of them: 1, 2, ..., N). It can never be 0 or more than N. (OCR could not read N; use the N printed on your exam.)
- If `increment` is changed to just `a = a + 1;`: the read and the write are now one statement, so the window between them is tiny, and the result will **almost always** be N. It is **still not atomic** (load, add, store), so strictly speaking a lost update (value < N) is still possible. The sleeps in the first version make the race very likely.
- Fix: `pthread_mutex_lock(&m); a = a + 1; pthread_mutex_unlock(&m);` or an atomic increment.

### Thread-safe counter with a mutex
```c
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
void *inc(void *arg) {
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&m);
        counter++;
        pthread_mutex_unlock(&m);
    }
    return NULL;
}
```

---

## 7. Semaphores

POSIX:
```c
#include <semaphore.h>
sem_t s;
sem_init(&s, 0, 1);       /* 0 = shared between threads of one process; initial value 1 */
sem_wait(&s);             /* P / wait: decrement, block if it would go below 0 */
/* critical section */
sem_post(&s);             /* V / signal: increment, wake a waiter */
```
Textbook definitions (no busy waiting):
```c
wait(S):   S->value--;  if (S->value < 0) { add this process to S->list; block(); }
signal(S): S->value++;  if (S->value <= 0) { remove a process P from S->list; wakeup(P); }
```
- Mutual exclusion: `wait(mutex); critical section; signal(mutex);` with `mutex = 1`.
- Order two actions (S1 before S2) using `synch = 0`: P1: `S1; signal(synch);` P2: `wait(synch); S2;`.

---

## 8. Bounded buffer (producer–consumer), partial solution format used on your exams

```c
// initialization: declare and init synchronization
semaphore mutex = 1;      // mutual exclusion on the buffer
semaphore empty = n;      // number of empty slots (starts with n)
semaphore full  = 0;      // number of full slots (starts with 0)

// producer
while (true) {
    /* produce an item in next_produced */
    wait(empty);          // wait for a free slot
    wait(mutex);          // enter critical section
    /* add next_produced to the buffer */
    signal(mutex);
    signal(full);         // one more full slot
}

// consumer
while (true) {
    wait(full);           // wait for a full slot
    wait(mutex);
    /* remove an item from buffer to next_consumed */
    signal(mutex);
    signal(empty);        // one more empty slot
    /* consume the item */
}
```
Order matters: **wait on `empty`/`full` BEFORE `mutex`**. If the producer takes `mutex` first and then blocks on `empty` (buffer full), no consumer can get `mutex` to remove an item → **deadlock** (your Spring 2026 Midterm 2 Q3 asks exactly this).
Signals can be in either order. Several producers and consumers are fine because `mutex` protects the buffer.

---

## 9. Readers–writers (first problem: readers have priority, writers can starve)

```c
// initialization: declare and init synchronization
semaphore rw_mutex = 1;   // writers (and the first/last reader) use this for exclusive access
semaphore mutex = 1;      // protects read_count
int read_count = 0;       // number of readers currently reading

// writer
while (true) {
    wait(rw_mutex);
    /* writing is performed */
    signal(rw_mutex);
}

// reader
while (true) {
    wait(mutex);
    read_count++;
    if (read_count == 1)  wait(rw_mutex);     // first reader locks out writers
    signal(mutex);

    /* reading is performed */

    wait(mutex);
    read_count--;
    if (read_count == 0)  signal(rw_mutex);   // last reader lets writers in
    signal(mutex);
}
```
- Writers may starve if readers keep arriving. For the **second** problem (writers have priority) add a "writer waiting" counter/semaphore that blocks new readers once a writer is waiting; then readers can starve.
- A `pthread_rwlock_t` provides this directly (`pthread_rwlock_rdlock`, `wrlock`, `unlock`).
- With `pthread_mutex_t`: use `pthread_mutex_lock/unlock` in place of `wait/signal` for both `mutex` and `rw_mutex`. Note: a pthread mutex must be unlocked by the same thread that locked it, so `rw_mutex` held by the first reader and released by the last reader can be a different thread, so use a **semaphore** (`sem_t`) for `rw_mutex`.

---

## 10. Dining philosophers (semaphore version and a deadlock-free fix)

```c
semaphore chopstick[5];            // each initialized to 1
// philosopher i
while (true) {
    wait(chopstick[i]);
    wait(chopstick[(i + 1) % 5]);
    /* eat */
    signal(chopstick[i]);
    signal(chopstick[(i + 1) % 5]);
    /* think */
}
```
Deadlock if all five take their left chopstick. Deadlock-free fix: **break the circular wait by asymmetry or ordering**:
```c
// philosopher i: always lock the lower-numbered chopstick first
int first  = (i < (i + 1) % 5) ? i : (i + 1) % 5;
int second = (i < (i + 1) % 5) ? (i + 1) % 5 : i;
wait(chopstick[first]); wait(chopstick[second]);  /* eat */  signal(chopstick[second]); signal(chopstick[first]);
```
Other fixes: allow at most 4 philosophers at the table (an extra semaphore initialized to 4); pick up both chopsticks only if both are available (inside a critical section); odd philosophers pick left first, even pick right first.

Your Midterm 2 (Fall 2026) "controllers" question uses the same pattern: number the resources and always request the lower number first, or limit concurrent contenders, so a circular wait cannot form.

---

## 11. Condition variables with a mutex (monitor style, POSIX)

```c
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t  c = PTHREAD_COND_INITIALIZER;
int ready = 0;

/* waiting thread */
pthread_mutex_lock(&m);
while (!ready)                    /* always recheck the condition in a loop */
    pthread_cond_wait(&c, &m);    /* atomically releases m and blocks; reacquires m on wakeup */
/* use the shared data */
pthread_mutex_unlock(&m);

/* signaling thread */
pthread_mutex_lock(&m);
ready = 1;
pthread_cond_signal(&c);          /* does NOT release the mutex */
pthread_mutex_unlock(&m);         /* the signaler must unlock */
```

---

## 12. Sockets (the book uses Java; Section 3.8.1)

Server (date server on port 6013):
```java
ServerSocket sock = new ServerSocket(6013);
while (true) {
    Socket client = sock.accept();                          // blocks until a client connects
    PrintWriter pout = new PrintWriter(client.getOutputStream(), true);
    pout.println(new java.util.Date().toString());          // write to the socket
    client.close();
}
```
Client:
```java
Socket sock = new Socket("127.0.0.1", 6013);                // IP address + port
InputStream in = sock.getInputStream();
BufferedReader bin = new BufferedReader(new InputStreamReader(in));
String line;
while ((line = bin.readLine()) != null) System.out.println(line);
sock.close();
```
- A socket = IP address + port number. Ports below 1024 are well known (HTTP 80, SSH 22, FTP 21). **TCP** sockets are connection-oriented and reliable; **UDP** is connectionless. Sockets allow communication between processes on different machines; they are considered a **low-level** form of communication (unstructured byte streams).

---

## 13. Quick "write code" checklist for exam answers
1. Write the `fork()` three-way test (`<0`, `==0`, `>0`).
2. Every child that must stop ends with `exit()`.
3. Parent calls `wait()` for every child it wants to reap.
4. Shared data accessed by more than one thread: protect with a mutex or semaphore.
5. Semaphore order: **resource-count semaphore first, mutex second**; release in the reverse order.
6. Always state initial values (mutex = 1, empty = n, full = 0, read_count = 0).
