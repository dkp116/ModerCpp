# Threads

Threads are individual execution paths within a process. You can think of them as workers that perform tasks within the same application.

A process can contain:
- One thread (single-threaded).
- Multiple threads (multithreaded).

**Concurrency** means multiple tasks make progress during overlapping periods of time. Multiple threads allow a process to perform concurrent tasks.

**Parallelism** is when multiple threads actually execute at the same time, usually on different CPU cores.

## 1. What do threads share?

Threads belonging to the same process share many resources:

- Virtual address space.
- Heap memory.
- Global variables.
- Program code.
- Open file descriptors.

However, each thread has its own:

- Stack.
- CPU registers.
- Program counter (instruction pointer).
- Thread ID.
- Thread-specific execution state.

This shared memory allows threads to communicate easily, but it also introduces the possibility of **race conditions**.

## 2. How are threads managed?

The operating system scheduler manages which threads get CPU time.

In Linux, each thread has its own kernel task structure (`task_struct`), which stores information about that thread, including its execution state and scheduling information.

Threads belonging to the same process share certain resources, such as their address space and file descriptor table.

Some operating systems also support user-level threads, which can be managed by a userspace threading library rather than individually scheduled by the kernel.

## 3. How do we safely manage threads?

Because threads share memory, two threads might try to access or modify the same variable simultaneously.

This can produce a **race condition**.

For example:

```cpp
int counter = 0;

// Thread 1
counter++;

// Thread 2
counter++;
```

You might expect the result to be `2`, but without synchronization, the result can be incorrect.

This is because `counter++` is not necessarily one indivisible operation. It involves reading, incrementing and writing the value.

There are several synchronization mechanisms to prevent this.

### A. Mutex (Mutual Exclusion)

A mutex allows only one thread at a time to access a protected section of code.

Think of it as a lock on a door: one thread enters, and the others must wait until it releases the lock.

C++ example:

```cpp
#include <mutex>

std::mutex mtx;
int counter = 0;

void increment() {
    std::lock_guard<std::mutex> lock(mtx);
    counter++;
}
```

Here:
1. A thread acquires the mutex.
2. It increments the counter.
3. The lock is automatically released when the `lock_guard` goes out of scope.
4. Another thread can then acquire the lock.

### B. Semaphore

A semaphore is a synchronization primitive that controls access to a resource using a counter.

There are two common types:

- **Binary semaphore:** Has two states, available or unavailable. It can be used to control access to a resource.
- **Counting semaphore:** Allows a specified number of threads to access a resource simultaneously.

For example, imagine a server can handle five concurrent requests. A counting semaphore initialized to five can limit access to five threads at once.

### C. Atomic Operations

An atomic operation is performed indivisibly: other threads cannot observe it halfway through its execution.

For example:

```cpp
#include <atomic>

std::atomic<int> counter{0};

void increment() {
    counter++;
}
```

The increment is atomic, so multiple threads can safely update the counter without a mutex.

**Important:** Atomic does not mean that context switches cannot happen. A thread can still be interrupted or switched out while using an atomic variable. The guarantee is that the atomic operation itself cannot be observed partially completed by another thread.

## 4. Other Synchronization Mechanisms

| Mechanism | Purpose |
|---|---|
| Mutex | Allows only one thread at a time into a protected critical section |
| Semaphore | Controls how many threads can access a resource |
| Atomic | Makes individual operations indivisible and safe against concurrent access |
| Condition variable | Allows threads to sleep until a particular condition becomes true |

there are 2 types of Semaphores, Binary and Counting. Counting semaphore restricts amount of thread can access certain areas and binary sempahore acts like a lock. Both are in the standard.


Actions with a thread:
| C++ Function | Meaning |
|---|---|
| `thread()` | Creates and starts a thread |
| `join()` | Waits for a thread to finish |
| `detach()` | Lets a thread run independently |
| `joinable()` | Checks whether a thread can be joined or detached |

What if thread goes out of scope?
```cpp
#include <thread>
#include <iostream>

void worker() {
    std::cout << "Working...\n";
}

int main() {
    {
        std::thread t(worker);
    } // t goes out of scope here

    return 0;
}
```
In C++, if a std::thread object goes out of scope while it is still joinable, its destructor calls std::terminate().


## Producer Consumer Problem

## Lock Free Programming 

