# OOP Concepts: Composition, Aggregation, Association, Dependency & std::reference_wrapper

---

## 1. Composition

### What it is (say this in interview)
> "Composition is a 'has-a' relationship where the part **belongs exclusively** to one object and its lifetime is **tied** to the owner. If the owner is destroyed, so is the part. Think of a heart inside a body — the heart cannot exist independently of the body."

### Rules for Composition
- The part (member) is part of the object (class)
- The part **belongs to only one object** at a time — if part of one class, cannot be part of another class
- The part's **existence is managed** by the object (class handles creation and destruction)
- The part **does not know** about the existence of the object (class)
- Life of the part is tied to the lifetime of the class

### Real-World Example
- A **heart** is part of a **body** — the heart cannot belong to two bodies at once, and its lifetime is tied to the body.

### Key Implementation Detail
- Typically uses **normal member variables**
- Can use pointer members **if the class handles object allocation/deallocation itself**
- **Responsible for creation and destruction** of parts

---

## 2. Composition and Class Members

### When should you use a class member instead of direct implementation?

One question that new programmers often ask when it comes to object composition is:
> *"When should I use a class member instead of direct implementation of a feature?"*

For example, instead of using the `Point2D` class to implement the `Creature`'s location, we could have instead just added 2 integers to the `Creature` class and written code in the `Creature` class to handle the positioning.

However, making `Point2D` its own class (and a member of `Creature`) has a number of benefits:

**1. Simplicity and focus:**
Each individual class can be kept relatively simple and straightforward, focused on performing one task well. This makes those classes easier to write and much easier to understand, as they are more focused. For example, `Point2D` only worries about point-related stuff, which helps keep it simple.

**2. Self-contained and reusable:**
Each class can be self-contained, which makes them reusable. For example, we could reuse our `Point2D` class in a completely different application. Or if our creature ever needed another point (for example, a destination it was trying to get to), we can simply add another `Point2D` member variable.

**3. Delegation of responsibility:**
The outer class can have the class members do most of the hard work, and instead focus on **coordinating the data flow** between the members. This helps lower the overall complexity of the outer class, because it can delegate tasks to its members, who already know how to do those tasks. For example, when we move our `Creature`, it delegates that task to the `Point` class, which already understands how to set a point. Thus, the `Creature` class does not have to worry about how such things would be implemented.

### Rule of Thumb
> A good rule of thumb is that **each class should be built to accomplish a single task**. That task should either be:
> - The **storage and manipulation** of some kind of data (e.g. `Point2D`, `std::string`), **OR**
> - The **coordination of its members** (e.g. `Creature`)
>
> Ideally **not both**.

In the case of our example, it makes sense that `Creature` shouldn't have to worry about how `Points` are implemented, or how the name is being stored. `Creature`'s job isn't to know those intimate details. `Creature`'s job is to worry about how to coordinate the data flow and ensure that each of the class members knows what it is supposed to do. It's up to the individual classes to worry about how they will do it.

---

## 3. Aggregation

### What it is (say this in interview)
> "Aggregation is also a 'has-a' relationship, but the part **can belong to multiple objects** and its lifetime is **independent** of the owner. If the owner is destroyed, the part continues to exist. Think of a teacher who can belong to multiple departments — the teacher exists independently of any single department."

### Rules for Aggregation
To qualify as an aggregation, a whole object and its parts must have the following relationship:

- The part (member) is part of the object (class)
- The part (member) **can (if desired) belong to more than one object** (class) at a time
- The part (member) **does not have its existence managed** by the object (class)
- The part (member) **does not know** about the existence of the object (class)

### Detailed Explanation
Like a composition, an aggregation is still a **part-whole relationship**, where the parts are contained within the whole, and it is a **unidirectional relationship**. However, unlike a composition:
- Parts can belong to more than one object at a time
- The whole object is **not responsible** for the existence and lifespan of the parts
- When an aggregation is created, the aggregation is **not responsible for creating** the parts
- When an aggregation is destroyed, the aggregation is **not responsible for destroying** the parts

### Real-World Example
Consider the relationship between a **person and their home address**:
- The address can belong to **more than one person** at a time (e.g., you and your roommate or significant other)
- The address is **not managed by the person** — the address probably existed before the person got there, and will exist after the person is gone
- A person knows what address they live at, but **the address doesn't know** what people live there

Therefore, this is an **aggregate relationship**.

### Key Implementation Detail
- Typically uses **pointer or reference members** that point to or reference objects that live outside the scope of the aggregate class
- **NOT responsible for creating or destroying parts**

---

## 4. Association

### What it is (say this in interview)
> "Association is a 'uses-a' relationship between two **otherwise unrelated** objects. Neither owns the other, neither manages the other's lifetime, and the relationship can be bidirectional. Think of a doctor and a patient — they have a meaningful relationship, but neither is a 'part' of the other, and both exist independently."

### Rules for Association
To qualify as an association, an object and another object must have the following relationship:

- The associated object (member) is **otherwise unrelated** to the object (class)
- The associated object (member) **can belong to more than one object** (class) at a time
- The associated object (member) **does not have its existence managed** by the object (class)
- The associated object (member) **may or may not know** about the existence of the object (class)

### Key Difference from Aggregation
Unlike a composition or aggregation, where the part is a **part of the whole object**, in an association, **the associated object is otherwise unrelated to the object**. Just like an aggregation:
- The associated object can belong to multiple objects simultaneously
- It isn't managed by those objects

However, unlike an aggregation (which is always unidirectional), in an association **the relationship may be unidirectional or bidirectional** — both objects can be aware of each other.

### Real-World Example
The relationship between **doctors and patients** is a great example:
- The doctor clearly has a relationship with his patients, but conceptually it's **not a part/whole** (object composition) relationship
- A doctor can see **many patients** in a day, and a patient can see **many doctors** (perhaps they want a second opinion, or they are visiting different types of doctors)
- **Neither of the object's lifespans are tied to the other**
- A `Doctor` object knows about its patients (has a list), and a `Patient` object can know about its doctors — **bidirectional**

### Key Implementation Detail
- Often implemented with **pointers or references** to the associated object
- Can be stored as a member variable (long-lived), or just passed as a function parameter (short-lived)
- The relationship verb is **"uses-a"**

### Code Example

```cpp
#include <string>
#include <vector>
#include <functional>

// Forward declaration — Doctor needs to know Patient exists and vice versa
class Patient;

class Doctor {
    std::string m_name;
    std::vector<std::reference_wrapper<const Patient>> m_patients;  // knows about patients
public:
    Doctor(std::string name) : m_name{ name } {}
    void addPatient(Patient& patient);
    const std::string& getName() const { return m_name; }
};

class Patient {
    std::string m_name;
    std::vector<std::reference_wrapper<const Doctor>> m_doctors;   // also knows about doctors
public:
    Patient(std::string name) : m_name{ name } {}
    void addDoctor(Doctor& doctor);
    const std::string& getName() const { return m_name; }
};

// Bidirectional — when patient sees a doctor, both sides are updated
void Doctor::addPatient(Patient& patient) {
    m_patients.push_back(patient);
    patient.addDoctor(*this);  // patient now knows this doctor too
}
```

> Neither `Doctor` nor `Patient` owns the other. Neither manages the other's creation or destruction. This is a pure association.

---

## 5. Dependencies

### What it is (say this in interview)
> "A dependency is the **weakest** form of relationship — one object temporarily uses another object's functionality to accomplish a specific task, but doesn't store it as a member. It's like using a screwdriver to fix something: you pick it up, do the job, and put it back. You don't 'own' the screwdriver — you just depend on it in the moment."

### Detailed Explanation
In casual conversation, we use the term dependency to indicate that an object is **reliant upon another object for a given task**. For example:
- If you break your foot, you are **dependent on crutches** to get around (but not otherwise)
- Flowers are **dependent upon bees** to pollinate them, in order to grow fruit or propagate (but not otherwise)

A dependency occurs when **one object invokes another object's functionality** in order to accomplish some specific task. This is a **weaker relationship than an association**, but still, **any change to the object being depended upon may break functionality** in the (dependent) caller.

> A dependency is always a **unidirectional relationship**.

### Key Difference from Association
- In an **association**, the related object is stored as a **member variable** — the relationship is persistent
- In a **dependency**, the related object is used **temporarily** — typically passed as a function parameter, created locally inside a function, or used just once
- The dependent object does **not** hold onto a reference or pointer to the dependency after the function ends

### Code Example

```cpp
#include <iostream>

class Printer {
public:
    void print(const std::string& text) const {
        std::cout << text << '\n';
    }
};

class Report {
    std::string m_content;
public:
    Report(std::string content) : m_content{ content } {}

    // Printer is a DEPENDENCY — it is passed in, used briefly, not stored
    void printReport(const Printer& printer) const {
        printer.print(m_content);
    }
};

int main() {
    Report report{ "Q3 Financial Summary" };
    Printer printer;
    report.printReport(printer);  // Report depends on Printer for this one task
    return 0;
}
```

> `Report` does not store a `Printer` as a member. It only uses one when `printReport()` is called. This is a dependency.

---

## 6. Dependency Injection via Constructor

### What it is (say this in interview)
> "Dependency injection is a design pattern where instead of a class **creating its own dependencies internally**, those dependencies are **supplied from the outside** — typically through the constructor or a function parameter. This decouples the class from specific implementations, making it easier to test, swap, and extend."

### The Problem: Hardcoded Dependencies

```cpp
class Report {
    Printer m_printer;  // Report creates and owns its Printer — tightly coupled
public:
    Report() : m_printer{} {}  // no way to substitute a different Printer
    void printReport() { m_printer.print(m_content); }
};
```

Problems with this:
- `Report` is now tightly coupled to `Printer` — you can't substitute a `FilePrinter` or `PDFPrinter`
- Hard to test in isolation — you can't pass in a mock printer
- Violates the **Open/Closed Principle**: to change printer behavior you must modify `Report`

### The Solution: Constructor Injection

Instead of creating the dependency internally, **accept it via the constructor**:

```cpp
class IPrinter {          // abstract interface
public:
    virtual void print(const std::string& text) const = 0;
    virtual ~IPrinter() = default;
};

class ConsolePrinter : public IPrinter {
public:
    void print(const std::string& text) const override {
        std::cout << text << '\n';
    }
};

class FilePrinter : public IPrinter {
public:
    void print(const std::string& text) const override {
        // write to file...
    }
};

class Report {
    std::string m_content;
    const IPrinter& m_printer;  // dependency injected — stored as reference (aggregation)

public:
    // Constructor injection: the caller decides what kind of printer to use
    Report(std::string content, const IPrinter& printer)
        : m_content{ content }, m_printer{ printer } {}

    void printReport() const {
        m_printer.print(m_content);
    }
};

int main() {
    ConsolePrinter consolePrinter;
    FilePrinter filePrinter;

    Report r1{ "Report A", consolePrinter };  // inject ConsolePrinter
    Report r2{ "Report B", filePrinter };     // inject FilePrinter — same class, different behavior

    r1.printReport();
    r2.printReport();
    return 0;
}
```

### Types of Dependency Injection

| Type | How it works | When to use |
|---|---|---|
| **Constructor injection** | Dependency passed into constructor, stored as member | When dependency is required for the whole lifetime of the object |
| **Method/function injection** | Dependency passed as function parameter, used temporarily | When dependency is only needed for one operation (this is the pure dependency case) |
| **Setter injection** | Dependency set via a `setX()` method after construction | When dependency is optional or needs to be swapped at runtime |

### Why Constructor Injection is Preferred
- Makes dependencies **explicit and visible** — you can see exactly what a class needs just from its constructor signature
- Guarantees the object is **always in a valid state** — required dependencies can't be missing
- Enables **easy testing** — inject a mock/stub in tests, the real object in production
- Enables **polymorphism** — inject different concrete types through the same interface

### Relationship to Association vs Aggregation
When you inject a dependency via constructor and store it as a member:
- If the injected object **can be null** → use a pointer → borderline aggregation
- If the injected object is **guaranteed non-null** → use a reference or `std::reference_wrapper` → clean aggregation
- If the injected object is only used inside one function and not stored → pure dependency (not stored as member at all)

---

## 7. Full Summary Table

| Property | Composition | Aggregation | Association | Dependency |
|---|---|---|---|---|
| Relationship type | Whole/part | Whole/part | Otherwise unrelated | Otherwise unrelated |
| Members can belong to multiple classes | No | Yes | Yes | Yes |
| Members' existence managed by class | Yes | No | No | No |
| Directionality | Unidirectional | Unidirectional | Uni or Bidirectional | Unidirectional |
| Relationship verb | Part-of | Has-a | Uses-a | Depends-on |
| Stored as member | Yes | Yes (ptr/ref) | Yes (ptr/ref) | No (passed in) |
| Lifetime tied to owner | Yes | No | No | No |

### Compositions:
- Typically use normal member variables
- Can use pointer members if the class handles object allocation/deallocation itself
- Responsible for creation/destruction of parts

### Aggregations:
- Typically use pointer or reference members that point to or reference objects that live outside the scope of the aggregate class
- Not responsible for creating/destroying parts

### Mixed Usage
It is worth noting that **the concepts of composition and aggregation can be mixed freely within the same class**. It is entirely possible to write a class that is responsible for the creation/destruction of some parts but not others.

For example, our `Department` class could have a **name** and a **Teacher**:
- The **name** would probably be added to the `Department` by **composition**, and would be created and destroyed with the `Department`
- The **Teacher** would be added to the department by **aggregation**, and created/destroyed independently

### Memory Safety Warning
While aggregations can be extremely useful, they are also **potentially more dangerous**, because aggregations do **not handle deallocation of their parts**. Deallocations are left to an external party to do. If the external party no longer has a pointer or reference to the abandoned parts, or if it simply forgets to do the cleanup (assuming the class will handle that), then **memory will be leaked**.

> For this reason, **compositions should be favored over aggregations**.

---

## 8. Quick Quiz

**Q: Would you implement the following as composition or aggregation?**

```
a) A ball that has a color
b) An employer that is employing multiple people
c) The departments in a university
d) Your age
e) A bag of marbles
```

**Answers:**

| Scenario | Type | Reason |
|---|---|---|
| A ball that has a color | **Composition** | Color is an intrinsic property of a ball |
| An employer employing multiple people | **Aggregation** | An employer doesn't start with any employees and hopefully doesn't destroy all its employees when it goes bankrupt |
| The departments in a university | **Composition** | Departments can't exist in absence of a university |
| Your age | **Composition** | Your age is an intrinsic property of you |
| A bag of marbles | **Aggregation** | The bag and the marbles inside have independent existences |

---

## 9. std::reference_wrapper

### What it is (say this in interview)
> "`std::reference_wrapper` is a class that **wraps a reference** and makes it behave like a copyable, assignable object. It exists because raw C++ references cannot be stored in standard containers like `std::vector` — references must be initialized at declaration and cannot be reseated. `reference_wrapper` gives us reference semantics (no null, always valid) without the assignment restriction that blocks container use."

### The Problem: Why We Can't Use `vector<reference>`

In the `Department`/`Teacher` example, we used a reference in the `Department` to store the `Teacher`. This works fine if there is only **one** `Teacher`, but what if a `Department` has **multiple** `Teachers`?

We'd like to store those `Teachers` in a list of some kind (e.g. a `std::vector`), but **fixed arrays and the various standard library lists can't hold references** because:

> **List elements must be assignable, and references can't be reassigned.**

```cpp
std::vector<const Teacher&> m_teachers{};  // ILLEGAL — does not compile
```

The compiler rejects this because:
- References must be bound at initialization
- They cannot be reassigned to point to another object later
- `std::vector` internally needs to copy/move/reassign elements (e.g., during resize), which is impossible with raw references

### Why Not Just Use Pointers?

Instead of references, we could use pointers:

```cpp
std::vector<Teacher*> m_teachers{};  // Legal, but has a problem
```

But that would **open the possibility to store or pass null pointers**. In the `Department`/`Teacher` example, we **don't want to allow null pointers**. We want guaranteed-valid references, not nullable pointers.

### The Solution: `std::reference_wrapper`

`std::reference_wrapper` is a class that:
- **Acts like a reference** (no null, always valid)
- **Allows assignment and copying**, so it's compatible with containers like `std::vector`

```cpp
#include <functional>  // std::reference_wrapper lives here

std::vector<std::reference_wrapper<const Teacher>> m_teachers{};  // Legal!
```

### Three Things You Need to Know

**1.** `std::reference_wrapper` lives in the **`<functional>` header**.

**2.** The wrapped object **cannot be an anonymous (temporary) object** — since anonymous objects have expression scope, this would leave the reference dangling:

```cpp
// BAD — 42 is a temporary, destroyed immediately, reference dangles
std::reference_wrapper<int> bad = std::ref(42);

// GOOD — named object, lifetime is explicitly controlled
int value = 42;
std::reference_wrapper<int> good = std::ref(value);
```

**3.** When you want to get your object back out of `std::reference_wrapper`, use the **`.get()` member function**:

```cpp
Teacher& teacher = m_teachers[0].get();
teacher.getName();  // now usable as a normal reference
```

### Full Working Example

```cpp
#include <functional>
#include <iostream>
#include <string>
#include <vector>

class Teacher {
    std::string m_name;
public:
    Teacher(std::string name) : m_name{ name } {}
    const std::string& getName() const { return m_name; }
};

class Department {
    // Can't use Teacher& here (not resettable), can't use Teacher* (allows null)
    // reference_wrapper is the right tool: no null, storable in vector
    std::vector<std::reference_wrapper<const Teacher>> m_teachers;

public:
    void add(const Teacher& teacher) {
        m_teachers.push_back(teacher);  // wraps the reference
    }

    void printTeachers() const {
        for (const auto& teacher : m_teachers)
            std::cout << teacher.get().getName() << '\n';  // .get() to unwrap
    }
};

int main() {
    Teacher t1{ "Alice" };
    Teacher t2{ "Bob" };
    Teacher t3{ "Charlie" };

    Department dept;
    dept.add(t1);
    dept.add(t2);
    dept.add(t3);

    dept.printTeachers();

    // t1, t2, t3 are NOT destroyed when dept goes out of scope — this is aggregation
    return 0;
}
```

### Comparison Table

| | Raw Reference | Raw Pointer | `std::reference_wrapper` |
|---|---|---|---|
| Can be null | No | Yes | No |
| Can be stored in `std::vector` | No | Yes | Yes |
| Can be reassigned | No | Yes | Yes |
| Requires `.get()` to access | No | No | Yes |
| Risk of dangling | Low | Medium | Medium (if source destroyed) |

---

## 10. Interview Problems

**Problem 1 — Design Question: Library System**
> Design a `Library` class that owns `Book` objects, but `Member`s can borrow books. Model the relationships between `Library`, `Book`, and `Member`. Which relationships are composition, aggregation, association, or dependency? What happens to books if the library closes? What happens to members?

*Key concepts tested:* All four relationship types, ownership, lifetime management.

---

**Problem 2 — Code Bug: Memory Leak in Aggregation**
```cpp
class Team {
    Player* players[11];  // aggregation — players exist externally
    ~Team() { /* intentionally empty */ }
};
```
> Where is the memory leak risk? Under what circumstances does a leak actually occur? How would you make this safe without changing it to composition?

*Key concepts tested:* Aggregation memory responsibility, external lifetime management, RAII.

---

**Problem 3 — Why Can't You Do This?**
```cpp
class Department {
    std::vector<Teacher&> m_teachers;  // why does this fail?
};
```
> Explain exactly why this doesn't compile. What are two ways to fix it? What are the trade-offs of each fix (`Teacher*` vs `std::reference_wrapper<Teacher>`)?

*Key concepts tested:* Reference semantics, `std::reference_wrapper`, null safety.

---

**Problem 4 — Dangling Reference Trap**
```cpp
std::reference_wrapper<int> getRef() {
    int x = 10;
    return std::ref(x);  // what happens here?
}
```
> What is wrong with this code? When does the dangling occur? How does this differ from the same mistake with a raw reference or raw pointer?

*Key concepts tested:* `std::reference_wrapper` lifetime rules, expression scope, undefined behavior.

---

**Problem 5 — Single Responsibility Refactor**
```cpp
class Robot {
    int x, y;
public:
    void moveTo(int newX, int newY) { x = newX; y = newY; }
    int distanceTo(int tx, int ty) { return abs(x-tx) + abs(y-ty); }
    // + 10 more position-related methods...
};
```
> This class violates the single responsibility principle. Refactor it using composition with a `Point2D` class. What are the three concrete benefits of doing this? Could `Point2D` be reused elsewhere in the codebase?

*Key concepts tested:* Composition, single responsibility, delegation, reusability.

---

**Problem 6 — Mixed Composition and Aggregation**
```cpp
class School {
    std::string m_name;
    std::vector<Teacher*> m_teachers;
};
```
> Which member is composition and which is aggregation? Write the correct destructor for `School`, given that teachers are hired externally and exist independently. What would need to change in the destructor if the school "owned" the teachers instead?

*Key concepts tested:* Identifying mixed relationships, destructor responsibility, ownership semantics.

---

**Problem 7 — Association vs Aggregation**
> A `Student` class has a list of `Course` objects they are enrolled in. A `Course` has a list of `Student` objects enrolled in it. Is this association or aggregation? Is it unidirectional or bidirectional? What design problems arise if the relationship is not kept in sync (student added to course but course not updated with student)?

*Key concepts tested:* Association vs aggregation, bidirectionality, data consistency.

---

**Problem 8 — Dependency Injection**
```cpp
class Logger {
public:
    void log(const std::string& msg) { std::cout << msg << '\n'; }
};

class OrderProcessor {
    Logger m_logger;  // created internally
public:
    void processOrder() { m_logger.log("Order processed"); }
};
```
> What is the design problem here? Rewrite `OrderProcessor` using constructor-based dependency injection with an `ILogger` interface. How does this help with unit testing? What kind of relationship is it now — composition, aggregation, or dependency?

*Key concepts tested:* Dependency injection via constructor, decoupling, testability, relationship type identification.