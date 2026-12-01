# Chapters 16–17: Security and Protection (Part 7, bonus)

Time permitting on the syllabus, and a bonus on the final. Learn the vocabulary and the main lists. Keep answers short.

---

## Chapter 16: Security

### Protection vs. security
- **Protection** is an internal problem (controlling access to resources by programs, processes, users). **Security** also considers the environment (people, buildings, businesses, threats) in which the system is used.
- It is easier to protect against **accidental** loss of data consistency than **malicious** access. Absolute protection is impossible; make the **cost to the attacker high enough** to deter attempts.

### Security violations and attack types
- **Breach of confidentiality** (reading data), **breach of integrity** (modifying data), **breach of availability** (destroying data), **theft of service**, **denial of service (DoS)**.
- Methods: **masquerading** (pretending to be another user), **replay attack** (resend a captured valid transmission), **man-in-the-middle**, **session hijacking**, **privilege escalation**.
- **Four levels** of security measures: **physical**, **network**, **operating system**, **application** (and the human element: social engineering, phishing, dumpster diving).

### Program threats
- **Malware** = software designed to exploit or disable a system.
- **Trojan horse**: a program that misuses its environment (e.g., a login emulator that steals passwords; a spyware download). **Trap door (back door)**: a hole left by a programmer to bypass security. **Logic bomb**: code that triggers on a particular condition.
- **Stack and buffer overflow**: writing past the end of a buffer overwrites the **return address** on the stack with the address of attacker code; prevented by checking bounds, **non-executable stack** (NX bit), **stack canaries**, and **ASLR** (address-space layout randomization).
- **Viruses**: code fragment embedded in a legitimate program that **replicates itself** and needs **human action** to spread (macro, boot-sector, polymorphic...). **Worms**: self-propagating over a network **without human help**. **Ransomware**: encrypts files and demands payment.

### System and network threats
- **Port scanning** (find what services are listening), **denial of service** (flood the target; **distributed DoS** uses many compromised hosts). Zombie systems, botnets.

### Cryptography as a security tool
- **Encryption** limits the domain of *receivers*; **authentication** limits the domain of *senders*.
- **Symmetric encryption**: the same key encrypts and decrypts (AES, DES); fast, but key distribution is the problem.
- **Asymmetric encryption** (public/private key pair; RSA): anyone can encrypt with the public key, only the private key decrypts; or sign with the private key and verify with the public key. Slower. 
- **Hash functions** and **message-authentication codes** prove data has not been changed; **digital signatures** provide authentication, integrity and nonrepudiation. **Certificates** (signed by a certificate authority) bind public keys to identities and defeat man-in-the-middle attacks. **TLS** (transport layer security) combines these for the Web.

### User authentication
- Passwords (store only **salted hashes**), **one-time passwords** (change per session, defeat replay), **biometrics**, **two-factor** (two forms, e.g., password + code from a device) and **multifactor** authentication (three or more). These greatly reduce the chance of authentication forgery.

### Implementing defenses
- **Security policy** (kept up to date), **vulnerability assessment** (scan, penetration tests), **intrusion detection** (signature-based vs **anomaly detection**; **IDS** detects, **IPS** prevents), **antivirus**, **auditing and logging**, **system-call monitoring**, **code signing**, **sandboxing**, **firewalls** (separate trusted from untrusted networks; filter by address/port; DMZ), **tripwire**, defense in depth, principle of **least privilege**.
- Windows 10 example: integrity levels, security descriptors (SIDs, ACLs).

---

## Chapter 17: Protection

### Goals and principles
- Protection ensures that **resources are used only as authorized**. 
- **Principle of least privilege**: programs, users and systems get only the privileges needed for their tasks. **Need-to-know**: a process may access only the objects it currently requires.
- **Mechanism vs policy**: the mechanism (how to enforce) is separate from the policy (what is allowed), so policy can change.
- **Objects**: hardware (CPU, memory, I/O devices) and software (files, programs, semaphores). **Access right** = permission to perform an operation on an object. **Domain** = a set of access rights (pairs `<object, rights-set>`); a process executes in a domain.

### Protection rings
- Rings of increasing privilege; **ring 0 = most privileged** (kernel). Each inner ring has more privilege. Intel supports rings; ARM has four levels (**TrustZone** is the most privileged, callable only from kernel mode). A system call (gate) crosses rings.

### Domain of protection
- A domain can be a **user**, a **process**, or a **procedure**. **Static** (set for the life of a process) or **dynamic** (can switch domains).
- In UNIX, a domain is a user ID; switching uses the **setuid bit** on an executable (runs with its owner's ID). Android uses an app's own UID.

### Access matrix
- Rows = **domains**, columns = **objects**, entry `access(i, j)` = set of operations that a process in domain i may invoke on object j. 
- Special rights: **copy** (denoted *), **owner**, **control**; domains and the matrix itself can be treated as objects (dynamic protection).
- **Implementation** (the matrix is sparse):
  1. **Global table** of `<domain, object, rights>` triples (large).
  2. **Access lists for objects**: each object has a list of `<domain, rights>`. Matches the file-system ACLs; **revocation is easy**.
  3. **Capability lists for domains**: each domain holds capabilities (an object name + rights); a capability is a **protected object** the process can't forge; **easy to pass**, **revocation harder**.
  4. **Lock-key** scheme (locks on objects, keys held by domains).
- **Revocation of access rights**: immediate vs delayed, selective vs general, partial vs total, temporary vs permanent. Easier with access lists; with capabilities use reacquisition, back-pointers, indirection, or keys.
- **Role-based access control (RBAC)**: privileges assigned to **roles**; users are assigned roles (Solaris 10 and later, implementing least privilege).
- **Mandatory access control (MAC)**: the system, not the owner, enforces access (labels); SELinux, Windows integrity levels. Contrasts with **discretionary access control (DAC)**: owner decides (UNIX rwx for owner/group/world).
- **Capability-based systems**: Linux capabilities, Hydra, Cambridge CAP.
- **Other improvements**: system-call filtering (seccomp), sandboxing, **code signing**, **System Integrity Protection (SIP)** on macOS.
- **Language-based protection**: compilers/runtimes enforce access (type safety); **Java**: JVM **stack inspection** checks that every caller has permission; the JVM class loader and verifier.
