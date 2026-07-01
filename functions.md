# Functions in C++

## Function Basics

- Functions have a memory address — they are **lvalues**.
- A function is invoked via `operator()`.
- When you call `f()`, execution jumps to that memory address and a new stack frame is pushed.

---

## Function Pointers

A function pointer stores the address of a function and allows calling it indirectly.

### Syntax

```cpp
return_type (*pointerName)(param_types) = &functionName;
```

### Examples

```cpp
// Function prototypes
int foo();
double goo();
int hoo(int x);

// Function pointer declarations and initialization
int (*fcnPtr1)()      { &foo };  // ok
int (*fcnPtr2)()      { &goo };  // error: return type mismatch
double (*fcnPtr4)()   { &goo };  // ok
int (*fcnPtr3)(int)   { &hoo };  // ok
fcnPtr1 = &hoo;                  // error: parameter mismatch
```

### Calling via Function Pointer

```cpp
int result1 = (*fcnPtr3)(5);  // explicit dereference
int result2 = fcnPtr3(5);     // implicit call (also valid)
```

### Callback Pattern

Function pointers enable **callbacks** — passing behavior as an argument.

```cpp
void forEach(int* arr, int size, void (*callback)(int)) {
    for (int i = 0; i < size; i++)
        callback(arr[i]);
}

void printVal(int x) { std::cout << x << '\n'; }

forEach(arr, 5, printVal);
```

---

## Heap and Stack

### Stack

The stack is a fixed-size memory region managed automatically by the CPU via the **stack pointer** (SP register).

- Each function call pushes a **stack frame** containing:
  - Local variables
  - Parameters
  - Return address (so the CPU knows where to resume after the function exits)
- Stack frame is popped automatically when the function returns.

**Advantages of the Stack:**
- Very fast allocation (just a pointer increment)
- Memory lifetime is automatic (tied to scope)
- All sizes known at compile time — direct variable access

**Limitations:**
- Fixed size (typically 1–8 MB) — large allocations cause **stack overflow**
- Cannot resize at runtime

### Heap (Dynamic Memory)

The heap allows allocating memory at runtime with `new` / `delete`.

```cpp
int* ptr   { new int };        // allocates 4 bytes on the heap
int* arr   { new int[10] };    // allocates 40 bytes on the heap

delete ptr;                    // free single allocation
delete[] arr;                  // free array allocation
```

- Sequential `new` calls do **not** guarantee sequential addresses.
- Dereferencing a pointer is **slower** than accessing a stack variable directly.
- Failing to `delete` causes a **memory leak**.
- Deleting a `nullptr` is safe — it's a no-op.

### Stack vs Heap Summary

| Property         | Stack                     | Heap                        |
|------------------|---------------------------|-----------------------------|
| Allocation speed | Very fast                 | Slower (OS involvement)     |
| Size limit       | Small (fixed)             | Large (limited by RAM)      |
| Lifetime         | Automatic (scope-based)   | Manual (`new`/`delete`)     |
| Access           | Direct (variable)         | Via pointer (dereference)   |
| Resize at runtime| No                        | Yes (`realloc` / `new[]`)   |

---

## Command-Line Arguments

```cpp
int main(int argc, char* argv[]) {
    // argc = argument count (includes program name)
    // argv = array of C-strings (argument values)
    // argv[0] = program name
    // argv[1..argc-1] = user-provided arguments
}
```

```cpp
// Example: ./program hello 42
// argc = 3
// argv[0] = "program"
// argv[1] = "hello"
// argv[2] = "42"
```

---

## Interview Problems

### 1. Sort with a Custom Comparator via Function Pointer

Write a function that sorts an integer array in either ascending or descending order based on a comparator passed as a function pointer.

```cpp
bool ascending(int a, int b)  { return a < b; }
bool descending(int a, int b) { return a > b; }

void bubbleSort(int* arr, int n, bool (*cmp)(int, int)) {
    for (int i = 0; i < n - 1; i++)
        for (int j = 0; j < n - i - 1; j++)
            if (!cmp(arr[j], arr[j+1]))
                std::swap(arr[j], arr[j+1]);
}
```

**Key insight:** Function pointers decouple the sorting logic from the comparison strategy.

---

### 2. Detect a Stack Overflow Scenario

What happens here and why?

```cpp
void recurse() { recurse(); }
int main() { recurse(); }
```

**Answer:** Each call pushes a new stack frame. Since the stack is fixed-size and there is no base case, the stack exhausts its memory → **stack overflow** (undefined behavior / program crash). The fix is a proper base case or using iteration.

---

### 3. Dangling Pointer After `delete`

What is wrong with this code?

```cpp
int* p = new int(42);
delete p;
std::cout << *p;  // ?
```

**Answer:** After `delete p`, the memory is freed but `p` still holds the old address — it is now a **dangling pointer**. Dereferencing it is undefined behavior. Fix: set `p = nullptr` after deletion.

---

### 4. Memory Leak Detection

Find the memory leak:

```cpp
void process() {
    int* data = new int[100];
    if (someCondition()) return;  // leak!
    // ...
    delete[] data;
}
```

**Answer:** If `someCondition()` is true, the function returns early before `delete[]`, leaking 400 bytes. Fix: use RAII (smart pointers) or ensure every exit path cleans up.

---

### 5. Callback Registration System

Implement a simple event system where multiple callbacks can be registered and fired.

```cpp
#include <vector>
#include <functional>

class EventEmitter {
    std::vector<std::function<void(int)>> listeners;
public:
    void on(std::function<void(int)> cb) { listeners.push_back(cb); }
    void emit(int value) {
        for (auto& cb : listeners) cb(value);
    }
};
```

**Key insight:** `std::function` is the modern type-safe alternative to raw function pointers, supporting lambdas and functors.

---

### 6. Stack Frame and Return Address

Explain what the return address in a stack frame is and why corrupting it (e.g., buffer overflow) is dangerous.

**Answer:** The return address is stored in the stack frame so the CPU knows where to resume execution after the function returns. A buffer overflow can overwrite this address, redirecting execution to arbitrary code — the basis of **ret2libc / ROP** attacks. Modern mitigations: stack canaries, ASLR, NX bit.
