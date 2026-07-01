# Operating Systems — Revision Notes

---

## 1. What Happens When You Compile a Program?

### Say this in interview
> "Compilation translates your source code into a binary executable — a file containing CPU instructions and static data. The CPU doesn't understand C or C++; it only understands machine instructions. The compiler bridges that gap."

### Details
- The **compiler** translates the program into an **executable**
- The executable contains:
  - **Instructions** that the CPU can understand
  - **Data** of the program (e.g., global variables, string literals)
- These instructions are loaded into memory and run on the CPU
- The CPU has a special register called the **Program Counter (PC)** — a pointer to the current instruction being executed

---

## 2. What Happens When You Run a Program?

### Say this in interview
> "At runtime, the CPU repeatedly fetches the instruction pointed to by the Program Counter, executes it, stores the result, and moves to the next instruction. This is the classic fetch-decode-execute cycle."

### Details
- CPU **fetches** instructions pointed to by the PC from memory
- CPU **performs computations and operations** and executes those instructions
- CPU **stores the result** back into memory
- PC is updated to point to the next instruction

---

## 3. What Does the OS Do?

### Say this in interview
> "The OS is a resource manager. It manages the CPU, memory, and external devices on behalf of all running programs — providing each process the illusion that it has exclusive access to these resources."

### Three Core Responsibilities
1. **Manages program memory** — loads the program executable from disk into memory
2. **Manages the CPU** — initializes the Program Counter to begin execution; schedules processes
3. **Manages external devices** — handles I/O, file systems, network, etc.

---

## 4. How OS Manages the CPU

### Say this in interview
> "The OS virtualizes the CPU by creating a process abstraction. Each process gets the illusion that it has the entire CPU to itself, while the OS time-shares the real CPU among all processes using scheduling."

### Details
- OS provides the **process abstraction**
- OS **creates and manages processes**
- OS **time-shares the CPU** between processes (virtualizes the CPU)
- Each process has the **illusion of having the complete CPU** to itself

---

## 5. How OS Manages Memory

### Say this in interview
> "The OS virtualizes memory. Each process thinks it owns the entire address space (e.g., 0 to 4GB), but the OS maps that virtual address space to physical RAM — and the physical pages don't even need to be contiguous."

### Details
- Each process has: **code, data, stack, and heap**
- Each process thinks it has the **entire memory space for itself**, starting from address 0
- For example, a process needs memory from 0 to 4GB — OS abstracts out the details
- This 4GB **doesn't have to be allocated contiguously in RAM** — OS manages this mapping
- Some parts of the virtual address space may be physically located in different parts of RAM

---

## 6. Process Abstraction

### Say this in interview
> "A process is an OS abstraction for a running program. It bundles together the program's memory image, CPU state (registers), and metadata like the PID and open file descriptors. The OS time-shares the CPU across processes — virtualizing the CPU."

### What Does a Process Contain?
| Component | Description |
|---|---|
| **PID** | Process ID — unique identifier for the process |
| **Memory image** | Code, static data, stack (dynamic), heap (dynamic) |
| **CPU context** | Registers including Program Counter (PC) and Stack Pointer — stores the current execution state |
| **File descriptors** | Pointers to open files |

### How Does the OS Create a Process?
When you run `./exe`:
1. **Allocates memory in RAM** and creates (copies) the memory image
2. **Loads code and data** from disk into memory
3. **Creates the runtime stack and heap**
4. **Initializes CPU registers** (sets PC to the entry point of the program)

---

## 7. States of a Process

### Say this in interview
> "A process moves through states during its lifetime. It's Running when it's on the CPU, Ready when it's waiting for its turn, and Blocked when it's waiting for an external event like disk I/O. The OS scheduler moves processes between these states."

### Process State Diagram

```
New → Ready → Running → Dead
               ↑   ↓
             Blocked
```

### State Descriptions

| State | Description |
|---|---|
| **Running** | Currently executing on the CPU |
| **Ready** | Waiting to be scheduled — can run but CPU is busy with another process |
| **Blocked** | Suspended, not ready to run — waiting for some event to complete |
| **New** | Process is being created |
| **Dead** | Process has finished execution |

### Why Does a Process Get Blocked?
- A process issues a **read from disk** — that read takes time
- The process is moved to Blocked state (no point sitting on the CPU doing nothing)
- When the disk completes the read, it issues an **interrupt**
- The OS catches the interrupt, marks the process as Ready again
- The scheduler can now put it back on the CPU

---

## 8. Process Control Block (PCB)

### Say this in interview
> "The PCB is the OS's data structure to track every process. It holds everything the OS needs to know about a process — its state, CPU context, memory info, and file descriptors. When the OS switches from one process to another, it saves the current process's state into its PCB and loads the next process's PCB."

### Details
- Information of each process is stored in its **PCB (Process Control Block)**
- The OS maintains a **linked list of PCBs** — one per process
- When the CPU context switches, the OS saves registers into the current process's PCB and restores from the next process's PCB

---

## 9. System Calls

### Say this in interview
> "A system call is how a user-space program requests a privileged service from the OS kernel — like reading a file or opening a socket. It's essentially a controlled gate into the kernel; the CPU elevates its privilege level, executes kernel code, then returns to user mode."

### Details
- A system call is a **function call of higher privilege** that invokes OS code
- Used for:
  - Access to hardware (e.g., `socket()`)
  - Reading/writing from disk
  - Creating processes
- **POSIX API** — a standard set of system calls that an OS must implement (used by Linux, macOS, etc.)

### What Happens During a System Call?
- CPU has **multiple privilege levels**:
  - **User mode** — to run user code (lower privilege)
  - **Kernel mode** — to run OS code (higher privilege)
- When a system call is made, a special **trap instruction** is executed:
  1. Moves CPU to **higher privilege level** (user → kernel mode)
  2. **Switches to kernel stack**
  3. **Saves context** (old PC, registers) on the kernel stack
- After the system call completes, privilege is dropped back to user mode and execution resumes

---

## 10. Key System Calls: fork(), exec(), exit(), wait()

### 10.1 fork()

#### Say this in interview
> "`fork()` creates a new child process by making a **complete copy** of the parent's memory image. After the fork, both parent and child run concurrently. The key distinction: `fork()` returns the child's PID to the parent and returns 0 to the child — this is how you tell which side of the fork you're on."

#### Details
- Creates a **child process** from the parent
- The `init` process is the **ancestor of all processes** in the system
- What `fork()` does:
  - A new process is created by **making a copy of the parent's memory image**
- **Return value of fork() is different** in parent and child:
  - **Parent** receives a **non-zero** value (the child's PID)
  - **Child** receives **0**

```cpp
int pid = fork();
if (pid == 0) {
    // I am the child
} else {
    // I am the parent, pid = child's PID
}
```

---

### 10.2 exec()

#### Say this in interview
> "`exec()` replaces the current process's memory image with a new program. It doesn't create a new process — it transforms the calling process into a different one. Commonly used right after `fork()` in the child to run a different program."

#### Details
- Makes a process **execute a given executable**
- The current process's code/data/stack are **replaced** with the new program's
- After a successful `exec()`, the original code never resumes

---

### 10.3 exit() and wait()

#### Say this in interview
> "`exit()` terminates a process, but the process doesn't fully disappear — it becomes a **zombie** until its parent calls `wait()` to reap it. `wait()` lets the parent collect the child's exit status and allows the OS to clean up the PCB."

#### Details
- `exit()` — process signals it is done; OS terminates the process
- A **terminated process exists as a zombie** — its entry in the process table remains until the parent acknowledges it
- When the **parent calls `wait()`**, the zombie child is **cleaned up (reaped)**
- Special case: If the **parent dies before the child**, the `init` process **adopts the orphan** and calls `wait()` to clean up zombie children

---

## 11. Process Execution and Privilege Levels

### Say this in interview
> "Normal function calls are just jump instructions — cheap and fast, staying in user mode. System calls are different: they cross the user-kernel boundary via a trap instruction, elevating privilege and switching stacks. Context switches go even further — saving the entire CPU state of one process and loading another's."

### Process Execution Flow
1. OS allocates memory and creates a memory image of the process
2. OS points CPU's PC to the first instruction of the process
3. After setup, **OS is out of the way** — process executes directly on the CPU
4. OS only re-enters when a system call, interrupt, or timer fires

### Normal Function Call vs System Call
| | Normal Function Call | System Call |
|---|---|---|
| Mechanism | Jump instruction | Trap instruction |
| Privilege level change | No (stays in user mode) | Yes (user → kernel mode) |
| Stack switch | No | Yes (switches to kernel stack) |
| Context saved | No | Yes (PC, registers saved) |
| Speed | Fast | Slower (mode switch overhead) |

---

## 12. Context Switch

### Say this in interview
> "A context switch is when the OS saves the CPU state of the currently running process and loads the CPU state of another process. It's how the OS time-shares the CPU — it happens so fast and frequently that each process feels like it has the CPU to itself."

### How a Context Switch Works (Step by Step)

1. **Process A** is running in user mode
2. A **system call or timer interrupt** fires → Process A moves from user mode to **kernel mode**
3. OS **saves the context of Process A** (PC, registers, stack pointer) into A's PCB
4. OS **switches to Process B's kernel stack**
5. OS **restores Process B's saved context** from B's PCB into the CPU registers
6. OS returns from kernel mode → **Process B starts executing** in user mode

```
Process A (user) → trap/interrupt → kernel mode
                                         ↓
                                  save A's context
                                         ↓
                                  load B's context
                                         ↓
                              Process B (user) resumes
```

---

## 13. Interview Problems

**Problem 1 — fork() return value**
```c
int pid = fork();
printf("%d\n", pid);
```
> How many times does this `printf` execute and what are the possible values printed? What if you call `fork()` twice in a row — how many processes exist?

*Key concepts tested:* fork() semantics, return values, process tree.

---

**Problem 2 — Zombie Process**
> What is a zombie process? When is it created? How is it cleaned up? What happens if the parent never calls `wait()` — is this a memory leak? How does `init` prevent zombie accumulation?

*Key concepts tested:* exit(), wait(), zombie, orphan adoption by init.

---

**Problem 3 — System Call vs Function Call**
> Explain the exact sequence of events when a process calls `read()` on a file. At what point does the CPU privilege level change? What is saved and where? What makes system calls slower than regular function calls?

*Key concepts tested:* Trap instruction, kernel mode, context save on kernel stack.

---

**Problem 4 — Process States**
> A process calls `read()` from disk. Walk through every state transition the process goes through from the moment it calls `read()` until the data is available. What triggers the transition from Blocked → Ready?

*Key concepts tested:* Process states, I/O blocking, interrupts, scheduler.

---

**Problem 5 — fork() + exec() pattern**
> Why do most shells implement "run this command" using `fork()` followed by `exec()` in the child, rather than just `exec()` directly? What would happen if the shell called `exec()` without forking first?

*Key concepts tested:* fork/exec pattern, process replacement vs creation.

---

**Problem 6 — Context Switch Overhead**
> What is saved and restored during a context switch? Why can't the OS simply pause one process and start another without saving state? What is the performance cost of frequent context switches?

*Key concepts tested:* PCB, CPU context, TLB flush, cache invalidation, scheduling tradeoffs.