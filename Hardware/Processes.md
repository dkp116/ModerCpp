# Process 

A process is an instance of a running program, together with its allocated resources and execution state. It can be broken down into:
- Stack
- Heap
- Written lines of code 
- Global variables 

Processes are managed by the kernal and all proccesses are on a table with a unique id called PID. Common states are New, Ready, Running, Waiting/Blocked and Terminated.   

Code is loaded into RAM. The CPU fetches instructions from memory and uses registers while executing them. 

With modern computing, each proces has its own virtual memmory addresses and this is translated by the MMU. 

## Process Control Block

The PCB is a table that contains all the information of the process on it 



| PCB Component | Description |
|---|---|
| Process ID (PID) | Unique identifier for the process |
| Process State | Whether the process is Ready, Running, Waiting, etc. |
| Program Counter | Address of the next instruction to execute |
| CPU Registers | Stores the current CPU register values |
| Scheduling Information | Priority and scheduling-related information |
| Memory Information | Information about allocated memory and page tables |
| I/O Information | Open files and allocated I/O devices |
| Accounting Information | CPU usage, execution time and other statistics |


This is alot of information for a kernal to search through when there is a context swithch, in Linux this infromaiton is stored in task_struct, this contains pointers to the infromation it needs.

In linux you can view this information via 

```bash
cat /proc/<PID>/io  //or other informaiton you want to view 
```
## CPU Register
An interrput happesn by either the schudler or user and this causes the the active process to change.
| Register | Abbreviation | Purpose |
|---|---|---|
| Program Counter | PC / RIP | Holds the address of the next instruction to execute. |
| Stack Pointer | SP / RSP | Holds the address of the top of the current stack. Used for function calls, local variables and return addresses. |
| Base Pointer / Frame Pointer | BP / RBP | Points to a reference location within the current stack frame, helping access function parameters and local variables. |
| General Purpose Registers | GPRs | Store temporary data, operands, memory addresses and calculation results. |
| Instruction Register | IR | Holds the current instruction being decoded or executed (conceptual in many modern CPUs). |
| Flags Register | FLAGS / RFLAGS | Stores processor status flags, such as zero, carry, sign and overflow. |
| Memory Address Register | MAR | Holds a memory address for a memory access (conceptual CPU architecture register). |
| Memory Data Register | MDR | Holds data being transferred to or from memory (conceptual CPU architecture register). |
| Control Registers | CR0, CR2, CR3, CR4 | Control processor operation, memory management and paging on x86 CPUs. |
| Segment Registers | CS, DS, SS, ES, FS, GS | Hold segment selectors used for memory segmentation and other architecture-specific purposes. |


## Context Switch

A context switch occurs when the CPU stops executing one thread and switches to another.

A context switch can be triggered by:
- A timer interrupt (time slice expires).
- An I/O interrupt.
- A system call that causes the current thread to block or yield.
- Other scheduling events.

During a context switch:

1. The kernel saves the outgoing thread's CPU execution state, including necessary registers, the program counter and stack pointer.
2. The scheduler selects the next runnable thread.
3. The kernel restores the incoming thread's saved CPU state.
4. The CPU resumes execution of the incoming thread.

CPU registers are saved and restored, not flushed. CPU caches are generally not flushed during a context switch.

## Inter-Process Communication (IPC)

Processes often need to communicate and exchange data with each other. This is called Inter-Process Communication (IPC).

Common IPC mechanisms include:

- **Pipes:** Allow processes to communicate through a stream of bytes.  eg **"|"**
- **Named Pipes:** Allow unrelated processes to communicate.
  ```bash
  mkfifo mypipe //this creates a named pipe that can be called in another terminal to receice data 
  ```

- **Shared Memory:** Allows multiple processes to access the same memory region.
- **Message Queues:** Allow processes to exchange messages.
- **Sockets:** Allow processes to communicate locally or over a network.
- **Signals:** Allow processes to notify each other of events.

Higher-level communication technologies include:

- **REST:** An architectural style commonly using HTTP and JSON.
- **gRPC:** An RPC framework allowing processes to call functions exposed by other processes, this uses protobufs and http underneath.
- **Protocol Buffers (Protobuf):** A binary serialisation format used to encode structured data for communication.