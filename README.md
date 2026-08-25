# Java OOP — Complete Infosys Interview Prep Guide

**How to use this file:** Read top to bottom once (Pass 1), then use the Rapid-Fire, Traps, and Cheat Sheet sections for last-minute revision. Labels used throughout:
🟢 Beginner  🟡 Intermediate  🔴 Advanced  🔥 Frequently Asked  ⚠️ Interview Trap  ⭐ Must Know

---

## 1. Introduction to OOP 🟢

**What is OOP?**
Object-Oriented Programming is a way of writing programs by modeling real-world things as **objects** — bundles of *data* (fields) and *behavior* (methods) — instead of writing one long list of instructions.

**Why OOP?**
- Real-world entities (Employee, Car, Account) map naturally to code.
- Code becomes reusable (inheritance), safe (encapsulation), and flexible (polymorphism).
- Large codebases stay maintainable because responsibilities are split across classes.

**Procedural vs OOP**

| Procedural (C-style) | OOP (Java) |
|---|---|
| Program = sequence of functions | Program = collection of interacting objects |
| Data and functions are separate | Data and functions bundled together |
| Harder to reuse/extend | Reuse via inheritance, extend via polymorphism |
| Global data is easily corrupted | Data hidden via encapsulation |

**Advantages of OOP:** modularity, reusability (inheritance), flexibility (polymorphism), security (encapsulation), easier maintenance, real-world modeling.

**Disadvantages/limitations:** steeper learning curve, can over-engineer simple problems, slightly more memory/CPU overhead than procedural code, poorly designed class hierarchies become rigid and hard to change.

**Real-world analogy:** A *Car* is a class (blueprint). Your actual car in the parking lot is an *object* (instance) — it has state (color, fuel level) and behavior (drive, brake).

**Objects and Classes**
- **Class** = blueprint/template. No memory is allocated just by writing a class.
- **Object** = actual instance created from the class, using memory.

**State, Behavior, Identity**
- *State* = values of an object's fields at a given time (e.g., car's color = "red").
- *Behavior* = what an object can do (methods, e.g., `drive()`).
- *Identity* = what makes one object distinct from another, even if state is identical (two red cars are still two different cars — different memory addresses).

**Object creation**
```java
Car c = new Car();
```
`new` allocates memory on the heap, the constructor initializes it, and `c` (on the stack) stores a **reference** to that memory.

**References vs Objects**
- The **object** lives on the heap.
- The **reference variable** (`c`) is a pointer/handle to that object, stored on the stack (if it's a local variable).
- Assigning `c2 = c1` copies the reference, NOT the object — both variables now point to the same object.

**Stack vs Heap (interview level)**

| Stack | Heap |
|---|---|
| Stores local variables, reference variables, method call frames | Stores actual objects and instance data |
| Fast access, LIFO | Managed by Garbage Collector |
| Memory freed automatically when method returns | Memory freed only when object becomes unreachable |

```java
class Car {
    String color;        // instance variable — state
    void drive() {        // instance method — behavior
        System.out.println("Car is driving");
    }
}
```
**Line-by-line:**
- `class Car { }` — defines a blueprint named `Car`.
- `String color;` — every `Car` object will have its own `color` field.
- `void drive() { ... }` — behavior every `Car` object can perform; `void` means it returns nothing.

**🔥 Interview Q&A**
- **Q: What is OOP in one line?** A: A programming paradigm that organizes code around objects containing data and behavior, built on encapsulation, inheritance, polymorphism, and abstraction.
- **Q: Is Java 100% object-oriented?** A: No — Java has primitive types (`int`, `char`, etc.) that are not objects, so it's not purely object-oriented (unlike, say, Smalltalk).

---

## 2. Class and Object 🟢

**Class:** A user-defined blueprint that defines fields (state) and methods (behavior). No memory allocated for a class itself (only for `static` members, which live once per class).

**Object:** A runtime instance of a class, created with `new`, occupying memory on the heap.

**Object creation walkthrough**
```java
Student s1 = new Student();
Student s2 = new Student();
```
1. JVM allocates memory on the heap for a new `Student` object.
2. The `Student()` constructor runs, initializing fields to defaults (`0`, `null`, `false`) or explicit values.
3. The heap address is returned and stored in the reference variable `s1`.
4. The same happens again for `s2` — a **separate** object at a **different** heap address.
5. `s1` and `s2` are independent: changing `s1.name` does NOT affect `s2.name`.

**Reference variables**
- `s1` doesn't hold the object itself — it holds an address pointing to the object.
- `Student s3 = s1;` — now `s3` and `s1` point to the **same** object. `s3.name = "X"` changes what `s1.name` sees too.

**Instance vs Local vs Static variables**

| Type | Belongs to | Memory | Default value | Lifetime |
|---|---|---|---|---|
| Instance variable | Each object | Heap (inside object) | Yes (0/null/false) | Until object is garbage collected |
| Local variable | A method/block | Stack | No — must be initialized before use | Until method returns |
| Static variable | The class itself (shared) | Method area (class-level, conceptually shared heap area) | Yes | Until class is unloaded (effectively program lifetime) |

**`this` keyword (preview — full section later):** refers to the current object, mainly used to resolve naming conflicts between instance variables and parameters.

**Object lifecycle & Garbage Collection basics**
1. Object created via `new` → lives on heap.
2. Used via one or more references.
3. Becomes **unreachable** when no reference points to it (reference set to `null`, goes out of scope, reassigned).
4. JVM's **Garbage Collector (GC)** automatically reclaims memory of unreachable objects — Java has no manual `free()`/`delete`.
5. `System.gc()` only *requests* GC; it doesn't guarantee immediate collection.

**🔥 Interview Q&A**
- **Q: What is a class?** A: A blueprint that defines the fields and methods an object of that type will have.
- **Q: What is an object?** A: A runtime instance of a class with its own state, stored on the heap.
- **Q: Difference between class and object?** A: Class = template (no memory for instance data); Object = actual instance (occupies heap memory).
- **Q: Can we create an object without using `new`?** ⚠️ A: Yes — e.g., via reflection (`clazz.newInstance()` / `Constructor.newInstance()`), deserialization, `clone()`, or string/array literals (`"abc"`, `int[] a = {1,2}` internally create objects without explicit `new`). But for interview purposes, `new` is the standard/expected way.
- **Q: Can we have multiple objects of one class?** A: Yes, unlimited, each independent with its own heap memory.
- **Q: Where are objects stored?** A: On the heap.
- **Q: Where are reference variables stored?** A: On the stack, if they are local variables (instance-variable references live inside the containing object on the heap).
- **Q: What happens when an object becomes unreachable?** A: It becomes eligible for garbage collection; the GC reclaims its memory at some future point.

**⚠️ Common mistake:** Confusing "object" with "reference." Saying `s1 = null` "deletes the object" is wrong — it just removes *this* reference; the object is deleted only when GC runs and *no* reference remains.


---

## 3. The Four Pillars of OOP ⭐🔥

| Pillar | Simple idea | Java mechanism |
|---|---|---|
| **Encapsulation** | Hide internal data, expose controlled access | `private` fields + public getters/setters |
| **Inheritance** | Reuse code by building on existing classes | `extends` |
| **Polymorphism** | One interface, many forms | Overloading (compile-time), Overriding (runtime) |
| **Abstraction** | Show *what* an object does, hide *how* | `abstract` classes, `interface` |

Full deep-dive for each pillar follows below.

---

## 4. Encapsulation 🟢🔥⭐

**Simple explanation:** Wrapping data and the code that manipulates it into a single unit (a class), and hiding the data from direct outside access — like a capsule.

**Technical definition:** Encapsulation is the mechanism of restricting direct access to an object's fields (usually via `private`) and exposing controlled access through public methods (getters/setters).

**Why it exists:** Without it, any external code can set a field to an invalid value (e.g., negative balance). Encapsulation lets the class **validate** every change.

**When used:** Always, for any field that shouldn't be freely modified from outside — i.e., essentially all fields by default.

**Data hiding vs Encapsulation:** Data hiding is the *goal* (protect internal state); encapsulation is the *technique* (bundling + private fields + accessors) that achieves it. They're closely related but not identical — encapsulation is broader (it's about bundling data+behavior); data hiding specifically means restricting visibility.

**Bad (no encapsulation):**
```java
class BankAccount {
    public double balance;
}
```
Anyone can do `account.balance = -5000;` — no validation possible.

**Good (encapsulated):**
```java
class BankAccount {
    private double balance;

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    public double getBalance() {
        return balance;
    }
}
```
**Explanation:** `balance` is `private`, so it can't be touched directly from outside the class. `deposit()` validates `amount > 0` before changing state. `getBalance()` gives read-only access. This is strictly safer.

**Validation inside setters**
```java
class Employee {
    private int age;
    public void setAge(int age) {
        if (age > 0 && age < 100) this.age = age;
        else throw new IllegalArgumentException("Invalid age");
    }
    public int getAge() { return age; }
}
```

**Immutable objects (preview):** The strictest form of encapsulation — no setters at all, fields set once in the constructor and never changed (full section later).

**Encapsulation vs Abstraction (⚠️ classic interview trap):**

| Encapsulation | Abstraction |
|---|---|
| **How** data is protected (implementation-level) | **What** is shown to the user (design-level) |
| Achieved via `private` + getters/setters | Achieved via `abstract class` / `interface` |
| Focuses on data hiding | Focuses on hiding complexity/implementation details |
| Example: making `balance` private | Example: exposing only `withdraw()`, hiding the internal logic of how it's calculated |

**🔥 Interview Q&A**
- **Q: Why make fields private?** A: To control how they're read/modified, enabling validation and preventing accidental corruption of state from outside code.
- **Q: Is Java encapsulation only about `private`?** A: Mainly, but any access modifier that restricts visibility (`protected`, default) contributes to encapsulation — `private` is just the strictest.
- **⚠️ Trap: If a class has getters and setters for every field, is it still "encapsulated"?** A: Technically it compiles, but many argue it defeats the *purpose* of encapsulation if setters have no validation — it's just exposing the field indirectly. True encapsulation means controlled, validated access.

**Common mistakes:** making fields `public` for "convenience"; writing setters with no validation; returning mutable internal objects directly from getters (breaks encapsulation — should return a copy for collections/arrays).

---

## 5. Inheritance 🟢🔥⭐

**Simple explanation:** A class can acquire (reuse) the fields and methods of another class.

**Technical definition:** Inheritance is an OOP mechanism where a new class (**subclass/child/derived**) derives properties and behavior from an existing class (**superclass/parent/base**) using the `extends` keyword.

**Why:** Avoids rewriting common code; models real IS-A relationships (a `Dog` **is an** `Animal`).

**IS-A relationship:** Inheritance always represents "is-a." `Dog extends Animal` reads as "Dog is an Animal." If the relationship isn't naturally "is-a," don't use inheritance — use composition instead (see Section 21).

```text
   Animal
     |
     v
    Dog
```

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking");
    }
}
```
`Dog` automatically gets `eat()` for free, plus its own `bark()`. `new Dog().eat();` works even though `eat()` isn't written in `Dog`.

**Types of inheritance Java supports (via classes):**
- **Single** — one class extends one class (`B extends A`).
- **Multilevel** — a chain (`C extends B extends A`).
- **Hierarchical** — multiple classes extend the same parent (`B extends A`, `C extends A`).

**NOT supported via classes:** Multiple inheritance (`class C extends A, B` — invalid Java) and Hybrid (combination involving multiple).

**⚠️ Why Java doesn't support multiple inheritance through classes:** To avoid the **Diamond Problem** — if classes `B` and `C` both extend `A` and override a method differently, and `D extends B, C`, the compiler can't decide which version `D` should inherit. Java avoids this ambiguity entirely by disallowing multiple class inheritance.

**Multiple inheritance through interfaces:** Java *does* allow a class to `implement` multiple interfaces, because (traditionally) interfaces only declared method signatures with no conflicting implementation — the implementing class is forced to provide its own single implementation, so there's no ambiguity. (Since Java 8, interfaces can have `default` methods, which reintroduces a milder diamond problem — resolved by requiring the implementing class to explicitly override the conflicting method.)

**`super` keyword in inheritance (preview):** used to access the parent's fields, methods, or constructor.

**Constructor behavior during inheritance**
```java
class A {
    A() { System.out.println("A"); }
}
class B extends A {
    B() { System.out.println("B"); }
}
```
```java
B obj = new B();
```
**Output:**
```text
A
B
```
**Why:** Every subclass constructor implicitly calls `super()` (the parent's no-arg constructor) as its **first statement**, even if you don't write it. So the parent is always fully constructed *before* the child's constructor body runs. This is the constructor execution order: top of hierarchy first, downward.

**Method inheritance:** Non-private, non-static methods of the parent become available on the child (unless overridden).

**Variable inheritance:** Fields are inherited too, but fields are **not polymorphic** — they're resolved by the **reference type**, not the object type (see Dynamic Method Dispatch section for why this matters).

**Access modifiers with inheritance:** `private` members are NOT inherited (not accessible directly in subclass, though they still exist in memory and can be accessed indirectly through inherited public/protected methods of the parent). `protected` and `public` are inherited normally. Default (package-private) is inherited only if subclass is in the same package.

**🔥 Interview Q&A**
- **Q: What is inheritance?** A: A mechanism where one class acquires the fields/methods of another using `extends`, enabling code reuse and IS-A modeling.
- **Q: Does Java support multiple inheritance?** A: Not through classes (to avoid the diamond problem), but yes through interfaces (multiple inheritance of *type*).
- **⚠️ Q: Are private members inherited?** A: They exist in the subclass object's memory layout but are not directly accessible in the subclass — so practically, "no, not accessible," even though technically present.
- **Q: Can a constructor be inherited?** A: No — constructors are never inherited. Each class must define its own (or get the default one), though `super()` lets a child *invoke* the parent's constructor.

**Common mistakes:** Using inheritance for code reuse when the relationship isn't truly IS-A (should use composition); forgetting that `super()` is called automatically and causing confusion about initialization order; assuming private fields are inherited and trying to access them directly in a subclass.


---

## 6. Polymorphism 🟢🔥⭐

**Simple explanation:** "Poly" = many, "morph" = forms. One method name/reference behaves differently depending on context.

**Two kinds in Java:**
1. **Compile-time (static) polymorphism** — Method Overloading. Resolved by the compiler based on method signature.
2. **Runtime (dynamic) polymorphism** — Method Overriding. Resolved by the JVM based on the actual object type at runtime.

### 6.1 Compile-time Polymorphism — Method Overloading

**Definition:** Two or more methods in the **same class** (or between parent/child) share the same name but differ in **parameter list** (number, type, or order of parameters).

**Rules:**
- Method name must be the same.
- Parameter list MUST differ (type, number, or order).
- **Return type alone cannot overload a method** — `int add(int,int)` and `double add(int,int)` in the same class is a **compile error** (ambiguous, not overloading).
- Access modifiers can differ freely.
- Can throw different exceptions.

```java
void add(int a, int b) { }
void add(double a, double b) { }
void add(int a, int b, int c) { }
```
All three are valid overloads — different parameter lists.

**Type promotion:** If an exact match isn't found, Java automatically widens the argument type (e.g., `int` → `long` → `float` → `double`) to find a matching overload.
```java
void show(long x) { System.out.println("long"); }
show(5); // int 5 is promoted to long → prints "long"
```

**Ambiguous calls:** If two overloads are equally "close" after promotion/autoboxing, the compiler throws an **ambiguous method call error**.
```java
void test(int a, long b) { }
void test(long a, int b) { }
test(5, 5); // ERROR: ambiguous — both need one promotion, compiler can't choose
```

**Varargs and overloading:** Varargs (`int... nums`) has the **lowest priority** — Java prefers an exact match, then a widened match, then a varargs match.
```java
void show(int a, int b) { }
void show(int... a) { }
show(1, 2); // calls the two-int version, NOT varargs
```

### 6.2 Runtime Polymorphism — Method Overriding

**Definition:** A subclass provides its own implementation of a method that is already defined (with the same signature) in its superclass. The version that runs is decided at **runtime**, based on the actual object type — not the reference type.

**Rules for valid overriding:**
- Same method name, same parameters, same (or covariant) return type.
- Cannot reduce visibility (parent `protected` → child `private` is illegal).
- Cannot throw new/broader **checked** exceptions than the parent method.
- Method must not be `static`, `final`, or `private` in the parent (those can't be overridden).

**⭐ The classic example:**
```java
class Animal {
    void sound() { System.out.println("Some sound"); }
}
class Dog extends Animal {
    @Override
    void sound() { System.out.println("Bark"); }
}
```
```java
Animal a = new Dog();
a.sound();
```
**Output:** `Bark`

**Why:** The **reference type** (`Animal`) only decides what methods are *visible/callable* at compile time. The **actual object type** (`Dog`, created with `new Dog()`) decides *which version actually runs* at runtime — this is called **Dynamic Method Dispatch**. Since `sound()` is overridden, the JVM looks at the real object (`Dog`) and calls `Dog`'s version.

**Upcasting / Downcasting (preview — full section later):**
```java
Animal a = new Dog();   // Upcasting — implicit, always safe
Dog d = (Dog) a;         // Downcasting — explicit, can throw ClassCastException
```

**⚠️ Why does this fail?**
```java
Dog d = new Animal(); // COMPILE ERROR
```
Because an `Animal` is not necessarily a `Dog` — a generic `Animal` object doesn't have `Dog`-specific methods (like `bark()`). The compiler won't allow assigning a "less specific" object to a "more specific" reference without an explicit (and checked-at-runtime) cast.

**Tricky combinations (⭐ must know for interviews):**

| Member type | Is it polymorphic (dynamically dispatched)? |
|---|---|
| Overridden instance method | ✅ Yes — resolved by object type (runtime) |
| Overloaded method | ❌ No — resolved by reference type/argument types at compile time |
| `static` method | ❌ No — resolved by **reference type** at compile time (this is "method hiding," not overriding) |
| Instance variable / field | ❌ No — resolved by **reference type** at compile time (fields are never polymorphic) |
| `private` method | ❌ Not inherited/overridden at all — each class's private method is independent |
| `final` method | ❌ Cannot be overridden (compile error if attempted) |
| Constructor | ❌ Never polymorphic — constructors aren't inherited or overridden |

**Example — field vs method dispatch (⭐ classic trap):**
```java
class Parent {
    int x = 10;
    static void greet() { System.out.println("Parent static"); }
}
class Child extends Parent {
    int x = 20;
    static void greet() { System.out.println("Child static"); }
}
Parent p = new Child();
System.out.println(p.x);   // 10 — field access uses REFERENCE type
p.greet();                  // "Parent static" — static uses REFERENCE type
```
**Explanation:** Only **overridden instance methods** use the object's actual type. Fields and static methods always use the **compile-time reference type**.

**🔥 Interview Q&A**
- **Q: What is polymorphism?** A: The ability of the same method call to behave differently depending on the object (runtime) or the arguments passed (compile-time).
- **Q: Difference between overloading and overriding?** See full comparison table in Section 7.
- **⚠️ Q: Can we overload `main()`?** A: Yes, but the JVM only ever calls `public static void main(String[] args)` as the entry point — other overloads must be called explicitly from within.
- **Q: Can a static method be overridden?** A: No — it can only be **hidden** (redeclared with same signature in subclass); resolution is by reference type, not dynamic dispatch.

---

## 7. Method Overloading vs Method Overriding 🔥⭐

| Feature | Overloading | Overriding |
|---|---|---|
| Binding | Compile-time (static binding) | Runtime (dynamic binding) |
| Parameters | Must differ | Must be identical |
| Return type | Can differ freely | Must be same or **covariant** |
| Inheritance required? | No — can happen in same class | Yes — needs parent-child relationship |
| Access modifiers | Can differ freely | Cannot be more restrictive than parent's |
| Static methods | Can be overloaded | Cannot be overridden (only hidden) |
| Private methods | Can be overloaded | Cannot be overridden (not inherited) |
| Final methods | Can be overloaded | Cannot be overridden |
| Constructors | Can be "overloaded" (multiple constructors) | Cannot be overridden |
| Exceptions | No restriction | Cannot throw broader checked exceptions than parent |
| Resolved by | Number/type of arguments | Actual object type at runtime |

### 10 Tricky Overloading vs Overriding Examples

1. **Return-type-only difference (same class):**
```java
int calc(int a){ return a; }
double calc(int a){ return a; } // COMPILE ERROR — duplicate method
```
2. **Covariant return type (valid overriding):**
```java
class Animal { Animal reproduce(){ return new Animal(); } }
class Dog extends Animal { @Override Dog reproduce(){ return new Dog(); } } // OK — Dog IS-A Animal
```
3. **Overriding with narrower access — illegal:**
```java
class A { protected void show(){} }
class B extends A { private void show(){} } // COMPILE ERROR
```
4. **Overriding with wider access — legal:**
```java
class A { protected void show(){} }
class B extends A { public void show(){} } // OK
```
5. **Overloading via autoboxing ambiguity:**
```java
void test(Integer a) {}
void test(int a) {}
test(5); // calls test(int) — exact match wins over autoboxing
```
6. **"Overriding" a static method — actually hiding:**
```java
class A { static void hi(){ System.out.println("A"); } }
class B extends A { static void hi(){ System.out.println("B"); } }
A obj = new B();
obj.hi(); // prints "A" — resolved by reference type, not object type
```
7. **Overloading with varargs vs fixed args:**
```java
void print(String s) {}
void print(String... s) {}
print("hi"); // calls fixed-arg version — exact match preferred
```
8. **Checked exception widening — illegal override:**
```java
class A { void read() throws IOException {} }
class B extends A { void read() throws Exception {} } // COMPILE ERROR — broader checked exception
```
9. **Overriding + calling parent version:**
```java
class A { void greet(){ System.out.println("A greet"); } }
class B extends A {
    @Override void greet(){ super.greet(); System.out.println("B greet"); }
}
// new B().greet() prints "A greet" then "B greet"
```
10. **Overloading constructors ≠ overriding constructors:**
```java
class Box {
    Box(){ }
    Box(int size){ } // this is constructor OVERLOADING, valid.
}
// Constructors can NEVER be "overridden" in a subclass — only new ones defined/chained via super().
```


---

## 8. Abstraction 🟢🔥⭐

**Simple explanation:** Showing only the essential features of an object and hiding the internal implementation details. Like driving a car — you use the steering wheel and pedals without knowing the engine's internal combustion logic.

**Technical definition:** Abstraction is the process of hiding implementation complexity and exposing only a minimal, relevant interface to the outside world. In Java, achieved through `abstract` classes and `interface`s.

**Why:** Reduces complexity for the user of a class; lets you define a common contract while allowing different implementations; supports designing around "what" before "how."

**Abstract classes**
```java
abstract class Animal {
    abstract void sound();       // abstract method — no body, must be overridden

    void sleep() {                // concrete method — has a body, can be reused as-is
        System.out.println("Sleeping");
    }
}
```
- `abstract void sound();` has NO body — it's a contract that every concrete subclass MUST implement.
- `sleep()` has a body — subclasses can use it directly or override it.
- A class with even **one** abstract method must itself be declared `abstract`.

**Rules & FAQs:**
- **Can we instantiate an abstract class?** ❌ No — `new Animal()` is a compile error, because it may have unimplemented (abstract) methods; there'd be no valid behavior to run.
- **Why can't we instantiate it?** Because it's incomplete by design — it exists to be extended, not used directly.
- **Can abstract classes have constructors?** ✅ Yes — used to initialize common fields; called via `super()` when a subclass object is created (the abstract class itself is never instantiated directly, but its constructor still runs as part of building the subclass object).
- **Can abstract classes have static methods?** ✅ Yes, completely normal.
- **Can abstract classes have final methods?** ✅ Yes — a final method just can't be overridden by subclasses, that's independent of the class being abstract.
- **Can abstract classes have instance variables (state)?** ✅ Yes — this is a key difference from interfaces (traditionally).
- **Can an abstract class have zero abstract methods?** ✅ Yes — you can mark a class `abstract` purely to prevent direct instantiation, even with all concrete methods.

**🔥 Interview Q&A**
- **Q: What is abstraction?** A: Hiding implementation details and exposing only essential behavior through a well-defined interface.
- **Q: Abstract method + private together — allowed?** ❌ No — `private abstract void x();` is a compile error, since `private` methods can't be overridden, contradicting the purpose of an abstract method.
- **Q: Abstract + final together on a class?** ❌ No — contradictory: `abstract` means "must be extended," `final` means "cannot be extended."
- **Q: Abstract + static on a method?** ❌ No — `static` methods belong to the class and can't be overridden, but abstract methods MUST be overridden — contradiction.

---

## 9. Interfaces 🟢🔥⭐

**Simple explanation:** A pure contract — a list of things a class *promises* to be able to do, without saying how.

**Why:** Enables **multiple inheritance of type** in Java (a class can implement many interfaces), and allows totally unrelated classes to share a common capability (e.g., both `Duck` and `Airplane` can `implement Flyable`).

```java
interface Flyable {
    void fly();
}
interface Swimmable {
    void swim();
}
class Duck implements Flyable, Swimmable {
    public void fly() { System.out.println("Flying"); }
    public void swim() { System.out.println("Swimming"); }
}
```
**Why this allows "multiple inheritance":** `Duck` inherits the **type** `Flyable` AND the type `Swimmable` — it can be referenced as either (`Flyable f = new Duck();`). Since interface methods (pre-Java 8) had no body, there's no ambiguity about which implementation to use — `Duck` is forced to write exactly one implementation of each.

**Members of an interface:**
- **Variables:** implicitly `public static final` (constants) — must be initialized at declaration; cannot be changed later.
- **Abstract methods:** implicitly `public abstract` (pre-Java 8 default).
- **Default methods** (Java 8+): `default void x(){ ... }` — have a body, give the interface a default implementation that implementing classes can inherit as-is or override.
- **Static methods** (Java 8+): `static void x(){ ... }` — belong to the interface itself, called as `InterfaceName.x()`, not inherited by implementing classes.
- **Private methods** (Java 9+): helper methods for use *inside* default/static methods, not visible outside.

```java
interface Vehicle {
    int MAX_SPEED = 120;              // public static final implicitly
    void start();                      // public abstract implicitly
    default void honk() {              // default method
        System.out.println("Beep!");
    }
    static void info() {               // static method
        System.out.println("Vehicles must be registered.");
    }
}
```

**`extends` vs `implements`:**
- A class uses `implements` to fulfill an interface's contract.
- An interface uses `extends` to inherit from another interface — and, unlike classes, **an interface can extend multiple interfaces**: `interface C extends A, B { }` — this is legal because there's no state/constructor conflict to resolve.

**Functional interfaces:** An interface with exactly **one** abstract method (default/static methods don't count). Enables lambda expressions.
```java
@FunctionalInterface
interface Calculator {
    int operate(int a, int b);
}
Calculator add = (a, b) -> a + b;
```
`@FunctionalInterface` is optional but recommended — the compiler enforces "exactly one abstract method" if present, catching accidental extra methods.

**🔥 Interview Q&A**
- **Q: Can an interface have a constructor?** ❌ No — interfaces can never be instantiated, so a constructor makes no sense.
- **Q: Can an interface have variables?** ✅ Yes, but they're implicitly `public static final` — effectively constants, not instance state.
- **Q: Can an interface extend multiple interfaces?** ✅ Yes.
- **Q: Can a class implement multiple interfaces?** ✅ Yes — this is exactly how Java achieves multiple inheritance of type.
- **⚠️ Q: What if two interfaces have conflicting `default` methods with the same signature?** A: The implementing class MUST override the method explicitly to resolve the ambiguity, otherwise it's a compile error.

---

## 10. Abstract Class vs Interface 🔥⭐ (VERY commonly asked)

| Aspect | Abstract Class | Interface |
|---|---|---|
| Purpose | Partial abstraction — share code + define contract | Full abstraction (traditionally) — pure contract |
| Methods | Can have abstract AND concrete methods | Abstract methods + default/static (Java 8+) |
| Variables | Any type — instance, static, final, non-final | Only `public static final` (constants) |
| Constructors | ✅ Yes | ❌ No |
| Multiple inheritance | A class can extend only ONE abstract class | A class can implement MANY interfaces |
| Access modifiers on methods | Any (`public`, `protected`, etc.) | `public` by default (abstract methods); `default`/`static`/`private` allowed since Java 8/9 |
| State | Can hold and manage state (instance fields) | Cannot hold instance state |
| Performance | Slightly faster method dispatch historically (less relevant with modern JVMs) | Negligible difference in modern JVMs |
| When to use | When classes share a common base + some common code, and there's a clear IS-A hierarchy | When unrelated classes need to share a capability/contract (loose coupling) |
| Real-world example | `abstract class Employee` with common `id`, `name`, `calculateSalary()` shared logic | `interface Comparable`, `interface Runnable` — capability contracts |

**🔥 Interview Q&A**
- **Q: When would you choose an abstract class?** A: When subclasses share common state and some common implementation, and there's a genuine IS-A hierarchy (e.g., `Employee` → `Manager`, `Developer`).
- **Q: When would you choose an interface?** A: When you want to define a capability that unrelated classes can share, or you need multiple inheritance of type (e.g., `Serializable`, `Comparable`).
- **Q: Can an interface have implemented methods?** ✅ Yes, since Java 8, via `default` and `static` methods.
- **Q: Can an abstract class implement an interface?** ✅ Yes, and it doesn't have to implement all the interface's methods — it can leave some abstract for its own subclasses to implement.
- **Q: Can an interface extend another interface?** ✅ Yes.
- **Q: Can an interface extend multiple interfaces?** ✅ Yes.
- **Q: Can an abstract class implement multiple interfaces?** ✅ Yes — a class (abstract or not) can implement any number of interfaces, even though it can extend only one class.


---

## 11. Constructors 🟢🔥

**What is a constructor?** A special block that runs when an object is created with `new`, used to initialize the object's state. Same name as the class, **no return type** (not even `void`).

**Default constructor:** If you write NO constructor at all, Java auto-generates a no-argument constructor that does nothing but call `super()`.

**No-argument vs Parameterized:**
```java
class Student {
    String name;
    Student() { name = "Unknown"; }              // no-arg constructor
    Student(String name) { this.name = name; }    // parameterized constructor
}
```

**Constructor overloading:** Multiple constructors with different parameter lists (same rules as method overloading).

**Constructor chaining:** Calling one constructor from another.
- `this(...)` — calls another constructor **in the same class**. Must be the **first statement**.
- `super(...)` — calls a constructor **in the parent class**. Must be the **first statement**. If you don't write it, Java inserts `super()` (no-arg) automatically.

```java
class Student {
    String name; int age;
    Student() { this("Unknown", 0); }             // chains to parameterized constructor
    Student(String name, int age) { this.name = name; this.age = age; }
}
```

**Constructor execution order (inheritance):**
```java
class A { A(){ System.out.println("A"); } }
class B extends A { B(){ System.out.println("B"); } }
```
`new B()` → prints `A` then `B` — parent constructor ALWAYS runs first (see Section 5 for full explanation).

**Private constructors:** Prevent instantiation from outside the class — used in Singleton pattern and utility classes.
```java
class MathUtils {
    private MathUtils() { } // cannot do `new MathUtils()` from outside
    static int square(int x) { return x * x; }
}
```

**Copy constructor (Java has no built-in one like C++; you write it manually):**
```java
class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
    Point(Point other) { this.x = other.x; this.y = other.y; } // copy constructor
}
```

**Constructor vs Method**

| Constructor | Method |
|---|---|
| Same name as class | Any name |
| No return type | Must have a return type (or `void`) |
| Called automatically on `new` | Called explicitly |
| Cannot be inherited | Can be inherited |
| Cannot be `abstract`, `static`, `final` | Can be |
| Used to initialize object state | Used to define behavior |

**⚠️ Traps:**
- Constructors are NEVER inherited, NEVER overridden, but CAN be overloaded.
- If a class defines ANY constructor, Java does **not** provide the default no-arg one anymore — `new ClassName()` will fail to compile unless you also define a no-arg constructor.
- If parent has no no-arg constructor and child doesn't explicitly call `super(args)`, compilation fails (since Java auto-inserts `super()` with no args).

---

## 12. `this` Keyword 🟢

| Use | Example |
|---|---|
| Refer to current object's field (resolve shadowing) | `this.name = name;` |
| Call current object's method | `this.display();` |
| Call another constructor in same class | `this(0, 0);` |
| Pass current object as argument | `someMethod(this);` |
| Return current object (method chaining) | `return this;` |

```java
class Point {
    int x, y;
    Point(int x, int y) {
        this.x = x;   // "this.x" = field, "x" = parameter — resolves the naming clash
        this.y = y;
    }
    Point setX(int x) { this.x = x; return this; } // enables chaining: p.setX(5).setY(10)
}
```
**Why `this` is essential here:** The parameter `x` "shadows" the field `x` inside the constructor. Without `this.x`, writing `x = x;` would just assign the parameter to itself — the field would stay uninitialized (0).

---

## 13. `super` Keyword 🟢

| Use | Example |
|---|---|
| Access parent's field (when shadowed) | `super.name` |
| Call parent's method (when overridden) | `super.display();` |
| Call parent's constructor | `super(args);` |

```java
class Animal {
    String type = "Generic Animal";
    void sound() { System.out.println("Some sound"); }
}
class Dog extends Animal {
    String type = "Dog";
    void sound() {
        super.sound();                 // calls Animal's sound()
        System.out.println("Bark");
    }
    void printTypes() {
        System.out.println(type);        // "Dog" — child's own field
        System.out.println(super.type);   // "Generic Animal" — parent's field
    }
}
```
**⚠️ Tricky point:** Fields are NOT polymorphic (Section 6), so both `type` fields co-exist in memory — `super.type` explicitly reaches the parent's copy, which would otherwise be hidden (shadowed) by the child's own `type`.

---

## 14. Access Modifiers 🟢🔥

| Modifier | Same class | Same package | Subclass (different package) | Different package (non-subclass) |
|---|---|---|---|---|
| `public` | ✅ | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| *default* (no modifier) | ✅ | ✅ | ❌ | ❌ |
| `private` | ✅ | ❌ | ❌ | ❌ |

**⚠️ Classic `protected` trap:** A `protected` member IS accessible in a subclass located in a *different* package — but ONLY through a reference of the subclass's own type (or further subclass), NOT through a reference of the parent's type or an unrelated instance.
```java
// package p1
class Parent { protected int x = 10; }

// package p2
class Child extends Parent {
    void test(Parent p, Child c) {
        System.out.println(c.x);  // OK — accessing via Child (subclass) reference
        // System.out.println(p.x); // ERROR — cannot access via Parent reference from outside package
    }
}
```

**🔥 Interview Q&A**
- **Q: Can a top-level class be `private` or `protected`?** ❌ No — top-level classes can only be `public` or default (package-private). Only *nested* classes can be `private`/`protected`.
- **Q: What's the most restrictive/least restrictive modifier?** A: `private` is most restrictive, `public` is least.

---

## 15. `static` Keyword 🟢🔥

**Static variables:** Belong to the **class**, not any single object — shared across all instances. Only ONE copy exists, regardless of how many objects are created.

```java
class Counter {
    static int count = 0;
    Counter() { count++; }
}
new Counter(); new Counter(); new Counter();
System.out.println(Counter.count); // 3
```
**Explanation:** Every `new Counter()` call increments the SAME shared `count` — it's not per-object, it's per-class. `count` lives in the method area (conceptually class-level memory), created once when the class is loaded.

**Static methods:** Belong to the class, callable without creating an object (`ClassName.method()`). Cannot use `this` (no current object exists when called via the class), and cannot directly access instance (non-static) variables/methods — because there's no guarantee *which* object's data to use (or if any object exists at all).

**Static blocks:** Run once, when the class is first loaded — used for static initialization logic that's more complex than a single expression.
```java
class Config {
    static int value;
    static {
        value = 42; // runs once, at class-load time
        System.out.println("Static block executed");
    }
}
```

**Static nested classes:** A `static` class defined inside another class — doesn't need an instance of the outer class to exist.

**Why static methods can't access instance variables directly:** Because a static method can be called (`ClassName.method()`) even when zero objects of that class exist — there'd be no instance data to refer to.

**Static method hiding (not overriding):** covered in Section 6 — resolved by reference type at compile time, unlike instance method overriding.

**Static vs Instance summary**

| Static | Instance |
|---|---|
| One copy per class | One copy per object |
| Accessed via `ClassName.member` (or object, but not recommended) | Accessed via object reference |
| Loaded at class-load time | Created at object-creation time |
| Cannot use `this`/`super` | Can use `this`/`super` |

---

## 16. `final` Keyword 🟢🔥⚠️

| Applied to | Meaning |
|---|---|
| `final` variable | Value/reference cannot be reassigned after initialization |
| `final` method | Cannot be overridden by a subclass |
| `final` class | Cannot be extended/subclassed (e.g., `String`, `Integer` are final) |

**⭐ Very important trap — `final` reference vs immutable object:**
```java
final Student s = new Student();
s.name = "John";     // ✅ ALLOWED — we're modifying the OBJECT's internal state, not the reference
s = new Student();    // ❌ NOT ALLOWED — reassigning the reference itself
```
**Why:** `final` on a reference variable means the **variable** (the address it points to) can't change — it says nothing about whether the object it points to is mutable. `final` ≠ immutable. To make the *object* itself immutable, you need `final` fields inside the class with no setters (see Section 19).

**`final` vs `finally` vs `finalize` (⚠️ classic trap — three unrelated concepts with similar names):**

| `final` | `finally` | `finalize()` |
|---|---|---|
| Keyword/modifier for variables, methods, classes | Block that always runs after try/catch, used for cleanup | A method from `Object` class, historically called by GC before reclaiming an object — **deprecated since Java 9**, unreliable, should not be relied on |

**🔥 Interview Q&A**
- **Q: Can a final class be inherited?** ❌ No.
- **Q: Can a final method be overridden?** ❌ No.
- **Q: Can abstract and final be used together on a class?** ❌ No — contradictory (one says "must extend," the other says "cannot extend").
- **Q: Can a final variable be a reference to a mutable object?** ✅ Yes — see trap above.


---

## 17. The `Object` Class 🟡

Every Java class implicitly extends `java.lang.Object` (directly or indirectly) — it's the root of the class hierarchy. Key methods:

| Method | Purpose |
|---|---|
| `toString()` | Returns a string representation; default is `ClassName@hashCodeHex`. Override it for meaningful output. |
| `equals(Object o)` | Logical equality check; default compares references (`==`). Override for value-based equality. |
| `hashCode()` | Returns an integer hash used by hash-based collections (`HashMap`, `HashSet`). Must be overridden consistently with `equals()`. |
| `getClass()` | Returns the runtime `Class` object — used for reflection. |
| `clone()` | Creates a copy of the object (requires implementing `Cloneable`) — shallow copy by default. |
| `finalize()` | Historically called before GC reclaims an object; **deprecated** — don't rely on it. |
| `wait()`/`notify()`/`notifyAll()` | Used for thread synchronization (inter-thread communication), not core OOP but worth knowing they live in `Object`. |

**Why every class inherits from `Object`:** Java guarantees baseline behavior (like `toString()`, `equals()`) for ANY object so generic code (collections, logging, debugging) can treat any object uniformly.

```java
class Student {
    String name;
    Student(String name) { this.name = name; }
    @Override
    public String toString() { return "Student: " + name; }
}
System.out.println(new Student("Asha")); // prints "Student: Asha" instead of Student@1b6d3586
```

---

## 18. `==` vs `.equals()` 🔥⭐

**`==`** compares:
- For primitives: actual **values**.
- For objects/references: **memory addresses** (are both references pointing to the exact same object?).

**`.equals()`** compares **content/logical equality** — but only if the class overrides it meaningfully (default `Object.equals()` is just `==`).

```java
String a = "hello";
String b = "hello";
String c = new String("hello");
String d = new String("hello");
```

| Expression | Result | Why |
|---|---|---|
| `a == b` | `true` | Both refer to the SAME object in the **String pool** — Java reuses string literals |
| `a == c` | `false` | `c` was created with `new`, forcing a **new object on the heap**, separate from the pool |
| `c == d` | `false` | Two separate `new String()` calls → two separate heap objects |
| `a.equals(c)` | `true` | `String` overrides `.equals()` to compare **character content**, not memory address |
| `c.equals(d)` | `true` | Same reasoning — content is identical |

**String pool:** Java maintains a special memory area where string **literals** are cached and reused. `"hello"` written twice in code reuses the same object; `new String("hello")` explicitly bypasses the pool and creates a fresh object.

**`equals()` / `hashCode()` contract (⭐ must know):**
- If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` **must** also be true.
- The reverse is NOT required — equal hash codes don't guarantee `.equals()` is true (hash collisions are allowed).
- **Why it matters:** `HashMap`/`HashSet` use `hashCode()` to find the right "bucket," then `equals()` to confirm an exact match. If you override `equals()` but not `hashCode()`, objects that are "equal" might end up in different buckets — breaking collection lookups.

```java
class Point {
    int x, y;
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Point)) return false;
        Point p = (Point) o;
        return x == p.x && y == p.y;
    }
    @Override
    public int hashCode() { return Objects.hash(x, y); }
}
```

**🔥 Interview Q&A**
- **Q: Difference between `==` and `.equals()`?** A: `==` checks reference/value equality; `.equals()` checks logical/content equality (when overridden).
- **⚠️ Q: If I override `equals()` but not `hashCode()`, what breaks?** A: `HashMap`/`HashSet` behavior — two "equal" objects might be treated as different because they land in different hash buckets.

---

## 19. Immutability 🟡🔥

**What is immutable?** An object whose state **cannot change** after construction. `String` is the classic Java example — every "modifying" operation (`concat`, `substring`, etc.) actually returns a **new** `String` object.

**Why `String` is immutable:** Security (safe to share across code, e.g., as `HashMap` keys, class loader names), thread-safety (no synchronization needed since state never changes), string pool caching becomes safe (multiple references can safely share one object), and hashcode can be cached once and reused.

**How to build an immutable class:**
1. Declare the class `final` (prevents subclasses from adding mutable behavior/breaking invariants).
2. Make all fields `private final`.
3. Initialize all fields via the constructor only.
4. Provide NO setters — only getters.
5. For mutable field types (e.g., `Date`, arrays, `List`), do **defensive copying** — return a copy from the getter, and store a copy (not the original reference) in the constructor, so external code can't mutate internal state via a shared reference.

```java
final class ImmutablePoint {
    private final int x;
    private final int y;

    public ImmutablePoint(int x, int y) {
        this.x = x;
        this.y = y;
    }
    public int getX() { return x; }
    public int getY() { return y; }
    // No setters — object can never change after construction
}
```

**Defensive copying example (mutable field):**
```java
final class Team {
    private final List<String> members;
    public Team(List<String> members) {
        this.members = new ArrayList<>(members); // copy IN
    }
    public List<String> getMembers() {
        return new ArrayList<>(members);           // copy OUT
    }
}
```
Without defensive copying, external code could hold a reference to the internal list and mutate it directly, breaking immutability.

---

## 20. Association, Aggregation, Composition 🟡🔥

**Association:** A general relationship where one class uses/references another, with independent lifecycles (e.g., `Teacher` and `Student` — related, but neither owns the other).

**Aggregation (weak HAS-A):** One class contains another, but the contained object can exist independently (e.g., `Department` HAS-A `Employee` — if the department is dissolved, employees still exist).
```java
class Department {
    List<Employee> employees; // Employee objects can outlive the Department
}
```

**Composition (strong HAS-A):** One class owns another, and the contained object's lifecycle is tied to the container — it cannot meaningfully exist without it (e.g., `Car` HAS-A `Engine` — the engine is created and destroyed with the car; a `House` HAS-A `Room`).
```java
class Engine { }
class Car {
    private final Engine engine = new Engine(); // Engine created inside Car — dies with the Car
}
```

**IS-A vs HAS-A:**
```text
Dog IS-A Animal        → Inheritance
Car HAS-A Engine        → Composition
```

**Composition vs Inheritance (⭐ design-level trap):**

| Inheritance (IS-A) | Composition (HAS-A) |
|---|---|
| Tight coupling — subclass depends on parent's implementation | Loose coupling — object just uses another via a reference |
| "White-box" reuse — internals exposed to subclass | "Black-box" reuse — internals hidden behind an interface |
| Changing the parent can break subclasses | Changing the contained class rarely breaks the container |
| Use when relationship is genuinely IS-A | Use when relationship is genuinely HAS-A |

**Famous design principle:** *"Favor composition over inheritance"* — because composition is more flexible and doesn't create rigid hierarchies.

---

## 21. Coupling and Cohesion 🟡

**Coupling** = how much one class depends on another's internal details.
- **Tight coupling** ⚠️ — classes are heavily interdependent; a change in one forces changes in the other. Example: a class directly instantiating a concrete dependency (`new MySQLDatabase()` hardcoded inside).
- **Loose coupling** ✅ — classes interact through abstractions (interfaces), so implementations can be swapped freely.
```java
interface Database { void save(String data); }
class MySQLDatabase implements Database { public void save(String data) { /* ... */ } }
class Service {
    private Database db; // depends on the INTERFACE, not a concrete class — loose coupling
    Service(Database db) { this.db = db; }
}
```

**Cohesion** = how focused/related a single class's responsibilities are.
- **High cohesion** ✅ — a class does ONE well-defined job (e.g., `InvoiceCalculator` only calculates invoices).
- **Low cohesion** ⚠️ — a class does many unrelated things (e.g., a `Utils` God-class handling emails, math, and file I/O).

**Why interfaces help loose coupling:** Code depends on the *contract* (interface), not a specific implementation — so implementations can change/be swapped without touching dependent code. This is the foundation of Dependency Injection.

---

## 22. Upcasting and Downcasting 🔥⚠️

```java
Animal a = new Dog();       // Upcasting — implicit, always safe
```
**Upcasting:** Treating a subclass object as its superclass type. Always safe and automatic because a `Dog` IS guaranteed to be an `Animal` — no information is "lost" from the compiler's perspective, just access is restricted to `Animal`'s members.

```java
Dog d = (Dog) a;             // Downcasting — explicit, may fail
```
**Downcasting:** Treating a superclass reference as a more specific subclass type. Must be **explicit** (cast syntax), because the compiler can't guarantee at compile time that the actual object really is a `Dog`.

**`ClassCastException` example:**
```java
Animal a = new Animal();
Dog d = (Dog) a; // COMPILES, but throws ClassCastException at RUNTIME
                   // because the actual object is an Animal, not a Dog
```

**Using `instanceof` to downcast safely:**
```java
if (a instanceof Dog) {
    Dog d = (Dog) a; // safe — we've confirmed the real type first
}
```
Java 16+ allows **pattern matching** for a shorter form: `if (a instanceof Dog d) { d.bark(); }`.

---

## 23. Dynamic Method Dispatch 🔥⭐

**Definition:** The mechanism by which a call to an **overridden** method is resolved at **runtime**, based on the actual object's type, rather than the reference's declared type.

```java
Parent p = new Child();
p.show();
```

| What's called | Resolved at | Basis |
|---|---|---|
| Overridden instance method | Runtime | Actual object type (`Child`) |
| Overloaded method | Compile-time | Argument types matched against reference's declared type |
| `static` method | Compile-time | Reference's declared type (`Parent`) |
| Field access | Compile-time | Reference's declared type (`Parent`) |
| `private` method | N/A — not inherited, no dispatch involved | Each class's own private method is self-contained |
| `final` method | Compile-time (can't be overridden anyway) | No dispatch ambiguity possible |

**Why this matters in interviews:** This is THE most common "predict the output" trap category — always ask: *"Is this member an overridden instance method?"* If yes → runtime/object type. If no (field, static, private) → compile-time/reference type.


---

## 24. INTERVIEW TRAPS YOU MUST KNOW ⚠️⭐🔥

For each: **Answer → Explanation → Follow-up**

1. **Can constructors be inherited?** ❌ No. Explanation: constructors are tied to the exact class they're declared in; subclasses get their own (default or written) constructors, only chained via `super()`. *Follow-up: "So how does a subclass 'reuse' a parent constructor?" → via `super(args)`.*

2. **Can constructors be overridden?** ❌ No — overriding requires inheritance of the method signature; constructors aren't inherited at all, so there's nothing to override.

3. **Can constructors be overloaded?** ✅ Yes — multiple constructors, different parameter lists, same rules as method overloading.

4. **Can static methods be overridden?** ❌ No — only *hidden*. Resolved by reference type, not dynamic dispatch. *Follow-up: "What happens if you try `@Override` on a static method that matches a parent static method?"* → It compiles (hiding is allowed) but `@Override` is technically misleading since it isn't true overriding; some IDEs will warn.

5. **Can private methods be overridden?** ❌ No — private methods aren't inherited/visible to subclasses at all; a "matching" method in the subclass is a completely independent method.

6. **Can final methods be overridden?** ❌ No — compile error if attempted.

7. **Can abstract classes have constructors?** ✅ Yes — run via `super()` when a subclass object is instantiated.

8. **Can abstract classes have static methods?** ✅ Yes.

9. **Can interfaces have constructors?** ❌ No — interfaces can't be instantiated.

10. **Can interfaces have variables?** ✅ Yes, but always implicitly `public static final`.

11. **Can an interface have private methods?** ✅ Yes, since Java 9 — only for internal reuse within default/static methods.

12. **Can an interface have static methods?** ✅ Yes, since Java 8 — called via `InterfaceName.method()`, not inherited by implementers.

13. **Can an interface extend multiple interfaces?** ✅ Yes.

14. **Can a class extend multiple classes?** ❌ No — Java disallows multiple class inheritance to avoid the diamond problem.

15. **Why doesn't Java support multiple inheritance with classes?** To avoid ambiguity (the "diamond problem") when two parent classes have conflicting method implementations.

16. **Can we override a method with a more restrictive access modifier?** ❌ No — e.g., `public` in parent cannot become `private` in child (would violate the "IS-A" substitutability principle — Liskov Substitution).

17. **Can an overridden method throw broader checked exceptions?** ❌ No — it can throw the same, narrower, or no checked exceptions, but not broader ones. (Unchecked/runtime exceptions have no such restriction.)

18. **Can return type change while overriding?** Only via a **covariant return type** — the overriding method's return type must be the same type or a subtype of the original.

19. **What is covariant return type?** When an overriding method returns a subtype of the return type declared in the parent method (e.g., parent returns `Animal`, child override returns `Dog`).

20. **Can a final class be inherited?** ❌ No.

21. **Can a final object be modified?** It depends — `final` on a reference prevents *reassignment*, not mutation of the object's internal fields (unless the object is also designed to be immutable).

22. **Difference between `final`, `finally`, `finalize`?** See table in Section 16 — three unrelated concepts.

23. **Can `abstract` and `final` be used together on a class?** ❌ No — logically contradictory.

24. **Can `static` and `abstract` be used together on a method?** ❌ No — contradictory (static can't be overridden, abstract must be).

25. **Can `private` and `abstract` be used together?** ❌ No — private methods can't be overridden, contradicting the point of an abstract method.

26. **Can `synchronized` methods be overridden?** ✅ Yes — `synchronized` is not part of the method signature; the overriding method can even drop or add `synchronized` independently.

27. **Can a subclass call a private parent constructor?** ❌ No — if the parent's ONLY constructor is `private`, subclasses (outside that class) cannot extend it at all (common in Singleton patterns to explicitly block subclassing).

28. **What happens if the parent constructor throws an exception?** The subclass constructor's implicit/explicit `super()` call propagates it — object construction fails entirely; if it's a checked exception, the subclass constructor must declare/handle it.

29. **What happens if a constructor calls an overridable (non-final, non-private) method?** ⚠️ Dangerous — if a subclass overrides that method, the overridden (subclass) version runs *during* the parent's construction phase, potentially before the subclass's own fields are initialized, leading to subtle bugs (fields appearing as `0`/`null` unexpectedly).

30. **What happens if a method is both overloaded and overridden across a hierarchy?** Each overload is treated independently — overriding rules apply to the exact matching signature only; a differently-signed method in the subclass is just a new overload, not an override.

31. **Can you overload the `main()` method?** ✅ Yes, but JVM only calls `public static void main(String[] args)` directly.

32. **Does Java support operator overloading?** ❌ No (except `+` for String concatenation, built into the language) — unlike C++, Java intentionally omits user-defined operator overloading for simplicity.

33. **Can an abstract method have a method body?** ❌ No — that would make it a concrete method by definition.

---

## 25. OUTPUT-BASED QUESTIONS (30) 🔥

### 🟢 Easy (1–10)

**Q1.**
```java
class A { void show(){ System.out.println("A"); } }
class B extends A { void show(){ System.out.println("B"); } }
public class Main { public static void main(String[] a){ new B().show(); } }
```
**Output:** `B` — direct call on a `B` object, no ambiguity.

**Q2.**
```java
class A { A(){ System.out.println("A constructor"); } }
class B extends A { B(){ System.out.println("B constructor"); } }
public class Main { public static void main(String[] a){ new B(); } }
```
**Output:**
```text
A constructor
B constructor
```
Parent constructor always runs first.

**Q3.**
```java
class Counter { static int c = 0; Counter(){ c++; } }
public class Main { public static void main(String[] a){
    new Counter(); new Counter();
    System.out.println(Counter.c);
} }
```
**Output:** `2` — static field shared across instances.

**Q4.**
```java
public class Main {
    static void greet(String s){ System.out.println("String: "+s); }
    static void greet(int i){ System.out.println("int: "+i); }
    public static void main(String[] a){ greet(5); }
}
```
**Output:** `int: 5` — exact type match wins.

**Q5.**
```java
class Animal { void sound(){ System.out.println("Some sound"); } }
class Dog extends Animal { void sound(){ System.out.println("Bark"); } }
public class Main { public static void main(String[] a){
    Animal an = new Dog();
    an.sound();
} }
```
**Output:** `Bark` — overridden instance method, resolved by object type.

**Q6.**
```java
public class Main {
    public static void main(String[] a){
        final int x = 10;
        System.out.println(x);
    }
}
```
**Output:** `10` — `final` local variable, simple initialization.

**Q7.**
```java
class Box { int size = 5; }
public class Main { public static void main(String[] a){
    Box b1 = new Box();
    Box b2 = b1;
    b2.size = 20;
    System.out.println(b1.size);
} }
```
**Output:** `20` — `b1` and `b2` point to the SAME object; changing via `b2` is visible via `b1`.

**Q8.**
```java
abstract class Shape { abstract void draw(); }
class Circle extends Shape { void draw(){ System.out.println("Circle"); } }
public class Main { public static void main(String[] a){
    Shape s = new Circle();
    s.draw();
} }
```
**Output:** `Circle`

**Q9.**
```java
interface Greet { default void hello(){ System.out.println("Hello"); } }
class English implements Greet { }
public class Main { public static void main(String[] a){
    new English().hello();
} }
```
**Output:** `Hello` — default method inherited as-is.

**Q10.**
```java
public class Main {
    public static void main(String[] a){
        String s1 = "abc";
        String s2 = "abc";
        System.out.println(s1 == s2);
    }
}
```
**Output:** `true` — both reference the same pooled string literal.

### 🟡 Medium (11–20)

**Q11.**
```java
class Parent {
    int x = 10;
    void show(){ System.out.println("Parent x=" + x); }
}
class Child extends Parent {
    int x = 20;
    void show(){ System.out.println("Child x=" + x); }
}
public class Main { public static void main(String[] a){
    Parent p = new Child();
    System.out.println(p.x);
    p.show();
} }
```
**Output:**
```text
10
Child x=20
```
Field access uses reference type (`Parent` → `10`); overridden method uses object type (`Child` → prints its own `x`, which is `20`).

**Q12.**
```java
class A {
    static void greet(){ System.out.println("A static"); }
}
class B extends A {
    static void greet(){ System.out.println("B static"); }
}
public class Main { public static void main(String[] a){
    A obj = new B();
    obj.greet();
} }
```
**Output:** `A static` — static methods resolved by reference type (hiding, not overriding).

**Q13.**
```java
class A {
    A(){ System.out.println("A no-arg"); }
    A(int x){ System.out.println("A(int)"); }
}
class B extends A {
    B(){ super(5); System.out.println("B no-arg"); }
}
public class Main { public static void main(String[] a){ new B(); } }
```
**Output:**
```text
A(int)
B no-arg
```
Explicit `super(5)` calls the parameterized parent constructor instead of the default.

**Q14.**
```java
class Test {
    void print(int a, long b){ System.out.println("int,long"); }
    void print(long a, int b){ System.out.println("long,int"); }
}
public class Main { public static void main(String[] a){
    new Test().print(1, 2);
} }
```
**Output:** Compile error — **ambiguous method call**, both need one promotion, equally valid.

**Q15.**
```java
class A {
    void show(){ System.out.println("A show"); }
}
class B extends A {
    void show(){ super.show(); System.out.println("B show"); }
}
public class Main { public static void main(String[] a){ new B().show(); } }
```
**Output:**
```text
A show
B show
```

**Q16.**
```java
public class Main {
    public static void main(String[] a){
        String s1 = new String("hi");
        String s2 = new String("hi");
        System.out.println(s1 == s2);
        System.out.println(s1.equals(s2));
    }
}
```
**Output:**
```text
false
true
```
`new String()` bypasses the pool, creating separate objects (`==` false); `.equals()` compares content (`true`).

**Q17.**
```java
abstract class Shape {
    Shape(){ System.out.println("Shape created"); }
}
class Circle extends Shape {
    Circle(){ System.out.println("Circle created"); }
}
public class Main { public static void main(String[] a){ new Circle(); } }
```
**Output:**
```text
Shape created
Circle created
```
Even though `Shape` is abstract and can't be instantiated directly, its constructor still runs as part of building a `Circle`.

**Q18.**
```java
class A {
    int val = 10;
    static int sVal = 100;
}
public class Main { public static void main(String[] a){
    A obj1 = new A();
    A obj2 = new A();
    obj1.sVal = 200;
    System.out.println(obj2.sVal);
} }
```
**Output:** `200` — static field is shared across all instances, even though accessed via `obj1`/`obj2`.

**Q19.**
```java
class Parent {
    protected void greet(){ System.out.println("Parent greet"); }
}
class Child extends Parent {
    public void greet(){ System.out.println("Child greet"); } // widened access — legal
}
public class Main { public static void main(String[] a){
    Parent p = new Child();
    p.greet();
} }
```
**Output:** `Child greet` — widening access during override is legal, and dispatch is still by object type.

**Q20.**
```java
class A {
    void print(){ System.out.println("A"); }
}
class B extends A {
    void print(){ System.out.println("B"); }
    void callParent(){ super.print(); }
}
public class Main { public static void main(String[] a){
    B b = new B();
    b.callParent();
    ((A) b).print();
} }
```
**Output:**
```text
A
B
```
`callParent()` explicitly invokes `super.print()` → `A`. Casting `b` to `(A)` does NOT change dispatch for overridden instance methods — `((A) b).print()` still calls `B`'s version, because the actual object is still a `B`.

### 🔴 Hard / Tricky (21–30)

**Q21.**
```java
class A {
    A(){ init(); }
    void init(){ System.out.println("A init"); }
}
class B extends A {
    int x = 5;
    void init(){ System.out.println("B init, x=" + x); }
}
public class Main { public static void main(String[] a){ new B(); } }
```
**Output:** `B init, x=0`
**Why:** `A`'s constructor calls `init()`, which is overridden — dynamic dispatch calls `B.init()`. But this happens BEFORE `B`'s own field initializers run (they run after `super()` completes), so `x` is still its default value `0` at that point — classic "calling overridable methods from constructors" trap (Trap #29).

**Q22.**
```java
class A {
    final void show(){ System.out.println("A show"); }
}
class B extends A {
    // void show(){ System.out.println("B show"); } // would be a COMPILE ERROR if uncommented
}
public class Main { public static void main(String[] a){ new B().show(); } }
```
**Output:** `A show` — `final` methods can't be overridden, so `B` simply inherits `A`'s version unchanged.

**Q23.**
```java
interface A { default void hi(){ System.out.println("A hi"); } }
interface B { default void hi(){ System.out.println("B hi"); } }
class C implements A, B {
    public void hi(){ A.super.hi(); System.out.println("C hi"); }
}
public class Main { public static void main(String[] a){ new C().hi(); } }
```
**Output:**
```text
A hi
C hi
```
Conflicting default methods force `C` to override `hi()` explicitly; `InterfaceName.super.method()` syntax lets it choose a specific parent interface's version.

**Q24.**
```java
class A {
    static { System.out.println("A static block"); }
    A(){ System.out.println("A constructor"); }
}
class B extends A {
    static { System.out.println("B static block"); }
    B(){ System.out.println("B constructor"); }
}
public class Main { public static void main(String[] a){
    new B();
    new B();
} }
```
**Output:**
```text
A static block
B static block
A constructor
B constructor
A constructor
B constructor
```
Static blocks run ONCE, when the class is first loaded (in parent-then-child order); constructors run on EVERY `new` call.

**Q25.**
```java
class Animal {
    Animal reproduce(){ return new Animal(); }
}
class Dog extends Animal {
    @Override
    Dog reproduce(){ return new Dog(); }  // covariant return type
}
public class Main { public static void main(String[] a){
    Animal x = new Dog().reproduce();
    System.out.println(x.getClass().getSimpleName());
} }
```
**Output:** `Dog` — covariant return type is legal; the actual returned object is still a `Dog`, just referenced through `Animal`.

**Q26.**
```java
class A {
    int x = 1;
    A(){ this.x = getX(); }
    int getX(){ return 10; }
}
class B extends A {
    int y = 2;
    int getX(){ return y; }
}
public class Main { public static void main(String[] a){
    B b = new B();
    System.out.println(b.x);
} }
```
**Output:** `0`
**Why:** `A`'s constructor calls `getX()`, dynamically dispatched to `B.getX()`, which returns `y`. But `B`'s field initializer (`y = 2`) hasn't run yet (it runs after `super()` finishes) — so `y` is still `0` at that moment.

**Q27.**
```java
public class Main {
    public static void main(String[] a){
        Object obj = "Hello";
        if (obj instanceof String s) {
            System.out.println(s.toUpperCase());
        }
    }
}
```
**Output:** `HELLO` — Java 16+ pattern-matching `instanceof` binds `s` directly if the check passes.

**Q28.**
```java
class A {
    void show(int x){ System.out.println("A int " + x); }
}
class B extends A {
    void show(double x){ System.out.println("B double " + x); } // this is OVERLOADING, not overriding (different param type)
}
public class Main { public static void main(String[] a){
    A obj = new B();
    obj.show(5);
} }
```
**Output:** `A int 5`
**Why:** `B.show(double)` is a different signature — an overload, not an override. The reference type `A` only "sees" `A.show(int)`; `B`'s overload is a completely separate method not visible through an `A` reference.

**Q29.**
```java
class Base {
    protected int val = 100;
}
class Derived extends Base {
    void print(){
        System.out.println(this.val);
        System.out.println(super.val);
    }
}
public class Main { public static void main(String[] a){ new Derived().print(); } }
```
**Output:**
```text
100
100
```
No shadowing here (`Derived` doesn't redeclare `val`), so `this.val` and `super.val` both refer to the SAME inherited field.

**Q30.**
```java
class A {
    A(){ System.out.println("A"); }
}
class B extends A {
    B(int x){ System.out.println("B " + x); }
}
public class Main { public static void main(String[] a){
    B b = new B(5);
} }
```
**Output:**
```text
A
B 5
```
Even though `B` only defines `B(int)`, Java auto-inserts `super()` (no-arg) as the first statement since it's not explicitly written — this works because `A` has an accessible no-arg constructor.


---

## 26. TOP INFOSYS OOP INTERVIEW QUESTIONS (50+) 🔥⭐

*Format: Question → Short answer (what to say first) → Follow-up → How to say it naturally.*

### Beginner (1–15)

**1. What is OOP?**
*Short answer:* "A programming style that models code around objects — real-world entities with data and behavior — built on four pillars: encapsulation, inheritance, polymorphism, and abstraction."
*Follow-up:* "Why not just use procedural programming?" → mention modularity/reuse/maintainability (Section 1).
*Say it like:* "OOP lets me model my program closer to how I think about the real problem — like a `BankAccount` object that knows its own balance and how to update it safely, instead of scattering that logic across functions."

**2. What is a class and what is an object?**
*Short answer:* "A class is the blueprint; an object is an actual instance created from it, with real memory and its own state." *Follow-up:* "Where's the object stored?" → heap.

**3. What are the four pillars of OOP?**
*Short answer:* "Encapsulation, Inheritance, Polymorphism, Abstraction." *Follow-up:* usually dives into each one next — be ready with the 30-second answer for all four (Section 28).

**4. What is encapsulation? Give an example.**
*Short answer:* "Bundling data with the methods that operate on it, and restricting direct access — usually via `private` fields with public getters/setters." Give the `BankAccount` example (Section 4). *Follow-up:* "Why not just make fields public?" → no validation possible, breaks data integrity.

**5. What is inheritance?**
*Short answer:* "A class acquiring fields and methods from another class using `extends`, to reuse code and represent an IS-A relationship." *Follow-up:* "Does Java support multiple inheritance?" → not via classes, yes via interfaces.

**6. What is polymorphism?**
*Short answer:* "One method call behaving differently — either resolved at compile time (overloading) or at runtime (overriding)." *Follow-up:* Expect an `Animal a = new Dog();` output question right after this.

**7. What is abstraction?**
*Short answer:* "Hiding implementation details, exposing only what's necessary — done via abstract classes and interfaces." *Follow-up:* "Difference from encapsulation?" (Section 4 comparison).

**8. What is a constructor?**
*Short answer:* "A special block, same name as the class, no return type, that initializes an object when it's created with `new`." *Follow-up:* "Can constructors be inherited?" → No.

**9. Difference between method overloading and overriding?**
*Short answer:* Point to the table in Section 7 — "Overloading is same class, different parameters, compile-time; overriding is parent-child, same signature, runtime."

**10. What is `this` keyword used for?**
*Short answer:* "To refer to the current object — commonly to resolve naming conflicts between fields and parameters, or to chain constructors."

**11. What is `super` keyword used for?**
*Short answer:* "To access the parent class's fields, methods, or constructor from within a subclass."

**12. What are access modifiers in Java?**
*Short answer:* "`public`, `protected`, default (package-private), and `private` — they control visibility of classes, fields, and methods." Mention the accessibility table (Section 14).

**13. What is the difference between `==` and `.equals()`?**
*Short answer:* "`==` compares references (or primitive values); `.equals()` compares logical content, if overridden." Walk through the `String` pool example (Section 18).

**14. What is a static variable/method?**
*Short answer:* "Belongs to the class, not any individual object — shared across all instances." Give the `Counter` example.

**15. What does `final` mean in Java?**
*Short answer:* "Depends on context: final variable can't be reassigned, final method can't be overridden, final class can't be extended."

### Intermediate (16–30)

**16. Can you explain the difference between abstract class and interface?**
*Short answer:* Refer to Section 10 table — "Abstract class is for partial abstraction with shared state/code; interface is a pure contract, and a class can implement multiple interfaces but extend only one abstract class."

**17. What is dynamic method dispatch?**
*Short answer:* "The mechanism where an overridden method call is resolved at runtime based on the actual object type, not the reference type." Use the `Animal a = new Dog();` example.

**18. Explain constructor chaining.**
*Short answer:* "Calling one constructor from another using `this()` (same class) or `super()` (parent class), usually to avoid duplicated initialization code."

**19. What happens if you don't provide a constructor?**
*Short answer:* "Java auto-generates a public no-argument default constructor that just calls `super()`."

**20. Can an abstract class have a constructor? Why?**
*Short answer:* "Yes — even though you can't instantiate the abstract class directly, its constructor still runs when a subclass object is created, to initialize shared fields."

**21. What is the diamond problem, and how does Java avoid it?**
*Short answer:* "It's the ambiguity when a class inherits conflicting implementations from two parents. Java avoids it for classes by disallowing multiple class inheritance; for interfaces with default methods, it forces the implementing class to resolve the conflict explicitly."

**22. What is covariant return type?**
*Short answer:* "When an overriding method returns a subtype of what the parent method declared — legal since Java 5."

**23. Why is `String` immutable in Java?**
*Short answer:* "For security, thread-safety, and safe string-pool caching — since the content never changes, it can be freely shared without synchronization." (Section 19)

**24. How do you create an immutable class in Java?**
*Short answer:* "Make the class `final`, fields `private final`, initialize only via constructor, no setters, and defensive-copy any mutable fields." Give `ImmutablePoint` example.

**25. What is the difference between composition and inheritance?**
*Short answer:* "Inheritance is IS-A and tightly couples classes; composition is HAS-A and just references another object — generally more flexible, hence 'favor composition over inheritance.'"

**26. What is coupling and cohesion?**
*Short answer:* "Coupling measures how dependent classes are on each other — we want it low. Cohesion measures how focused a class's responsibilities are — we want it high."

**27. What is upcasting and downcasting?**
*Short answer:* "Upcasting treats a subclass object as its superclass type — implicit and always safe. Downcasting treats a superclass reference as a subclass type — explicit, and can throw `ClassCastException` if the actual object isn't really that subtype."

**28. What's the `equals()`/`hashCode()` contract?**
*Short answer:* "If two objects are equal per `.equals()`, they must return the same `hashCode()` — otherwise hash-based collections like `HashMap` break."

**29. Can a static method access an instance variable?**
*Short answer:* "Not directly — a static method can be called without any object existing, so there's no guaranteed instance to refer to. It can access instance data only through an explicit object reference passed to it."

**30. What is method hiding vs method overriding?**
*Short answer:* "Overriding applies to instance methods and is resolved by object type at runtime. 'Hiding' is what happens with static methods that share a signature with a parent's static method — resolved by reference type at compile time, not true polymorphism."

### 🔥 Frequently Asked (31–40)

**31. Why is Java not 100% object-oriented?**
*Short answer:* "Because it has primitive types (`int`, `boolean`, etc.) that aren't objects — a purely OO language would have everything as an object."

**32. Can you instantiate an abstract class or an interface?**
*Short answer:* "No, neither — both represent incomplete contracts. You can only instantiate a concrete subclass/implementer, though you can create anonymous inner class instances that implement them on the fly."

**33. What's the difference between an abstract method and a normal method?**
*Short answer:* "An abstract method has no body and forces subclasses to implement it; a normal (concrete) method has an implementation that can be inherited as-is or overridden."

**34. Why can't we override static or private methods?**
*Short answer:* "Overriding relies on dynamic dispatch through inheritance-visible instance methods. Static methods belong to the class (not dispatched via objects), and private methods aren't even visible to subclasses — so 'overriding' doesn't apply to either."

**35. Explain the `Object` class's role.**
*Short answer:* "It's the root of Java's class hierarchy — every class implicitly extends it, inheriting baseline methods like `toString()`, `equals()`, and `hashCode()`."

**36. What's a functional interface?**
*Short answer:* "An interface with exactly one abstract method, enabling it to be implemented via a lambda expression — e.g., `Runnable`, `Comparator`."

**37. Difference between `default` and `static` interface methods?**
*Short answer:* "`default` methods are inherited by implementing classes and can be overridden; `static` methods belong to the interface itself and are called via the interface name, not inherited."

**38. What's the purpose of the `@Override` annotation?**
*Short answer:* "It tells the compiler you intend to override a parent method — if the signature doesn't actually match (typo, wrong parameters), you get a compile error instead of silently creating an unrelated overload."

**39. Can we change the return type while overloading?**
*Short answer:* "Yes, freely — but return type alone can't be the ONLY difference; parameters must also differ, otherwise it's a duplicate-method compile error."

**40. Explain the difference between deep copy and shallow copy.**
*Short answer:* "A shallow copy duplicates the top-level object but keeps references to the SAME nested objects; a deep copy recursively duplicates nested objects too, so the copy is fully independent." *(Relevant to `clone()` and copy constructors.)*

### ⚠️ Tricky (41–50)

**41. If a subclass doesn't override a method, and you call it via a subclass object, whose version runs?**
*Short answer:* "The parent's version — inherited as-is, since there's nothing to override."

**42. Can a constructor call an overridable method? What's the risk?**
*Short answer:* "Yes, but it's risky — if a subclass overrides that method, the subclass version runs before the subclass's own fields are initialized, potentially using default/zero values unexpectedly." (See Output Q21, Q26.)

**43. What happens if two interfaces implemented by a class have conflicting default methods?**
*Short answer:* "Compile error unless the implementing class explicitly overrides the method to resolve the conflict, optionally calling `InterfaceName.super.method()` to pick a specific one."

**44. Is a `private` field of a parent class inherited by the subclass?**
*Short answer:* "It exists in memory as part of the object, but it's not directly accessible in the subclass — so functionally, no, not inherited in a usable sense."

**45. Why does `final Student s = new Student(); s.name = "x";` work, but `s = new Student();` doesn't?**
*Short answer:* "`final` locks the reference, not the object's internal state — you can still mutate fields through the reference, just can't reassign the reference itself."

**46. Can an overriding method throw a broader checked exception than the parent method?**
*Short answer:* "No — it can throw the same, a narrower, or no checked exception, to preserve substitutability (if code catches the parent's exception type, it must still be safe for the subclass)."

**47. Is `String s = "abc"` the same object as `String s2 = new String("abc")`?**
*Short answer:* "No — the literal is pooled and reused; `new String()` explicitly creates a separate heap object, bypassing the pool."

**48. Why can't we have `abstract` + `final` on the same method or class?**
*Short answer:* "They're contradictory — `abstract` requires the method/class to be overridden/extended; `final` forbids exactly that."

**49. If class `B extends A` and both define a field `x`, and you do `A a = new B(); System.out.println(a.x);`, what happens?**
*Short answer:* "It prints `A`'s `x` — field access is resolved by the reference type at compile time, since fields aren't polymorphic." (See Output Q11.)

**50. How would you design a class so it can never be subclassed?**
*Short answer:* "Declare the class `final`. Alternatively, make all constructors `private` — that also blocks subclassing (used in Singleton patterns)."


---

## 27. RAPID-FIRE ROUND (50) 🔥⭐

*Memorize these — one line each.*

1. **Q:** Can Java support multiple inheritance? **A:** Not through classes, but yes through interfaces.
2. **Q:** Can constructors be overridden? **A:** No.
3. **Q:** Can constructors be overloaded? **A:** Yes.
4. **Q:** Can static methods be overridden? **A:** No, only hidden.
5. **Q:** Can private methods be overridden? **A:** No, they're not inherited.
6. **Q:** Can final methods be overridden? **A:** No.
7. **Q:** Can we instantiate an abstract class? **A:** No.
8. **Q:** Can an interface have a constructor? **A:** No.
9. **Q:** Can an interface have variables? **A:** Yes, implicitly `public static final`.
10. **Q:** Can an interface extend multiple interfaces? **A:** Yes.
11. **Q:** Can a class implement multiple interfaces? **A:** Yes.
12. **Q:** Can a class extend multiple classes? **A:** No.
13. **Q:** What does `this()` do? **A:** Calls another constructor in the same class.
14. **Q:** What does `super()` do? **A:** Calls the parent class's constructor.
15. **Q:** Is `super()` called automatically if not written? **A:** Yes, the no-arg version.
16. **Q:** What's the default value of an `int` instance field? **A:** `0`.
17. **Q:** What's the default value of an object reference field? **A:** `null`.
18. **Q:** Where do objects live in memory? **A:** The heap.
19. **Q:** Where do local reference variables live? **A:** The stack.
20. **Q:** Is `String` mutable or immutable? **A:** Immutable.
21. **Q:** Does `a == b` for two `new String("x")` objects return true? **A:** No.
22. **Q:** What does `.equals()` check by default (unless overridden)? **A:** Reference equality — same as `==`.
23. **Q:** Which class is the root of Java's class hierarchy? **A:** `java.lang.Object`.
24. **Q:** What does `hashCode()` need to be consistent with? **A:** `equals()`.
25. **Q:** What is upcasting? **A:** Implicitly treating a subclass object as its superclass type.
26. **Q:** What is downcasting? **A:** Explicitly treating a superclass reference as a subclass type.
27. **Q:** What exception can downcasting throw? **A:** `ClassCastException`.
28. **Q:** What keyword prevents a method from being overridden? **A:** `final`.
29. **Q:** What keyword prevents a class from being subclassed? **A:** `final`.
30. **Q:** Can `abstract` and `final` coexist on a class? **A:** No.
31. **Q:** What annotation flags an intended override? **A:** `@Override`.
32. **Q:** How many abstract methods can a functional interface have? **A:** Exactly one.
33. **Q:** Since which Java version can interfaces have `default` methods? **A:** Java 8.
34. **Q:** Since which Java version can interfaces have `private` methods? **A:** Java 9.
35. **Q:** What relationship does inheritance represent? **A:** IS-A.
36. **Q:** What relationship does composition represent? **A:** HAS-A.
37. **Q:** What's preferred — composition or inheritance, generally? **A:** Composition.
38. **Q:** What is method overloading resolved by? **A:** Compile-time, based on argument types.
39. **Q:** What is method overriding resolved by? **A:** Runtime, based on object type.
40. **Q:** Can return type alone differentiate overloaded methods? **A:** No.
41. **Q:** What is a covariant return type? **A:** An overriding method returning a subtype of the parent's return type.
42. **Q:** Can an overridden method reduce visibility? **A:** No.
43. **Q:** Can an overridden method throw broader checked exceptions? **A:** No.
44. **Q:** What does `protected` allow that default doesn't? **A:** Access from subclasses in different packages.
45. **Q:** What's the most restrictive access modifier? **A:** `private`.
46. **Q:** What does a static block do? **A:** Runs once, when the class is loaded.
47. **Q:** Can a static method use `this`? **A:** No.
48. **Q:** What is data hiding achieved with? **A:** `private` access modifier.
49. **Q:** What is the "favor X over inheritance" design principle? **A:** Favor composition over inheritance.
50. **Q:** What does `instanceof` check? **A:** Whether an object is an instance of a given type, before safely downcasting.

---

## 28. "EXPLAIN THIS TO THE INTERVIEWER" — 30-SECOND ANSWERS ⭐

**OOP:** "OOP is a way of structuring code around objects that combine data and behavior, instead of separate functions and data. It's built on four pillars — encapsulation, inheritance, polymorphism, and abstraction — which together make code more modular, reusable, and easier to maintain."

**Encapsulation:** "Encapsulation means bundling an object's data with the methods that operate on it, and hiding that data behind `private` access — so the only way to read or change it is through controlled, validated methods like getters and setters. It protects the object's internal state from invalid changes."

**Inheritance:** "Inheritance lets one class reuse the fields and methods of another using `extends`, representing an IS-A relationship — like `Dog extends Animal`. It avoids duplicating common code and lets me build specialized behavior on top of a general base."

**Polymorphism:** "Polymorphism means the same method call can behave differently depending on context. Java has two kinds — compile-time, through method overloading, where the compiler picks the right method based on arguments; and runtime, through method overriding, where the JVM picks the right method based on the actual object type."

**Abstraction:** "Abstraction is about exposing only what's necessary and hiding the internal implementation — achieved in Java through abstract classes and interfaces. It lets me define what an object should do without locking in exactly how, so different implementations can vary independently."

**Interface:** "An interface is a pure contract — a set of methods a class promises to implement, without dictating how. It lets unrelated classes share a common capability and gives Java a way to achieve multiple inheritance of type, since a class can implement several interfaces."

**Abstract class:** "An abstract class is a partially complete class — it can mix abstract methods that subclasses must implement with concrete methods that provide shared, reusable logic. It's used when subclasses share both a contract and some common implementation."

**Method overloading:** "Overloading is having multiple methods with the same name but different parameter lists, in the same class. It's resolved at compile time based on the arguments passed — it's about giving flexible ways to call similar operations."

**Method overriding:** "Overriding is when a subclass provides its own implementation of a method already defined in its parent, with the exact same signature. It's resolved at runtime based on the actual object type — this is what powers runtime polymorphism."

**Constructor:** "A constructor is a special block that runs automatically when an object is created, used to initialize its state. It shares the class's name, has no return type, and can be overloaded to support different ways of creating an object."

**`this`:** "`this` refers to the current object. I mainly use it to resolve naming conflicts between a field and a parameter with the same name, or to chain constructors within the same class."

**`super`:** "`super` refers to the immediate parent class. I use it to call the parent's constructor, or to access a parent's method or field when it's been overridden or shadowed by the subclass."

**`static`:** "`static` means a member belongs to the class itself rather than any individual object — there's only one shared copy, accessible without creating an instance. I use it for things like counters, utility methods, or constants shared across all objects."

**`final`:** "`final` means 'cannot be changed' in three different contexts — a final variable can't be reassigned, a final method can't be overridden, and a final class can't be subclassed."

**`==` vs `.equals()`:** "`==` compares references for objects — whether two variables point to the exact same object in memory — while `.equals()`, when properly overridden, compares logical content. For example, two separately created `String` objects with the same text are `.equals()` but not `==`."

**Composition vs Inheritance:** "Inheritance models an IS-A relationship and tightly couples a subclass to its parent's implementation. Composition models a HAS-A relationship — one class simply holds a reference to another — which is more flexible and loosely coupled. As a general design principle, I favor composition unless there's a genuine IS-A relationship."


---

## 29. OOP CODING QUESTIONS (20) 🔥

**1. BankAccount with encapsulation**
*Requirements:* private balance, deposit/withdraw with validation, no negative balance.
```java
class BankAccount {
    private double balance;
    public void deposit(double amt) { if (amt > 0) balance += amt; }
    public void withdraw(double amt) {
        if (amt > 0 && amt <= balance) balance -= amt;
        else System.out.println("Invalid withdrawal");
    }
    public double getBalance() { return balance; }
}
```
*Concepts tested:* Encapsulation, validation. *Follow-up:* "What if two threads call withdraw() simultaneously?" → mention `synchronized` briefly.

**2. Employee hierarchy (inheritance)**
```java
class Employee {
    protected String name; protected double baseSalary;
    Employee(String name, double baseSalary) { this.name = name; this.baseSalary = baseSalary; }
    double calculateSalary() { return baseSalary; }
}
class Manager extends Employee {
    double bonus;
    Manager(String name, double baseSalary, double bonus) { super(name, baseSalary); this.bonus = bonus; }
    @Override double calculateSalary() { return baseSalary + bonus; }
}
```
*Concepts tested:* Inheritance, overriding. *Follow-up:* "Add a `Developer` class — what changes?" → just extend `Employee` again (hierarchical inheritance).

**3. Runtime polymorphism demo**
```java
class Shape { double area() { return 0; } }
class Circle extends Shape { double r; Circle(double r){this.r=r;} double area(){ return Math.PI*r*r; } }
class Square extends Shape { double s; Square(double s){this.s=s;} double area(){ return s*s; } }
public class Main {
    public static void main(String[] a) {
        Shape[] shapes = { new Circle(2), new Square(3) };
        for (Shape sh : shapes) System.out.println(sh.area()); // calls correct area() per object
    }
}
```
*Concepts tested:* Runtime polymorphism, dynamic dispatch, arrays of superclass type.

**4. Immutable class**
```java
final class ImmutablePerson {
    private final String name; private final int age;
    public ImmutablePerson(String name, int age) { this.name = name; this.age = age; }
    public String getName() { return name; }
    public int getAge() { return age; }
}
```
*Concepts tested:* Immutability. *Follow-up:* "What if a field were a `List`?" → defensive copy (Section 19).

**5. Multiple interfaces**
```java
interface Printable { void print(); }
interface Scannable { void scan(); }
class Printer implements Printable, Scannable {
    public void print() { System.out.println("Printing..."); }
    public void scan() { System.out.println("Scanning..."); }
}
```
*Concepts tested:* Multiple inheritance of type via interfaces.

**6. Shape hierarchy (abstract class)**
```java
abstract class Shape {
    abstract double area();
    void describe() { System.out.println("Area = " + area()); }
}
class Rectangle extends Shape {
    double l, w; Rectangle(double l, double w) { this.l = l; this.w = w; }
    double area() { return l * w; }
}
```
*Concepts tested:* Abstraction, abstract + concrete methods together.

**7. Payment system using abstraction**
```java
interface PaymentMethod { void pay(double amount); }
class CreditCard implements PaymentMethod {
    public void pay(double amount) { System.out.println("Paid " + amount + " via Credit Card"); }
}
class UPI implements PaymentMethod {
    public void pay(double amount) { System.out.println("Paid " + amount + " via UPI"); }
}
class Checkout {
    void process(PaymentMethod method, double amt) { method.pay(amt); } // depends on abstraction, not concrete class
}
```
*Concepts tested:* Abstraction, loose coupling, dependency on interface not implementation.

**8. Simple vehicle system**
```java
class Vehicle {
    protected String name;
    Vehicle(String name) { this.name = name; }
    void start() { System.out.println(name + " starting"); }
}
class Car extends Vehicle {
    Car(String name) { super(name); }
    @Override void start() { System.out.println(name + " starting with key ignition"); }
}
class ElectricCar extends Car {
    ElectricCar(String name) { super(name); }
    @Override void start() { System.out.println(name + " starting silently (electric)"); }
}
```
*Concepts tested:* Multilevel inheritance, overriding at multiple levels.

**9. Method overloading demo**
```java
class Calculator {
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
    int add(int a, int b, int c) { return a + b + c; }
}
```
*Concepts tested:* Overloading rules — same name, different parameter lists.

**10. Method overriding demo**
```java
class Notification { void send() { System.out.println("Generic notification"); } }
class EmailNotification extends Notification {
    @Override void send() { System.out.println("Email sent"); }
}
```
*Concepts tested:* Overriding, `@Override` annotation.

**11. Singleton using private constructor**
```java
class Singleton {
    private static Singleton instance;
    private Singleton() { }
    public static Singleton getInstance() {
        if (instance == null) instance = new Singleton();
        return instance;
    }
}
```
*Concepts tested:* Private constructors, static members. *Follow-up:* "Is this thread-safe?" → No, needs `synchronized` or other locking for multi-threaded use.

**12. Composition example (Car HAS-A Engine)**
```java
class Engine { void start() { System.out.println("Engine started"); } }
class Car {
    private final Engine engine = new Engine(); // composition
    void start() { engine.start(); System.out.println("Car ready to drive"); }
}
```
*Concepts tested:* Composition, HAS-A relationship.

**13. equals() and hashCode() override**
```java
class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Point p)) return false;
        return x == p.x && y == p.y;
    }
    @Override public int hashCode() { return Objects.hash(x, y); }
}
```
*Concepts tested:* `equals()`/`hashCode()` contract.

**14. Interface with default method**
```java
interface Vehicle {
    void drive();
    default void honk() { System.out.println("Beep beep!"); }
}
class Bike implements Vehicle {
    public void drive() { System.out.println("Riding bike"); }
}
```
*Concepts tested:* Default methods, backward-compatible interface evolution.

**15. Static factory + private constructor**
```java
class Color {
    private final int r, g, b;
    private Color(int r, int g, int b) { this.r = r; this.g = g; this.b = b; }
    static Color of(int r, int g, int b) { return new Color(r, g, b); }
}
```
*Concepts tested:* Static methods, encapsulated object creation.

**16. Abstract class with template method pattern**
```java
abstract class Report {
    final void generate() { fetchData(); format(); print(); } // template method
    abstract void fetchData();
    abstract void format();
    void print() { System.out.println("Report printed"); }
}
```
*Concepts tested:* Abstraction, `final` methods locking algorithm structure, design pattern awareness.

**17. Exception-safe overriding**
```java
class FileReaderBase { void read() throws IOException { } }
class TextFileReader extends FileReaderBase {
    @Override void read() throws FileNotFoundException { } // narrower checked exception — legal
}
```
*Concepts tested:* Overriding exception rules.

**18. Array of interface references (polymorphic collection)**
```java
interface Animal { String sound(); }
class Cat implements Animal { public String sound() { return "Meow"; } }
class Cow implements Animal { public String sound() { return "Moo"; } }
public class Main {
    public static void main(String[] a) {
        Animal[] animals = { new Cat(), new Cow() };
        for (Animal an : animals) System.out.println(an.sound());
    }
}
```
*Concepts tested:* Polymorphism via interface references.

**19. Builder-style chaining with `this`**
```java
class PizzaBuilder {
    private String size = "Medium"; private boolean cheese = false;
    PizzaBuilder setSize(String size) { this.size = size; return this; }
    PizzaBuilder addCheese() { this.cheese = true; return this; }
    void build() { System.out.println(size + " pizza, cheese=" + cheese); }
}
// usage: new PizzaBuilder().setSize("Large").addCheese().build();
```
*Concepts tested:* `this` for method chaining, fluent API design.

**20. Comparable interface for custom sorting**
```java
class Student implements Comparable<Student> {
    String name; int marks;
    Student(String name, int marks) { this.name = name; this.marks = marks; }
    public int compareTo(Student other) { return this.marks - other.marks; }
}
// Collections.sort(studentList); now sorts by marks ascending
```
*Concepts tested:* Interface implementation, functional-style comparison contracts.


---

## 30. MINI SYSTEM-DESIGN STYLE OOP QUESTIONS 🟡

*Infosys-level = class design, not distributed systems. Focus on classes, relationships, and which pillars apply.*

**Design a Library Management System**
```text
Library (HAS-A List<Book>, List<Member>)
Book (title, author, isbn, isIssued)
Member (name, id, List<Book> borrowedBooks)
   Library.issueBook(Book, Member)
   Library.returnBook(Book, Member)
```
Key ideas: `Library` HAS-A `Book`s and `Member`s (composition/aggregation); encapsulate `isIssued` behind methods, not a public field.

**Design a Bank Account system**
```text
Account (abstract) — accountNumber, balance, deposit(), withdraw()
   ↳ SavingsAccount (interest rate, applyInterest())
   ↳ CurrentAccount (overdraft limit)
```
Key ideas: `Account` as abstract base with shared logic; subclasses add specialized behavior — classic inheritance + abstraction use case.

**Design an Employee Management System**
```text
Employee (abstract) — id, name, calculateSalary()
   ↳ Manager (bonus)
   ↳ Developer (techStack)
Department HAS-A List<Employee>
```
Key ideas: abstract `Employee` for shared contract, `calculateSalary()` overridden per role — runtime polymorphism when iterating a `List<Employee>`.

**Design a Vehicle Rental System**
```text
Vehicle (interface or abstract) — Car, Bike, Truck implementations
Rental — vehicle, customer, startDate, endDate, calculateCost()
RentalSystem HAS-A List<Vehicle>, List<Rental>
```
Key ideas: interface `Rentable` for anything rentable; composition between `Rental` and `Vehicle`/`Customer`.

**Design a Parking Lot**
```text
ParkingLot HAS-A List<ParkingSpot>
ParkingSpot — spotId, isOccupied, Vehicle parkedVehicle
Vehicle (abstract) — Car, Bike, Truck (different spot size needs)
```
Key ideas: composition (`ParkingLot` HAS-A `ParkingSpot`s), abstraction over vehicle types, encapsulating `isOccupied` state changes behind `park()`/`unpark()` methods.

**Design a Shopping Cart**
```text
Product — id, name, price
CartItem — Product, quantity
ShoppingCart HAS-A List<CartItem> — addItem(), removeItem(), calculateTotal()
```
Key ideas: composition of `CartItem`s holding a `Product` reference + quantity; encapsulate total calculation inside `ShoppingCart`, not left to external code.

**How to present any of these verbally:** 1) Name the main entities (nouns → classes). 2) Identify relationships (IS-A → inheritance, HAS-A → composition/aggregation). 3) Mention which pillar each design choice demonstrates. 4) Sketch 3–5 classes max — don't over-engineer for an Infosys-level round.

---

## 31. COMMON OOP MISTAKES JAVA BEGINNERS MAKE (30) ⚠️

1. **Making all fields public.** *Why wrong:* No validation, breaks encapsulation. *Fix:* `private` fields + getters/setters.
2. **Confusing overloading with overriding.** *Why wrong:* Different mechanisms/binding times. *Fix:* Overloading = same class, diff params; Overriding = parent-child, same signature.
3. **Trying to override a static method.** *Why wrong:* Static methods are hidden, not overridden — dispatch differs. *Fix:* Understand it's resolved by reference type.
4. **Trying to override a private method.** *Why wrong:* Private methods aren't inherited. *Fix:* Use `protected` if subclass access is intended.
5. **Assuming `final` makes an object immutable.** *Why wrong:* `final` only locks the reference, not internal state. *Fix:* Use `private final` fields + no setters for true immutability.
6. **Forgetting `super()` is called automatically.** *Why wrong:* Leads to confusion about initialization order. *Fix:* Remember parent constructors always run first.
7. **Not overriding `hashCode()` after overriding `equals()`.** *Why wrong:* Breaks `HashMap`/`HashSet` behavior. *Fix:* Always override both together.
8. **Using `==` to compare `String` content.** *Why wrong:* Compares references, not content — unreliable, especially with `new String()`. *Fix:* Use `.equals()`.
9. **Overusing inheritance for code reuse.** *Why wrong:* Creates tight coupling when the relationship isn't truly IS-A. *Fix:* Prefer composition.
10. **Calling overridable methods from a constructor.** *Why wrong:* Subclass fields may not be initialized yet when the overridden version runs. *Fix:* Avoid it, or make the method `final`/`private`.
11. **Thinking abstract classes can't have constructors.** *Why wrong:* They can and do — run via `super()`. *Fix:* Understand constructors initialize shared state even in abstract classes.
12. **Believing interfaces can't have any implementation.** *Why wrong:* Since Java 8, `default`/`static` methods can have bodies. *Fix:* Know the modern interface capabilities.
13. **Forgetting return type alone can't overload a method.** *Why wrong:* Compiler sees it as a duplicate/ambiguous declaration. *Fix:* Vary parameter list.
14. **Assuming fields are polymorphic like methods.** *Why wrong:* Field access is resolved by reference type, not object type. *Fix:* Use methods/getters for polymorphic access to state.
15. **Not using `@Override`.** *Why wrong:* A typo in the method signature silently creates a new overload instead of an override, and the bug goes unnoticed. *Fix:* Always annotate intended overrides.
16. **Returning mutable internal fields directly from getters.** *Why wrong:* Callers can mutate internal state, breaking encapsulation. *Fix:* Return defensive copies for mutable types like `List`/`Date`.
17. **Making every class `final` "for safety."** *Why wrong:* Over-restrictive, prevents legitimate extension. *Fix:* Only finalize classes with a real reason (immutability, security).
18. **Not understanding `protected` access across packages.** *Why wrong:* It's only accessible via the subclass's own reference type, not the parent's, from a different package. *Fix:* Review the access modifier table.
19. **Thinking constructors can be inherited.** *Why wrong:* They're never inherited. *Fix:* Use `super(args)` to reuse parent initialization logic.
20. **Ignoring checked exception rules in overriding.** *Why wrong:* Broader checked exceptions in an override break substitutability, and won't compile. *Fix:* Match or narrow exceptions only.
21. **Using inheritance to share utility/static methods.** *Why wrong:* Misuses IS-A for something unrelated. *Fix:* Just call static methods directly via the class name.
22. **Confusing abstraction with encapsulation.** *Why wrong:* They solve different problems (design-level hiding vs data-level hiding). *Fix:* Review Section 4's comparison.
23. **Assuming `this` and `super` can be used inside static methods.** *Why wrong:* No current object exists in a static context. *Fix:* Use them only in instance context.
24. **Writing setters with no validation.** *Why wrong:* Defeats the purpose of encapsulation. *Fix:* Always validate before assigning.
25. **Not initializing final fields in every constructor path.** *Why wrong:* Compile error — `final` fields must be definitely assigned exactly once. *Fix:* Assign in every constructor or use an initializer block.
26. **Believing `Object`'s default `toString()` is useful for debugging.** *Why wrong:* It just prints `ClassName@hashcode`, not helpful. *Fix:* Override `toString()`.
27. **Downcasting without checking `instanceof` first.** *Why wrong:* Risks `ClassCastException` at runtime. *Fix:* Guard with `instanceof` before casting.
28. **Assuming interfaces can hold mutable state.** *Why wrong:* Interface fields are implicitly `public static final` — constants only. *Fix:* Use an abstract class if shared mutable state is needed.
29. **Trying `class C extends A, B`.** *Why wrong:* Java disallows multiple class inheritance. *Fix:* Use interfaces for multiple type inheritance, composition for reusing multiple implementations.
30. **Thinking method overriding changes access level freely.** *Why wrong:* You can widen access but never narrow it in an override. *Fix:* Keep the same or a less restrictive modifier.


---

## 32. MASTER COMPARISON TABLES 🔥

**Class vs Object**
| Class | Object |
|---|---|
| Blueprint/template | Runtime instance |
| No memory for instance data | Occupies heap memory |
| Defined once | Many can exist |

**Encapsulation vs Abstraction**
| Encapsulation | Abstraction |
|---|---|
| How data is protected | What is shown to the user |
| `private` + getters/setters | `abstract class` / `interface` |
| Implementation-level | Design-level |

**Overloading vs Overriding** — see Section 7 full table.

**Abstract Class vs Interface** — see Section 10 full table.

**`this` vs `super`**
| `this` | `super` |
|---|---|
| Refers to current object | Refers to immediate parent class |
| Resolves field/parameter shadowing | Accesses shadowed parent field/method |
| `this()` chains constructors in same class | `super()` calls parent constructor |

**`==` vs `.equals()`**
| `==` | `.equals()` |
|---|---|
| Reference/value comparison | Logical/content comparison (if overridden) |
| Always available | Default is same as `==` unless overridden |

**`final` vs `finally` vs `finalize`** — see Section 16 table.

**Static vs Instance**
| Static | Instance |
|---|---|
| One copy per class | One copy per object |
| No object needed to access | Needs an object |
| Cannot use `this` | Can use `this` |

**Inheritance vs Composition**
| Inheritance (IS-A) | Composition (HAS-A) |
|---|---|
| Tight coupling | Loose coupling |
| Reuses via subclassing | Reuses via object reference |
| Use for genuine IS-A | Preferred default choice |

**Association vs Aggregation vs Composition**
| Association | Aggregation | Composition |
|---|---|---|
| General "uses-a" relationship | Weak "has-a," independent lifecycle | Strong "has-a," dependent lifecycle |
| `Teacher` – `Student` | `Department` – `Employee` | `Car` – `Engine` |

**Compile-time vs Runtime Polymorphism**
| Compile-time (Overloading) | Runtime (Overriding) |
|---|---|
| Resolved by compiler | Resolved by JVM |
| Based on argument types | Based on actual object type |
| Same class | Parent-child classes |

**Upcasting vs Downcasting**
| Upcasting | Downcasting |
|---|---|
| Subclass → superclass reference | Superclass → subclass reference |
| Implicit, always safe | Explicit, may throw `ClassCastException` |

---

## 33. MEMORY + INTERNAL WORKING 🟡

```text
Class definition (loaded once by JVM class loader)
        ↓
new ClassName()  →  memory allocated on the HEAP
        ↓
Constructor runs → fields initialized
        ↓
Heap address returned → stored in a REFERENCE variable (on the STACK, if local)
```

- **What happens when `new` is used?** JVM allocates heap memory sized to hold the object's fields, runs the constructor to initialize it, and returns a reference (address) to that memory.
- **Where does the object go?** Always the heap — regardless of whether the reference variable is local (stack) or itself a field of another object (heap).
- **What does the reference "contain," conceptually?** A pointer/handle to the object's heap location — not the object's data itself.
- **Two references, one object:** `Student s2 = s1;` — both `s1` and `s2` point to the same heap object; changes through either are visible through both.
- **Reference becomes null:** `s1 = null;` — `s1` no longer points to anything; if it was the LAST reference to that object, the object becomes eligible for garbage collection.
- **Garbage collection basics:** The JVM's GC periodically scans the heap for objects with zero reachable references and reclaims their memory automatically — no manual `free()` in Java. `System.gc()` only *suggests* a collection; it's not guaranteed to run immediately.

---

## 34. MODERN JAVA AWARENESS 🟡 (nice-to-know, don't over-focus)

**⭐ Core OOP concepts you MUST know for Infosys:** everything in Sections 1–23 — classes, objects, four pillars, constructors, `this`/`super`, static/final, access modifiers, `equals`/`hashCode`, casting, dynamic dispatch.

**Nice-to-know modern Java (brief mention only, don't let this distract from core prep):**
- **Default interface methods** (Java 8) — interfaces can provide a method body (Section 9).
- **Static interface methods** (Java 8) — utility methods that live on the interface itself.
- **Private interface methods** (Java 9) — internal helpers for default/static methods.
- **Records** (Java 16) — `record Point(int x, int y) {}` auto-generates a constructor, getters, `equals()`, `hashCode()`, and `toString()` for an immutable data-holder class — essentially a concise way to write the immutable class pattern from Section 19.
- **Sealed classes** (Java 17) — `sealed class Shape permits Circle, Square {}` restricts which classes may extend/implement a type, giving more control over inheritance hierarchies.

If asked, briefly mention these exist and their purpose, then steer back to core OOP fundamentals — Infosys-level interviews rarely go deep into these.

---

## 35. HOW TO HANDLE OOP QUESTIONS IN AN INFOSYS INTERVIEW 🔥

**How to structure an answer (the "PEE" pattern — Point, Explain, Example):**
1. **Point:** One-sentence definition/answer first.
2. **Explain:** 2–3 sentences of "why"/"how it works."
3. **Example:** A short code snippet or real-world analogy.
Stop there unless the interviewer probes further — don't ramble into unrelated topics.

**How much detail to give:** Match the question's scope. A "what is X" question deserves 20–30 seconds. A "explain with example" question deserves code. Don't dump every fact you know about a topic unprompted — let follow-ups guide depth.

**How to answer when you don't know:** Never bluff. Say: *"I'm not fully sure about that specific detail, but here's my understanding based on [related concept]..."* — this shows honesty + reasoning ability, which service-based companies value highly. Silence or guessing confidently-but-wrongly is worse than admitting a gap.

**How to handle follow-up questions:** Expect them — most OOP questions have a natural follow-up (e.g., "what is overriding" → "can static methods be overridden?"). Anticipate the trap questions in Section 24 and don't be thrown off; treat follow-ups as a sign the interviewer is engaged, not that your first answer was wrong.

**How to explain code on a whiteboard/verbally:**
- Narrate top-down: class name → fields → constructor → methods.
- Say *why* each design choice was made (e.g., "I made `balance` private so no one can set it directly without validation").
- If asked to trace output, go line by line, stating what's on the stack vs heap when relevant.

**How to avoid rambling:** Use the Point→Explain→Example structure above. If you notice yourself going off-topic, pause and say: *"To bring it back to the core idea..."*

**How to recover from a wrong answer:** Stay calm. Say: *"Actually, let me reconsider that — I think the correct behavior is..."* Interviewers respect self-correction far more than defensive insistence on a wrong answer.

**Example conversation:**
> **Interviewer:** Can you override a static method?
> **Candidate:** No — static methods are resolved by the reference type at compile time, not the object type, so what looks like overriding is actually "method hiding." Overriding only applies to instance methods, which use dynamic dispatch based on the actual object at runtime.
> **Interviewer:** What would happen if I called it through a parent reference pointing to a child object?
> **Candidate:** It would call the parent's static method, because the compiler decides which method to call based on the declared reference type, not the object it points to at runtime.


---

## 36. MOCK INTERVIEW 🔥

*Try answering each question yourself before checking the answer key at the end of this section. Cover the "Expected answer" area with your hand/scroll slowly.*

### Round 1 — Basic OOP
```text
Q1.  What is OOP?
Q2.  What is a class?
Q3.  What is an object?
Q4.  Name the four pillars of OOP.
Q5.  What is encapsulation?
Q6.  What is inheritance?
Q7.  What is polymorphism?
Q8.  What is abstraction?
Q9.  What is a constructor?
Q10. Difference between class and object?
```

### Round 2 — Java OOP Specifics
```text
Q11. Difference between method overloading and overriding?
Q12. What is `this` keyword used for?
Q13. What is `super` keyword used for?
Q14. What is the difference between abstract class and interface?
Q15. Can a class implement multiple interfaces?
Q16. What is a static variable?
Q17. What does `final` mean when applied to a variable, method, and class?
Q18. What are access modifiers in Java?
Q19. What is the difference between `==` and `.equals()`?
Q20. What is method chaining and which keyword enables it?
```

### Round 3 — Tricky OOP
```text
Q21. Can constructors be overridden?
Q22. Can static methods be overridden?
Q23. Can private methods be overridden?
Q24. Why doesn't Java support multiple inheritance through classes?
Q25. Can an abstract class have a constructor?
Q26. What happens if a constructor calls an overridable method?
Q27. Can an overriding method throw a broader checked exception?
Q28. What is covariant return type?
Q29. Why is `String` immutable?
Q30. What's the `equals()`/`hashCode()` contract?
```

### Round 4 — Code/Output
```text
Q31. class A { void show(){System.out.println("A");} }
     class B extends A { void show(){System.out.println("B");} }
     Animal... wait: A a = new B(); a.show(); → what's the output?

Q32. class A { static void hi(){System.out.println("A");} }
     class B extends A { static void hi(){System.out.println("B");} }
     A obj = new B(); obj.hi(); → what's the output?

Q33. Parent p = new Child(); // Parent.x = 10, Child.x = 20
     System.out.println(p.x); → what's the output?

Q34. final int x = 10; x = 20; → does this compile?

Q35. String s1 = "hi"; String s2 = new String("hi");
     System.out.println(s1 == s2); → what's the output?

Q36. Dog d = new Animal(); → does this compile?

Q37. abstract class A { A(){System.out.println("A");} }
     class B extends A { B(){System.out.println("B");} }
     new B(); → what's the output?

Q38. class A { final void show(){System.out.println("A");} }
     class B extends A { void show(){System.out.println("B");} } → does this compile?

Q39. int add(int a, int b){} double add(int a, int b){} → does this compile (same class)?

Q40. interface A { default void hi(){System.out.println("A");} }
     interface B { default void hi(){System.out.println("B");} }
     class C implements A, B {} → does this compile?
```

### Round 5 — Follow-up / Design Questions
```text
Q41. When would you use composition instead of inheritance?
Q42. When would you choose an interface over an abstract class?
Q43. How do you make a Java class immutable?
Q44. What's the difference between tight and loose coupling? Why does it matter?
Q45. Why should fields generally be private?
Q46. What's the diamond problem and how does Java handle it for interfaces?
Q47. How would you design a simple Library Management System using OOP?
Q48. What is dynamic method dispatch and why does it matter?
Q49. What's the difference between aggregation and composition?
Q50. How would you explain polymorphism to someone with zero programming background?
```

### 📋 ANSWER KEY

| # | Expected Answer (see full section for detail) |
|---|---|
| 1 | Section 1 — objects modeling data + behavior, 4 pillars |
| 2 | Section 2 — blueprint, no memory for instance data |
| 3 | Section 2 — runtime instance, occupies heap memory |
| 4 | Encapsulation, Inheritance, Polymorphism, Abstraction |
| 5 | Section 4 — bundling + hiding data via `private` |
| 6 | Section 5 — `extends`, code reuse, IS-A |
| 7 | Section 6 — one call, many forms (overload/override) |
| 8 | Section 8 — hide implementation, expose essentials |
| 9 | Section 11 — special init block, same name, no return type |
| 10 | Section 32 table — template vs instance |
| 11 | Section 7 table — compile-time/params vs runtime/signature |
| 12 | Section 12 — current object, shadowing, constructor chaining |
| 13 | Section 13 — parent access, constructor call |
| 14 | Section 10 table |
| 15 | Yes — Section 9 |
| 16 | Section 15 — one copy shared per class |
| 17 | Section 16 — no reassign / no override / no extend |
| 18 | Section 14 — public/protected/default/private |
| 19 | Section 18 — reference vs content comparison |
| 20 | Returning `this` from a method — Section 12 |
| 21 | No — Section 24, Trap #2 |
| 22 | No, only hidden — Section 24, Trap #4 |
| 23 | No, not inherited — Section 24, Trap #5 |
| 24 | Diamond problem — Section 5 |
| 25 | Yes — Section 8 |
| 26 | Risky — subclass fields may be uninitialized (Output Q21) |
| 27 | No — Section 24, Trap #17 |
| 28 | Overriding method returns a subtype — Section 24, Trap #18/19 |
| 29 | Security, thread-safety, pool caching — Section 19 |
| 30 | Equal objects must have equal hash codes — Section 18 |
| 31 | `B` — overridden instance method, dynamic dispatch |
| 32 | `A` — static method resolved by reference type |
| 33 | `10` — field resolved by reference type |
| 34 | No — reassigning a `final` variable is a compile error |
| 35 | `false` — `new String()` bypasses the string pool |
| 36 | No — compile error, `Animal` is not guaranteed to be a `Dog` |
| 37 | `A` then `B` — parent constructor runs first, even though abstract |
| 38 | No — compile error, `final` methods can't be overridden |
| 39 | No — return type alone can't differentiate overloads |
| 40 | No — conflicting default methods force an explicit override in `C` |
| 41 | When the relationship is HAS-A, not IS-A, or when flexibility/loose coupling matters — Section 20 |
| 42 | When unrelated classes need a shared capability, or multiple inheritance of type is needed — Section 10 |
| 43 | `final` class, `private final` fields, no setters, defensive copies — Section 19 |
| 44 | Loose coupling = easier to change/extend/test; tight coupling = fragile, hard to modify — Section 21 |
| 45 | To control validation and prevent invalid external mutation — Section 4 |
| 46 | Ambiguity from conflicting inherited implementations; Java disallows multi-class inheritance, and forces explicit resolution for conflicting interface `default` methods — Section 5, Output Q23 |
| 47 | `Library` HAS-A `Book`s/`Member`s, encapsulated issue/return logic — Section 30 |
| 48 | Overridden method calls resolved at runtime by actual object type — Section 23 |
| 49 | Aggregation = independent lifecycle; Composition = dependent lifecycle — Section 20 |
| 50 | Use a real-world analogy — e.g., "shape.draw() does something different depending on whether the shape is a circle or square, even though you call it the same way" |


---

## 37. ONE-PAGE OOP REVISION CHEAT SHEET ⭐🔥

**4 Pillars**
- Encapsulation → `private` + getters/setters → data protection
- Inheritance → `extends` → IS-A, code reuse
- Polymorphism → Overloading (compile-time) / Overriding (runtime)
- Abstraction → `abstract class` / `interface` → hide implementation

**Key syntax**
```java
class Sub extends Super { }                 // inheritance
class C implements I1, I2 { }                 // multiple interfaces
abstract class A { abstract void m(); }        // abstraction
interface I { void m(); default void d(){} }    // interface w/ default
this.field / this() / this                     // current object
super.field / super.method() / super()          // parent access
```

**Rules that ALWAYS hold**
- Return type alone ≠ valid overload.
- Constructors: never inherited, never overridden, freely overloaded.
- `static`/`private`/`final` methods → cannot be (truly) overridden.
- Overriding: same/narrower checked exceptions, same/wider access, same/covariant return type.
- Fields & static methods → resolved by **reference type** (compile-time).
- Overridden instance methods → resolved by **object type** (runtime).
- `final` on a reference ≠ immutable object.
- Interface fields → implicitly `public static final`.
- `abstract` + `final`/`private`/`static` on same member → always illegal (contradiction).

**Traps to say out loud in your head before answering:** "Is this a static/private/final member? → then it's NOT true runtime polymorphism."

**Most important 10 interview questions:**
1. 4 pillars — 30-sec answer for each.
2. Overloading vs Overriding table.
3. Abstract class vs Interface table.
4. `Animal a = new Dog(); a.sound();` — trace the output.
5. `==` vs `.equals()` with the String pool example.
6. Why can't static/private/final methods be overridden?
7. Constructor execution order in inheritance.
8. How to build an immutable class.
9. Composition vs Inheritance — when to use which.
10. Diamond problem — why Java disallows multiple class inheritance.

**Important code patterns to have ready:** encapsulated `BankAccount`, `Animal`/`Dog` polymorphism, immutable class, multiple-interface implementation, abstract `Shape` hierarchy, `equals()`/`hashCode()` override.

---

## 38. FINAL 24-HOUR REVISION PLAN ⭐

**First Pass (4–5 hrs) — Core Concepts**
- Sections 1–3: Intro, Class/Object, Four Pillars overview.
- Sections 4–10: Encapsulation, Inheritance, Polymorphism, Overloading vs Overriding, Abstraction, Interfaces, Abstract vs Interface.
- Write out (by hand, not copy-paste) the `BankAccount`, `Animal/Dog`, and `Shape` examples from memory.

**Second Pass (3–4 hrs) — Java-Specific Rules**
- Sections 11–23: Constructors, `this`, `super`, Access modifiers, `static`, `final`, `Object` class, `==` vs `.equals()`, Immutability, Association/Aggregation/Composition, Coupling/Cohesion, Upcasting/Downcasting, Dynamic Dispatch.
- Focus especially on Sections 16 (`final`), 18 (`==` vs `.equals()`), and 22–23 (casting/dispatch) — these generate the most output-based questions.

**Third Pass (3–4 hrs) — Interview Questions**
- Section 24: All 33 Interview Traps — read twice.
- Section 26: Top 50 Infosys Questions — read once fully, then self-test by covering answers.
- Section 30: Mini system-design questions — practice sketching each verbally in under 2 minutes.

**Fourth Pass (2–3 hrs) — Coding/Output Questions**
- Section 25: All 30 output-based questions — attempt WITHOUT looking at the answer first, then check.
- Section 29: Pick 8–10 of the 20 coding questions and actually type/run them if possible (or trace through mentally).
- Section 31: Skim the 30 common mistakes once.

**Final Revision (1–2 hrs, night before / morning of) — Cheat Sheet + Rapid Fire**
- Section 37: Read the one-page cheat sheet twice.
- Section 27: Do the full 50-question Rapid-Fire round out loud.
- Section 28: Practice the 30-second "explain to interviewer" answers for all four pillars + `this`/`super`/`static`/`final`/`==` vs `.equals()` — these WILL come up in some form.
- Section 36: Do one full pass of the Mock Interview (all 5 rounds) as a final dress rehearsal.

**Day-of reminders:**
- Use the Point → Explain → Example structure (Section 35).
- If stuck, say what you DO know and reason out loud rather than going silent.
- Expect a follow-up after almost every answer — it's normal, not a sign you're wrong.

---

## 39. SOLID PRINCIPLES 🔴🔥⭐

**What is SOLID?** Five design principles for writing OOP code that's easy to maintain, extend, and test. Each letter is a separate principle — together they guide *how* to use the four pillars well, not just *that* you used them. Increasingly asked even in service-based company interviews once you can already explain the four pillars confidently.

### S — Single Responsibility Principle (SRP)
**Simple explanation:** A class should have only ONE reason to change — i.e., it should do exactly one job.
**Why:** A class doing multiple unrelated things becomes fragile — a change for one reason risks breaking unrelated functionality (this is the same idea as "high cohesion," Section 21).

❌ **Bad (violates SRP):**
```java
class Invoice {
    void calculateTotal() { /* ... */ }
    void saveToDatabase() { /* ... */ }   // unrelated responsibility
    void printInvoice() { /* ... */ }      // another unrelated responsibility
}
```
✅ **Good (SRP applied):**
```java
class Invoice { void calculateTotal() { /* ... */ } }
class InvoiceRepository { void save(Invoice inv) { /* ... */ } }
class InvoicePrinter { void print(Invoice inv) { /* ... */ } }
```
**Interview Q:** *"Why split `Invoice` into three classes — isn't that more code?"* → "Yes, but now a change to how invoices are printed can't accidentally break how they're saved or calculated — each class has one reason to change, which makes testing and maintenance much easier."

### O — Open/Closed Principle (OCP)
**Simple explanation:** Classes should be **open for extension, but closed for modification** — you should be able to add new behavior without editing existing, tested code.
**Why:** Editing working code to add a new case risks breaking it; extending it (e.g., via a new subclass) doesn't touch what already works.

❌ **Bad (must modify existing method for every new shape):**
```java
class AreaCalculator {
    double calculate(Object shape) {
        if (shape instanceof Circle c) return Math.PI * c.r * c.r;
        if (shape instanceof Square s) return s.side * s.side;
        // adding Triangle means editing this method again
        return 0;
    }
}
```
✅ **Good (OCP applied — uses abstraction, Section 8):**
```java
abstract class Shape { abstract double area(); }
class Circle extends Shape { double r; double area(){ return Math.PI*r*r; } }
class Square extends Shape { double side; double area(){ return side*side; } }
// Adding Triangle later = just a new class, zero changes to existing code
```
**Interview Q:** *"How does OCP relate to polymorphism?"* → "Runtime polymorphism is exactly what makes OCP possible — each new subclass just plugs into existing code that calls `shape.area()`, without that calling code needing to change."

### L — Liskov Substitution Principle (LSP)
**Simple explanation:** A subclass object should be usable anywhere its superclass is expected, without breaking the program's correctness.
**Why:** This is what makes polymorphism actually *trustworthy* — if substituting a subclass changes expected behavior, the inheritance hierarchy is badly designed (violates the true IS-A relationship from Section 5).

❌ **Bad (classic LSP violation — the "Square extends Rectangle" trap):**
```java
class Rectangle {
    protected int width, height;
    void setWidth(int w) { width = w; }
    void setHeight(int h) { height = h; }
    int area() { return width * height; }
}
class Square extends Rectangle {
    @Override void setWidth(int w) { width = w; height = w; }   // forces both — breaks expectations
    @Override void setHeight(int h) { width = h; height = h; }
}
// Code expecting "setWidth shouldn't affect height" silently breaks for Square
```
**Why this violates LSP:** Any code written against `Rectangle` (assuming width/height are independent) gets WRONG results if a `Square` is substituted — even though `Square` "IS-A" `Rectangle` mathematically, it's not a valid substitute *behaviorally*.
**Interview Q:** *"Isn't a square mathematically a rectangle? Why is this wrong in OOP?"* → "Mathematically yes, but LSP is about behavioral substitutability, not just categorical truth. Since `Square` changes the contract of `setWidth`/`setHeight`, it breaks code that correctly relies on `Rectangle`'s behavior — so it shouldn't be modeled with inheritance here."

### I — Interface Segregation Principle (ISP)
**Simple explanation:** Don't force a class to implement methods it doesn't need — prefer several small, specific interfaces over one large, "fat" interface.
**Why:** A bloated interface forces unrelated implementers to write empty/dummy method bodies, which is error-prone and confusing.

❌ **Bad (fat interface):**
```java
interface Worker {
    void work();
    void eat();       // a Robot worker doesn't eat!
}
class RobotWorker implements Worker {
    public void work() { System.out.println("Working"); }
    public void eat() { /* forced to implement, but meaningless */ }
}
```
✅ **Good (segregated interfaces):**
```java
interface Workable { void work(); }
interface Eatable { void eat(); }
class HumanWorker implements Workable, Eatable { /* both make sense */ }
class RobotWorker implements Workable { /* only implements what it needs */ }
```
**Interview Q:** *"How does ISP relate to multiple interfaces in Java (Section 9)?"* → "Java's support for implementing multiple interfaces is exactly what makes ISP practical — a class only implements the small, specific interfaces relevant to it, instead of being forced into one giant interface."

### D — Dependency Inversion Principle (DIP)
**Simple explanation:** High-level code should depend on **abstractions** (interfaces), not on concrete/low-level implementations directly.
**Why:** This is the formal name for the "loose coupling via interfaces" idea from Section 21 — it lets you swap implementations freely and makes unit testing possible (via mocks).

❌ **Bad (tight coupling — depends directly on a concrete class):**
```java
class MySQLDatabase { void save(String data) { /* ... */ } }
class UserService {
    private MySQLDatabase db = new MySQLDatabase(); // hardcoded — can't swap or mock
}
```
✅ **Good (DIP applied — depends on an abstraction):**
```java
interface Database { void save(String data); }
class MySQLDatabase implements Database { public void save(String data) { /* ... */ } }
class UserService {
    private Database db; // depends on the INTERFACE
    UserService(Database db) { this.db = db; }  // injected — this is "Dependency Injection"
}
```
**Interview Q:** *"What's the difference between Dependency Inversion and Dependency Injection?"* → "Dependency Inversion is the *principle* — depend on abstractions, not concretions. Dependency Injection is one common *technique* to achieve it — passing in the dependency (often via constructor) instead of creating it inside the class."

**🔥 Quick summary table**

| Letter | Principle | One-line rule |
|---|---|---|
| S | Single Responsibility | One class, one reason to change |
| O | Open/Closed | Open for extension, closed for modification |
| L | Liskov Substitution | Subclasses must be truly substitutable for their parent |
| I | Interface Segregation | Prefer many small interfaces over one fat one |
| D | Dependency Inversion | Depend on interfaces, not concrete classes |

**⭐ 30-second interview answer:** "SOLID is five design principles for writing maintainable OOP code — Single Responsibility means each class does one job; Open/Closed means I extend behavior with new classes rather than editing existing ones; Liskov Substitution means subclasses must behave correctly wherever their parent is expected; Interface Segregation means small, focused interfaces instead of one bloated one; and Dependency Inversion means depending on interfaces rather than concrete implementations, which keeps code loosely coupled and testable."

---

## 40. DESIGN PATTERNS: SINGLETON & FACTORY 🔴🔥⭐

**What is a design pattern?** A reusable, proven solution to a common design problem — not a piece of code you copy-paste, but a *template* for how to structure classes to solve a recurring problem. Patterns are usually grouped into three categories: **Creational** (object creation — Singleton, Factory, Builder), **Structural** (composing classes — Adapter, Decorator), and **Behavioral** (object interaction — Strategy, Observer). Infosys-level interviews mainly focus on **Singleton** and **Factory**, both Creational.

### Singleton Pattern

**Simple explanation:** Ensures a class has **exactly one instance** throughout the application, and provides one global point of access to it.

**Why:** Useful for things that should logically exist only once — a configuration manager, a logging service, a database connection pool.

**How (basic lazy version — introduced earlier in Section 29, Q11):**
```java
class Singleton {
    private static Singleton instance;
    private Singleton() { }   // private constructor blocks external `new`
    public static Singleton getInstance() {
        if (instance == null) instance = new Singleton();
        return instance;
    }
}
```
**Explanation:** The constructor is `private`, so no other class can call `new Singleton()` — the ONLY way to get an instance is through `getInstance()`, which creates it once and reuses it forever after.

**⚠️ Problem — not thread-safe:** If two threads call `getInstance()` at the exact same time, both could see `instance == null` and create TWO separate objects, breaking the "only one instance" guarantee.

**Fix 1 — synchronized method (simple, but slower — locks on every call):**
```java
public static synchronized Singleton getInstance() {
    if (instance == null) instance = new Singleton();
    return instance;
}
```

**Fix 2 — Double-checked locking (faster — only locks the first time):**
```java
class Singleton {
    private static volatile Singleton instance;
    private Singleton() { }
    public static Singleton getInstance() {
        if (instance == null) {                  // 1st check — avoids locking on every call
            synchronized (Singleton.class) {
                if (instance == null) {            // 2nd check — avoids a race inside the lock
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```
`volatile` prevents a subtle JVM optimization/reordering issue that could otherwise let another thread see a half-constructed object.

**Fix 3 — Eager initialization (simplest thread-safe option, if the object is cheap to create):**
```java
class Singleton {
    private static final Singleton instance = new Singleton(); // created at class-load time
    private Singleton() { }
    public static Singleton getInstance() { return instance; }
}
```
Trade-off: the instance is created even if never used, but class loading in Java is already thread-safe by the JVM, so no extra locking is needed.

**Fix 4 — Enum Singleton (considered the most robust, "interview-impressive" answer):**
```java
enum Singleton {
    INSTANCE;
    void doSomething() { System.out.println("Working..."); }
}
// usage: Singleton.INSTANCE.doSomething();
```
**Why this is considered best:** Java guarantees enum values are instantiated exactly once, thread-safely, by the JVM itself — and it's automatically protected against a common Singleton-breaking trick: **serialization/deserialization** (which can otherwise create a second instance of a regular class) and **reflection** (which can otherwise call a private constructor directly).

**🔥 Interview Q&A**
- **Q: Why is the constructor private in a Singleton?** A: To prevent any external code from creating additional instances with `new`.
- **Q: What's wrong with the basic lazy version in a multi-threaded app?** A: A race condition can create two instances if two threads call `getInstance()` simultaneously before the first instance is assigned.
- **Q: Which Singleton implementation would you recommend and why?** A: Enum-based — it's concise, thread-safe by default, and immune to reflection/serialization attacks that can break other approaches.
- **⚠️ Follow-up trap:** *"Can reflection break a normal Singleton?"* → Yes — `Constructor.setAccessible(true)` can bypass a `private` constructor and create a second instance; this is a known weakness of the classic pattern (and one more reason the enum version is preferred).

### Factory Pattern

**Simple explanation:** Instead of the client code calling `new` directly on a concrete class, a separate "factory" method/class decides WHICH concrete class to instantiate and returns it — usually through a common interface/abstract type.

**Why:** Decouples "what object do I need" from "how exactly is it constructed" — the client code depends only on an abstraction (this directly applies the **Dependency Inversion** and **Open/Closed** principles from Section 39).

**Simple Factory (not a full GoF pattern, but the most commonly taught starting point):**
```java
interface Shape { void draw(); }
class Circle implements Shape { public void draw(){ System.out.println("Drawing Circle"); } }
class Square implements Shape { public void draw(){ System.out.println("Drawing Square"); } }

class ShapeFactory {
    static Shape getShape(String type) {
        if (type.equalsIgnoreCase("CIRCLE")) return new Circle();
        if (type.equalsIgnoreCase("SQUARE")) return new Square();
        throw new IllegalArgumentException("Unknown shape: " + type);
    }
}
// usage:
Shape s = ShapeFactory.getShape("CIRCLE");
s.draw();
```
**Explanation:** The client (`usage` code) never writes `new Circle()` directly — it just asks the factory for a `"CIRCLE"` and gets back something it can use polymorphically via the `Shape` interface. Adding a new shape means editing the factory (and adding a class) — but calling code never changes.

**Factory Method pattern (a step further — each subclass decides what to create, via overriding):**
```java
abstract class Dialog {
    abstract Button createButton();               // factory method — subclasses decide the concrete type
    void render() { Button b = createButton(); b.render(); }
}
interface Button { void render(); }
class WindowsButton implements Button { public void render(){ System.out.println("Windows-style button"); } }
class MacButton implements Button { public void render(){ System.out.println("Mac-style button"); } }

class WindowsDialog extends Dialog { Button createButton(){ return new WindowsButton(); } }
class MacDialog extends Dialog { Button createButton(){ return new MacButton(); } }
```
**Difference from Simple Factory:** Here, object creation logic lives in **subclasses** via overriding (true OOP polymorphism) rather than in one centralized `if/else` method — this follows the Open/Closed Principle even more strictly, since adding a new dialog type needs zero changes to existing classes at all (just a new `Dialog` + `Button` pair).

**🔥 Interview Q&A**
- **Q: Why use a Factory instead of calling `new` directly?** A: It decouples client code from concrete classes — the client only depends on an interface/abstract type, so implementations can be added or swapped without touching client code (Open/Closed + Dependency Inversion).
- **Q: Difference between Simple Factory and Factory Method?** A: Simple Factory centralizes creation logic in one method with conditional branching; Factory Method pushes the decision into subclasses via overriding, so adding a new type requires zero edits to existing code.
- **Q: Where have you seen the Factory pattern in the standard Java library?** A: `Calendar.getInstance()`, `NumberFormat.getInstance()`, and collection factory methods like `List.of(...)` all follow this pattern — the exact concrete class returned is hidden from the caller.
- **⚠️ Follow-up:** *"What OOP pillar does the Factory pattern lean on most?"* → Abstraction and polymorphism — the client only ever talks to the abstract/interface type, never the concrete class.

**⭐ 30-second interview answer — Design Patterns:** "A design pattern is a proven, reusable solution to a common design problem — not code you copy, but a structural template. Singleton ensures a class has exactly one instance, useful for things like configuration or logging — done via a private constructor and a static access method, ideally implemented as an enum for thread-safety. Factory decouples object creation from the client code — instead of calling `new` on a concrete class directly, a factory method returns an object through a common interface, so the calling code stays independent of exactly which implementation is used."

---

## 42. EXCEPTION HANDLING 🟡🔥⭐

**What is an exception?** An event that disrupts the normal flow of a program — e.g., dividing by zero, accessing an invalid array index, a file not found. Java lets you **catch** these and handle them gracefully instead of the program crashing outright.

**Exception hierarchy**
```text
Throwable
   ├── Error              (serious JVM-level problems — e.g., OutOfMemoryError, StackOverflowError)
   │                        Not meant to be caught/handled by application code.
   └── Exception
         ├── Checked Exceptions      (must be handled or declared — e.g., IOException, SQLException)
         └── RuntimeException (Unchecked)
                                (not forced by compiler — e.g., NullPointerException,
                                 ArrayIndexOutOfBoundsException, ArithmeticException,
                                 ClassCastException, IllegalArgumentException)
```

**Checked vs Unchecked (⭐ classic interview distinction)**

| Checked Exception | Unchecked (Runtime) Exception |
|---|---|
| Checked by the **compiler** at compile time | NOT checked by compiler |
| Must be handled (`try/catch`) or declared (`throws`) — else compile error | No such requirement — program compiles fine, may fail at runtime |
| Represents recoverable, expected conditions (e.g., file missing) | Represents programming bugs (e.g., null access, bad array index) |
| Examples: `IOException`, `SQLException`, `ClassNotFoundException` | Examples: `NullPointerException`, `ArithmeticException`, `ArrayIndexOutOfBoundsException` |

**try-catch-finally**
```java
try {
    int result = 10 / 0;             // throws ArithmeticException
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero: " + e.getMessage());
} finally {
    System.out.println("This always runs — cleanup code goes here");
}
```
**Explanation:** `try` holds risky code. `catch` runs only if a matching exception is thrown. `finally` runs **always** — whether an exception occurred or not, and even if the `try`/`catch` has a `return` statement — used for cleanup (closing files, releasing connections).

**Multiple catch blocks & multi-catch**
```java
try {
    // risky code
} catch (ArithmeticException | NullPointerException e) {   // multi-catch (Java 7+)
    System.out.println("Arithmetic or Null error: " + e.getMessage());
} catch (Exception e) {                                       // general catch — must come LAST
    System.out.println("Some other error: " + e.getMessage());
}
```
**⚠️ Trap:** Catch blocks are checked top-to-bottom — a **more specific** exception type must be caught BEFORE a more general one (e.g., `ArithmeticException` before `Exception`), otherwise it's a compile error (unreachable catch block).

**`throw` vs `throws` (⚠️ commonly confused)**

| `throw` | `throws` |
|---|---|
| Used INSIDE a method body to actually raise an exception | Used in a method SIGNATURE to declare it might throw a checked exception |
| `throw new IllegalArgumentException("bad input");` | `void readFile() throws IOException { ... }` |
| Followed by a single exception instance | Can list multiple exception types, comma-separated |

**try-with-resources (Java 7+)** — auto-closes resources implementing `AutoCloseable`, no need for a manual `finally` block:
```java
try (FileReader fr = new FileReader("data.txt")) {
    // use fr
} catch (IOException e) {
    System.out.println("File error: " + e.getMessage());
}
// fr.close() is called automatically, even if an exception occurs
```

**Custom exceptions** — extend `Exception` (checked) or `RuntimeException` (unchecked):
```java
class InsufficientBalanceException extends Exception {
    public InsufficientBalanceException(String message) { super(message); }
}
class BankAccount {
    private double balance;
    void withdraw(double amt) throws InsufficientBalanceException {
        if (amt > balance) throw new InsufficientBalanceException("Not enough balance!");
        balance -= amt;
    }
}
```
**Why custom exceptions:** Gives calling code a specific, meaningful type to catch, instead of a generic `Exception` — makes error handling more precise and self-documenting.

**Exceptions + Overriding (cross-reference to Section 6/24):** An overriding method cannot throw a **broader** checked exception than the parent method's declared exceptions — it can throw the same, a narrower one, or none at all. This preserves substitutability (Liskov Substitution, Section 39) — code that catches the parent's exception type must remain safe for any subclass.

**🔥 Interview Q&A**
- **Q: Difference between `Exception` and `Error`?** A: `Exception` represents conditions an application might reasonably handle (bad input, missing file); `Error` represents serious JVM-level problems (out of memory, stack overflow) that applications typically shouldn't try to catch/recover from.
- **Q: Difference between checked and unchecked exceptions?** See table above.
- **Q: Does `finally` always execute?** A: Almost always — even if `try`/`catch` has a `return`. The only exceptions: `System.exit()` is called, or the JVM crashes/is killed.
- **Q: Can you have `try` without `catch`?** ✅ Yes — `try` with just a `finally` block is valid, useful purely for guaranteed cleanup.
- **Q: Can a `catch` block catch multiple exception types?** ✅ Yes, using multi-catch (`|`), since Java 7.
- **⚠️ Q: What's wrong with `catch (Exception e) {}` (empty catch block)?** A: It silently swallows ALL exceptions, including bugs you didn't anticipate — makes debugging very difficult. Always log or handle meaningfully.

---

## 43. COLLECTIONS FRAMEWORK BASICS 🟡🔥⭐

**What is the Collections Framework?** A unified set of interfaces and classes (`java.util`) for storing and manipulating groups of objects — arrays, but resizable and with built-in useful operations.

**Core hierarchy (simplified)**
```text
Collection (interface)
   ├── List   — ordered, allows duplicates       → ArrayList, LinkedList
   ├── Set    — no duplicates                     → HashSet, LinkedHashSet, TreeSet
   └── Queue  — FIFO processing                    → LinkedList, PriorityQueue

Map (interface — separate hierarchy, not a Collection)
   → HashMap, LinkedHashMap, TreeMap
```

**List implementations**

| `ArrayList` | `LinkedList` |
|---|---|
| Backed by a dynamic (resizable) array | Backed by a doubly-linked list |
| Fast random access (`get(i)` is O(1)) | Slow random access (O(n) — must traverse) |
| Slow insert/delete in the middle (O(n) — shifts elements) | Fast insert/delete at ends/middle once positioned (O(1) at known node) |
| Use when you mostly READ by index | Use when you frequently INSERT/DELETE |

**Set implementations**

| `HashSet` | `LinkedHashSet` | `TreeSet` |
|---|---|---|
| No guaranteed order | Maintains insertion order | Sorted order (natural or via `Comparator`) |
| Backed by a `HashMap` internally | Backed by a `HashMap` + linked list | Backed by a Red-Black Tree |
| O(1) average add/contains | O(1) average add/contains | O(log n) add/contains |

**Map implementations**

| `HashMap` | `LinkedHashMap` | `TreeMap` |
|---|---|---|
| No guaranteed order | Maintains insertion order | Sorted by key |
| Allows one `null` key, multiple `null` values | Same as HashMap | No `null` keys (throws `NullPointerException`) |
| O(1) average get/put | O(1) average get/put | O(log n) get/put |

```java
List<String> names = new ArrayList<>();
names.add("Akshat");
names.add("Priya");
System.out.println(names.get(0));   // "Akshat"

Map<String, Integer> marks = new HashMap<>();
marks.put("Akshat", 90);
marks.put("Priya", 85);
System.out.println(marks.get("Akshat"));   // 90
```

**Iterating & `Iterator`**
```java
Iterator<String> it = names.iterator();
while (it.hasNext()) {
    String name = it.next();
    if (name.equals("Priya")) it.remove();   // safe removal DURING iteration
}
```
**⚠️ Trap:** Removing from a `List` directly inside a for-each loop (`for (String n : names) { names.remove(n); }`) throws `ConcurrentModificationException` — must use `Iterator.remove()` instead, which safely updates the collection's internal state as you go.

**`Comparable` vs `Comparator` (⭐ frequently confused)**

| `Comparable` | `Comparator` |
|---|---|
| Defines the object's **natural/default** ordering | Defines a **custom/external** ordering |
| Implemented BY the class itself: `class Student implements Comparable<Student>` | A separate class/lambda, passed IN to a sort method |
| One method: `compareTo(T other)` | One method: `compare(T a, T b)` |
| `Collections.sort(list)` uses it automatically | `Collections.sort(list, comparator)` — must pass explicitly |

```java
class Student implements Comparable<Student> {
    String name; int marks;
    public int compareTo(Student other) { return this.marks - other.marks; } // natural order: by marks
}
// Custom order — sort by name instead, without changing the Student class:
Collections.sort(studentList, (a, b) -> a.name.compareTo(b.name));
```

**🔥 Interview Q&A**
- **Q: Difference between `ArrayList` and `LinkedList`?** See table above — random access speed vs insert/delete speed.
- **Q: Why is `HashMap` not thread-safe, and what's the alternative?** A: Multiple threads modifying it concurrently can corrupt its internal structure; use `ConcurrentHashMap` (or `Collections.synchronizedMap()`) for thread-safe access.
- **Q: How does `HashMap` internally decide where to store a key?** A: It calls `hashCode()` on the key to determine a bucket, then uses `equals()` to check for an exact match within that bucket — this is exactly why the `equals()`/`hashCode()` contract (Section 18) matters for custom key objects.
- **Q: Can a `List` contain duplicate elements? Can a `Set`?** A: `List` — yes, freely. `Set` — no, duplicates (per `equals()`/`hashCode()`) are silently ignored on `add()`.
- **Q: What does `Collections.unmodifiableList()` do?** A: Returns a read-only *view* of a list — attempts to modify it throw `UnsupportedOperationException`; useful for exposing internal collections safely (relates to defensive copying, Section 19).

---

## 44. MULTITHREADING BASICS 🟡🔥

**Process vs Thread**

| Process | Thread |
|---|---|
| An independent running program with its own memory space | A lightweight unit of execution WITHIN a process, sharing its memory |
| Heavyweight — creating one is expensive | Lightweight — creating one is cheap |
| Processes don't share memory directly | Threads of the same process share heap memory |

**What is multithreading?** Running multiple threads concurrently within a single program — e.g., one thread handling UI, another downloading data — to make better use of CPU and improve responsiveness.

**Creating a thread — two ways**

**1. Extending `Thread`:**
```java
class MyThread extends Thread {
    public void run() { System.out.println("Thread running: " + Thread.currentThread().getName()); }
}
new MyThread().start();   // start(), NOT run() directly — see trap below
```

**2. Implementing `Runnable` (⭐ generally preferred):**
```java
class MyTask implements Runnable {
    public void run() { System.out.println("Task running"); }
}
new Thread(new MyTask()).start();
// or, with a lambda since Runnable is a functional interface:
new Thread(() -> System.out.println("Task running")).start();
```

**Why `Runnable` is generally preferred over extending `Thread`:** Java doesn't support multiple class inheritance (Section 5) — if your class already extends something else, it can't also extend `Thread`. Implementing `Runnable` keeps that class free to extend another class, and cleanly separates "the task" (`Runnable`) from "the mechanism that runs it" (`Thread`) — better design (relates to composition-over-inheritance, Section 20).

**⚠️ `start()` vs `run()` — classic trap:**

| `start()` | `run()` |
|---|---|
| Creates a NEW thread and calls `run()` on it, asynchronously | Just a normal method call — runs on the CURRENT thread, no new thread created |
| Correct way to begin concurrent execution | Calling it directly defeats the entire purpose of multithreading |

**Thread lifecycle (states)**
```text
NEW → RUNNABLE → RUNNING → (BLOCKED / WAITING / TIMED_WAITING) → TERMINATED
```
- **NEW** — thread object created, `start()` not yet called.
- **RUNNABLE** — eligible to run, waiting for CPU (thread scheduler decides).
- **BLOCKED/WAITING** — paused, e.g., waiting for a lock or `wait()`/`join()`.
- **TERMINATED** — `run()` has finished.

**`synchronized` keyword** — ensures only ONE thread can execute a block/method on a given object at a time, preventing race conditions on shared data.
```java
class Counter {
    private int count = 0;
    synchronized void increment() { count++; }   // only one thread at a time can run this
}
```
**Why it's needed:** `count++` is actually three steps internally (read, increment, write) — without synchronization, two threads could interleave these steps and lose an update (a **race condition**), leaving `count` lower than expected.

**`wait()`, `notify()`, `notifyAll()` (from `Object`, Section 17)** — used for inter-thread communication: a thread calls `wait()` to pause and release its lock until another thread calls `notify()`/`notifyAll()` on the same object to wake it up. Must be called from within a `synchronized` block.

**🔥 Interview Q&A**
- **Q: `Runnable` vs `Thread` — which is better and why?** A: `Runnable` — it avoids Java's single-inheritance limitation and separates the task from the execution mechanism.
- **Q: What happens if you call `run()` instead of `start()`?** A: The code executes normally on the CURRENT thread — no new thread is actually created, so you get no concurrency benefit at all.
- **Q: What is a race condition?** A: A bug where multiple threads access/modify shared data concurrently without proper synchronization, causing unpredictable results depending on execution timing.
- **Q: What does `synchronized` actually do?** A: Acquires a lock on the object (or class, for static methods) before entering the block, and releases it on exit — ensuring only one thread executes that critical section at a time.
- **Q: Is `ArrayList` thread-safe? What would you use instead?** A: No — use `Collections.synchronizedList()` or `CopyOnWriteArrayList` for thread-safe alternatives (ties back to Section 43).

---

## 45. Final Quality Checklist ✅

- [x] Classes and Objects (§2)
- [x] Four pillars (§3)
- [x] Encapsulation (§4)
- [x] Inheritance (§5)
- [x] Polymorphism (§6)
- [x] Abstraction (§8)
- [x] Interfaces (§9)
- [x] Abstract classes (§8, §10)
- [x] Constructors (§11)
- [x] `this` (§12)
- [x] `super` (§13)
- [x] `static` (§15)
- [x] `final` (§16)
- [x] Access modifiers (§14)
- [x] Overloading (§6.1, §7)
- [x] Overriding (§6.2, §7)
- [x] Dynamic method dispatch (§23)
- [x] Upcasting/downcasting (§22)
- [x] Object class (§17)
- [x] equals/hashCode (§18)
- [x] == vs equals (§18)
- [x] Immutability (§19)
- [x] Association/Aggregation/Composition (§20)
- [x] Coupling/Cohesion (§21)
- [x] Common traps — 33 (§24)
- [x] 50+ interview questions (§26)
- [x] 30 output questions (§25)
- [x] 20 coding questions (§29)
- [x] Rapid-fire round — 50 (§27)
- [x] Mock interview — 50 questions + answer key (§36)
- [x] Interview answer templates (§28, §35)
- [x] One-page cheat sheet (§37)
- [x] 24-hour revision plan (§38)
- [x] SOLID principles (§39)
- [x] Design patterns — Singleton, Factory (§40)
- [x] Exception handling (§42)
- [x] Collections framework basics (§43)
- [x] Multithreading basics (§44)

**Good luck with your Infosys interview!** 🚀
