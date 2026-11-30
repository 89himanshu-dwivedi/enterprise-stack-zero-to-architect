# LLD Mastery — Phase 0: OOP Fundamentals
## English Visual Notes | 80% Visual · 20% Theory

> **Study order:** Diagram → concise explanation → code → interview cue. Mermaid diagrams render in GitHub and compatible Markdown viewers.

## 1. Full LLD Roadmap

```mermaid
flowchart LR
 P0["Phase 0<br/>OOP atoms"] --> P1["Phase 1<br/>SOLID rules"]
 P1 --> P2["Phase 2<br/>UML language"]
 P2 --> P3["Phase 3<br/>Design Patterns"]
 P3 --> P4["Phase 4<br/>LLD Problems"]
 P4 --> P5["Phase 5<br/>DI / DDD / CQRS"]
 P5 --> P6["Phase 6<br/>Interview Prep"]
 style P0 fill:#2e7d32,color:#fff
```

## 2. Four OOP Pillars — A PIE

```mermaid
mindmap
 root((OOP))
  Encapsulation
   Protect state
   private + methods
  Abstraction
   Hide complexity
   Show essentials
  Inheritance
   IS-A
   parent to child
  Polymorphism
   One contract
   Many behaviours
```

| Pillar | Recall |
|---|---|
| Encapsulation | Protect data/state |
| Abstraction | Expose WHAT; hide HOW |
| Inheritance | Genuine IS-A relationship |
| Polymorphism | Same call, different behaviour |

## 3. Class & Object

```mermaid
flowchart LR
 BP["Class = blueprint"] --> O1["Object 1"]
 BP --> O2["Object 2"]
 BP --> O3["Object 3"]
```

A **class** is a blueprint that groups state and behaviour. An **object** is an instance of that class. Examples: User, Order, Payment.

```mermaid
classDiagram
 class Car {
  -String color
  -int speed
  +accelerate()
  +brake()
 }
```

```mermaid
flowchart LR
 REF["Reference variable"] --> HEAP["Heap object"]
 META["Class metadata / methods"] -.-> HEAP
```

**Interview cue:** Class vs object = blueprint vs instance. The memory diagram is conceptual; exact allocation/reference details depend on the runtime.

## 4. Encapsulation

```mermaid
flowchart LR
 U["Outside caller"] --> M{"Public method?"}
 M -->|deposit| V["Validate amount"]
 M -->|withdraw| W["Check balance"]
 V --> B["Private balance updated"]
 W --> B
 U -.->|direct write| X["Blocked"]
 style B fill:#e8f5e9,stroke:#2e7d32
 style X fill:#ffebee,stroke:#c62828
```

- Keep internal state private and mutate it through controlled methods.
- Enforce invariants, such as preventing invalid balance changes.
- Blindly generating getters/setters does not automatically provide meaningful encapsulation.

### Encapsulation vs Abstraction

| Abstraction | Encapsulation |
|---|---|
| Hides complexity | Protects internal data/state |
| Design / contract | Implementation / access control |
| What does it do? | How is state protected? |
| Interface / abstract class | Private fields + methods |

## 5. Abstraction

```mermaid
classDiagram
 class PaymentMethod {
  <<interface>>
  +pay(amount)
 }
 class CreditCard
 class UPI
 class PayPal
 PaymentMethod <|.. CreditCard
 PaymentMethod <|.. UPI
 PaymentMethod <|.. PayPal
```

The caller knows the `pay()` contract; the gateway's internal implementation remains hidden.

```mermaid
flowchart TD
 A["Need to hide HOW?"] -->|No| C["Concrete class"]
 A -->|Yes| B{"Multiple implementations?"}
 B -->|Yes| I["Interface"]
 B -->|No, shared code/state| AC["Abstract class"]
```

## 6. Inheritance

```mermaid
classDiagram
 class Animal {
  #String name
  +eat()
  +sleep()
 }
 class Dog { +bark() }
 class Cat { +meow() }
 Animal <|-- Dog
 Animal <|-- Cat
```

Consider inheritance when a genuine **IS-A** relationship exists.

### Inheritance vs Composition

```mermaid
flowchart TD
 Q["Relationship?"] -->|IS-A| I["Inheritance"]
 Q -->|HAS-A| C["Composition"]
```

```mermaid
classDiagram
 class Car
 class Engine
 Car *-- Engine : has-a
```

**Favor composition over inheritance.** Do not inherit merely to reuse a method. The source's Stack-extends-ArrayList example shows how inherited operations can violate Stack semantics.

## 7. Polymorphism

```mermaid
flowchart TB
 P["Polymorphism"] --> O["Overloading<br/>Compile-time"]
 P --> R["Overriding<br/>Runtime"]
 O --> O1["Same name<br/>different parameters"]
 R --> R1["Same signature<br/>subtype behaviour"]
```

- A common contract/type lets callers process different object types uniformly.
- Polymorphism can replace large type-based `if/else` or `switch` structures and improve extensibility.

| Aspect | Overloading | Overriding |
|---|---|---|
| Resolution | Compile-time | Runtime dispatch |
| Signature | Same name, different parameters | Same signature |
| Inheritance | Not required | Normally requires a subtype relationship |

## 8. Master Decision Tree

```mermaid
flowchart TD
 A["Model a thing"] --> B["Class: data + behaviour"]
 B --> C["Protect state?"]
 C -->|Yes| D["Encapsulation"]
 B --> E["Hide implementation?"]
 E -->|Yes| F["Abstraction"]
 B --> G["True IS-A?"]
 G -->|Yes| H["Inheritance"]
 G -->|No| I["Composition"]
 B --> J["Same operation, different behaviour?"]
 J -->|Yes| K["Polymorphism"]
```

## 9. Interview Mode

| Question | Core answer |
|---|---|
| Public password field? | Encapsulation failure; private state, validation and secure hashing; no raw password getter |
| `if dog / else cat`? | Common contract with polymorphic overrides |
| Why composition? | Less rigid coupling, replaceable components, and no accidental exposure of the parent API |

**Red flags:** everything public · inheritance only for reuse · repeated type-switches · deep hierarchies · blind getters/setters.

## 10. Salesforce + AI Connections

```mermaid
flowchart LR
 subgraph Salesforce
  A["Apex interface"] --> B["Payment / ERP adapter"]
  C["Encapsulated service"] --> D["Business validation"]
 end
 subgraph AI
  E["LLMProvider contract"] --> F["Provider A"]
  E --> G["Provider B"]
 end
```

- **Salesforce:** Apex interfaces can define integration contracts; encapsulated services can handle validation and orchestration.
- **AI Engineering:** An `LLMProvider` abstraction can hide provider-specific request/response details.
- **LLD:** Composition can make gateways, repositories, and services easier to replace and test.

> These are additional application examples, not replacements for the original source.

## 11. Original Source — Preserved

The complete original Phase 0 source supplied by the user is preserved verbatim below. Original code, wording, order, and source details have not intentionally been edited.

```text
Phase 0: OOP Fundamentals
80% Visual · 20% Text — Learn the atoms of design through diagrams, UML, decision trees & interview scenarios.

🗺️ The Full Journey Map
PHASE 0
OOP
(atoms)
PHASE 1
SOLID
(rules)
PHASE 2
UML
(language)
PHASE 3
Design Patterns
(recipes)
PHASE 4
LLD Problems
(real systems)
PHASE 5
Advanced LLD
DI / DDD / CQRS
PHASE 6
Interview Prep
(win)
🧭 The 4 Pillars — Big Picture
🧠 Memory hook: A PIE = Abstraction, Polymorphism, Inheritance, Encapsulation.
OOP
Encapsulation
"Hide data"
"Protect state"
getters/setters
Abstraction
"Hide complexity"
"Show essentials"
interfaces
Inheritance
"Reuse code"
"IS-A relation"
parent to child
Polymorphism
"One name"
"Many forms"
override/overload
1️⃣ Class & Object
Problem
Why
Analogy
Visual
Internals
Code
Cost
Interview
Production
STEP 1 — What problem does it solve?
We need to model real-world things in code with both data (state) and behavior (actions) bundled together.

STEP 2 — Why was it invented?
Before OOP, data (structs) and functions lived separately. Functions touched global data everywhere → spaghetti. Classes bind data + behavior into one unit.

STEP 3 — What if we don't use it?
No classes
Global variables everywhere
Any function can corrupt any data
No structure / hard to scale
Spaghetti code
STEP 4 — Real-world analogy
build
build
build
Class = Blueprint
(House design)
Object: House #1
Object: House #2
Object: House #3
Class = cookie cutter. Objects = the cookies. One blueprint → many instances.

STEP 5 — Visual (UML Class Diagram)
Car
- String color
- int speed
+accelerate() : void
+brake() : void
- = private (data), + = public (behavior). Top = fields, bottom = methods.

STEP 6 — Internal working
Class definition
(loaded once in memory)
new Car()
Object allocated on HEAP
Reference (pointer) stored on STACK
STEP 7 — Coding implementation
class Car {
    private String color;      // state
    private int speed;

    public Car(String color) { // constructor
        this.color = color;
        this.speed = 0;
    }
    public void accelerate() { speed += 10; } // behavior
    public void brake()      { speed -= 10; }
}

Car myCar = new Car("Red");   // object (instance)
myCar.accelerate();
STEP 8 — Time/Space impact
Class: loaded once (method area / metaspace).
Object: each new = heap allocation → costs space per instance; garbage-collected when unreferenced.
STEP 9 — Interview questions
"Difference between class and object?" → blueprint vs instance.
"Where are objects stored?" → heap; references on stack.
"Can a class exist without objects?" → yes (static utility classes).
STEP 10 — Production use cases
Every domain model: User, Order, Payment. The foundation of all systems.

2️⃣ Encapsulation
STEP 1 — Problem solved
Stops uncontrolled access to an object's internal data. Protects state integrity.

STEP 2 — Why invented?
To enforce invariants (rules that must always hold). E.g., a bank balance must never go negative silently.

STEP 3 — What if we don't use it?
public balance
account.balance = -99999
Invalid state, no validation
Money disappears, bugs everywhere
STEP 4 — Real-world analogy
💊 Medicine capsule: powder (data) sealed inside a shell — consumed via a defined interface, never the raw powder.
🏧 ATM: you can't reach the vault; you use buttons (public methods) while cash (private data) stays protected.

STEP 5 — Visual
BankAccount (locked)
deposit
withdraw
direct access blocked
- balance (PRIVATE)
Outside code
+ deposit()
+ withdraw()
STEP 6 — Internal working
Private fields + public getters/setters act as gatekeepers that run validation before mutating state.

STEP 7 — Coding
class BankAccount {
    private double balance;   // hidden

    public void deposit(double amt) {
        if (amt <= 0) throw new IllegalArgumentException("Invalid");
        balance += amt;
    }
    public boolean withdraw(double amt) {
        if (amt > balance) return false;   // invariant enforced
        balance -= amt;
        return true;
    }
    public double getBalance() { return balance; } // read-only access
}
STEP 8 — Impact
Negligible runtime cost. Massive maintainability gain. Getters may be JIT-inlined → ~zero overhead.

Encapsulation vs Abstraction (classic trap)
two sides of hiding
ABSTRACTION
Design level
HIDE complexity
'What it does'
Interfaces
ENCAPSULATION
Implementation level
HIDE data
'How it's protected'
private + getters
Aspect	Abstraction	Encapsulation
Hides	Complexity / implementation	Data / internal state
Level	Design (interface)	Implementation (access modifiers)
Question	What does it do?	How is data protected?
Tool	interface, abstract	private, getters/setters
✅ When to use / ❌ When not
✅ Use When	❌ Don't Over-Apply When
State has rules/invariants	Pure data carrier (DTO/record) — public fields OK
You may change internals later	Tiny throwaway script
Multiple callers mutate state	
🔍 Interview clue: "protect data", "validate before set", "no invalid state" → Encapsulation.
⚠️ Common mistake: Generating getters/setters for every field blindly = encapsulation theater (you exposed everything anyway).
3️⃣ Abstraction
STEP 1 — Problem solved
Hides complexity; exposes only what an object does, not how.

STEP 2 — Why invented?
Humans can't hold complexity in their heads. Abstraction lets you use a thing through a simple contract.

STEP 3 — What if we don't use it?
Callers must know every internal detail → tight coupling, impossible to change implementation.

STEP 4 — Real-world analogy
🚗 Driving a car: you use steering + pedals (interface), not fuel injection & transmission (implementation).
🔌 Power socket: plug in → get electricity; you don't model the power grid.

STEP 5 — Visual
«interface»
PaymentMethod
+pay(amount) : void
CreditCard
+pay(amount) : void
UPI
+pay(amount) : void
PayPal
+pay(amount) : void
Caller knows only pay(). The how differs per implementation — invisible to caller.

STEP 6 — Internal working
Achieved via interfaces (pure contract) and abstract classes (partial implementation).

STEP 7 — Coding
interface PaymentMethod {
    void pay(double amount);   // WHAT, not HOW
}
class CreditCard implements PaymentMethod {
    public void pay(double amount) { /* call bank API */ }
}
class UPI implements PaymentMethod {
    public void pay(double amount) { /* call UPI gateway */ }
}

void checkout(PaymentMethod method) { // depends on abstraction
    method.pay(500);
}
STEP 8 — Impact
Virtual dispatch = tiny indirection cost. Pays back hugely in flexibility.

Abstraction Decision Tree
Yes
Yes
No, but shared code
No
Need to hide HOW something works?
Multiple implementations?
Use Interface
Use Abstract Class
Concrete class is fine
STEP 9 — Interview Qs
"Abstract class vs Interface?" → interface = pure contract (multiple inheritance of type); abstract class = shared code + state.
"Real example of abstraction?" → JDBC: same API, many DB drivers.
4️⃣ Inheritance
STEP 1 — Problem solved
Code reuse + modeling IS-A relationships (a Dog IS-A Animal).

STEP 2 — Why invented?
To avoid duplicating shared behavior across related classes.

STEP 3 — What if we don't use it (when appropriate)?
Copy-paste shared logic → change once = change everywhere = bugs.

STEP 4 — Real-world analogy
👨‍👩‍👧 Family genetics: child inherits traits, adds its own.
🐾 Animal taxonomy: Dog & Cat inherit from Mammal inherit from Animal.

STEP 5 — Visual
Animal
# String name
+eat() : void
+sleep() : void
Dog
+bark() : void
Cat
+meow() : void
<|-- = inheritance arrow (points to parent). # = protected.

STEP 6 — Internal working
Child holds parent's fields/methods; method lookup walks up the chain until found. super calls parent version.

STEP 7 — Coding
class Animal {
    protected String name;
    public void eat()   { System.out.println(name + " eats"); }
    public void sleep() { System.out.println(name + " sleeps"); }
}
class Dog extends Animal {       // IS-A Animal
    public void bark() { System.out.println(name + " barks"); }
}
Dog d = new Dog();
d.eat();   // inherited
d.bark();  // own
STEP 8 — Impact
No real runtime cost; deep hierarchies hurt maintainability, not speed.

⚠️ The Big Trap: Inheritance vs Composition
IS-A (Dog is Animal)
HAS-A (Car has Engine)
Relationship type?
Inheritance
Composition (preferred)
Don't force IS-A just to reuse code
🏆 FAANG mantra: "Favor composition over inheritance." Inheritance is rigid (compile-time, tight coupling); composition is flexible (runtime, loose coupling).
Bad inheritance
class Stack extends ArrayList { ... } // Stack IS-NOT-A ArrayList
// exposes add(index), remove(index) -> breaks stack semantics!
Fixed with composition
class Stack {
    private ArrayList<Integer> list = new ArrayList<>(); // HAS-A
    public void push(int x){ list.add(x); }
    public int pop(){ return list.remove(list.size()-1); }
}
✅ When / ❌ When not
✅ Use Inheritance	❌ Avoid
True IS-A relationship	Just to reuse a method (use composition)
Stable base class	Base changes frequently (fragile base class)
Polymorphism needed	Multiple unrelated behaviors (use interfaces)
🔍 Interview clue: "is a type of", "extends/specializes" → inheritance candidate.
⚠️ Mistake: Deep hierarchies (>3 levels), inheriting for reuse not identity.
5️⃣ Polymorphism
STEP 1 — Problem solved
One interface, many behaviors. Write code against a general type; runtime picks the right implementation.

STEP 2 — Why invented?
To eliminate giant if/else/switch on type, and enable extensibility (Open/Closed — Phase 1).

STEP 3 — What if we don't use it?
No polymorphism
if(shape==CIRCLE)...
else if(shape==SQUARE)...
else if(shape==TRIANGLE)...
Add new shape = edit every if/else
Violates Open/Closed, bug-prone
STEP 4 — Real-world analogy
🔘 Single "Play" button works for music, video, podcast — same action name, different result.
🗣️ Word "run": a person runs, an engine runs, a program runs — same verb, context decides meaning.

STEP 5 — Two types (Visual)
Polymorphism
Compile-time (Static)
= Overloading
Runtime (Dynamic)
= Overriding
add(int,int)
add(double,double)
Same name, diff params
Animal a = new Dog()
a.sound() -> bark()
Decided at runtime
STEP 6 — Internal working (runtime)
Each object has a hidden pointer to a vtable (virtual method table). a.sound() looks up the actual object's method at runtime → dynamic dispatch.

Animal a = new Dog()
Dog vtable
sound() -> Dog.bark()
STEP 7 — Coding
class Shape { double area() { return 0; } }
class Circle extends Shape {
    double r;
    double area() { return Math.PI * r * r; }   // OVERRIDE
}
class Square extends Shape {
    double s;
    double area() { return s * s; }
}

// Polymorphic loop -- no if/else on type!
List<Shape> shapes = List.of(new Circle(), new Square());
for (Shape sh : shapes) System.out.println(sh.area());

// Overloading (compile-time)
int add(int a, int b)         { return a + b; }
double add(double a, double b){ return a + b; }
STEP 8 — Time/Space impact
Overriding: one extra pointer indirection (vtable lookup) — negligible, often JIT-optimized.
Overloading: zero runtime cost (resolved at compile time).
Overloading vs Overriding
Aspect	Overloading	Overriding
When resolved	Compile-time	Runtime
Signature	Same name, different params	Same name, same signature
Inheritance	Not required	Required
Also called	Static / ad-hoc	Dynamic / subtype
✅ When / ❌ When not
✅ Use	❌ Don't
Many types share an operation, behavior varies	Behavior identical for all (no need)
You foresee new types being added	Only one type, forever
Replacing switch(type)	Performance-ultra-critical inner loop (rare)
🔍 Interview clue: "behavior depends on object type", "process different types uniformly", "switch on type smell" → Polymorphism (often → Strategy/Factory later).
🌳 Phase 0 Master Decision Tree
Yes
Yes
No, hide it
Yes
Yes
I'm modeling something in code
Does it have data + behavior?
Make a CLASS
Should internal data be protected?
ENCAPSULATION: private fields + methods
Do callers need to know HOW it works?
ABSTRACTION: interface / abstract
Is there a true IS-A relation?
INHERITANCE (else use composition)
Different types share an operation
with different behavior?
POLYMORPHISM: override common method
🎤 Interview Mode — Rapid Fire
Q"You're storing a user's password as a public field. What's wrong, and fix it."

AViolates encapsulation → no validation, no hashing enforced, mutable from anywhere. Make it private, expose setPassword() that hashes + validates strength, never expose a raw getter.

Q"I have if(animal=='dog') bark(); else if(animal=='cat') meow();. Improve it."

AReplace type-switch with polymorphism — Animal base with makeSound() overridden per subclass. Adding Cow needs zero changes to existing code (Open/Closed).

Q"Why favor composition over inheritance?"

AInheritance binds child to parent at compile time (fragile base class, tight coupling, exposes parent API). Composition (HAS-A) is runtime-flexible, swappable, and avoids breaking encapsulation.

🚩 Red flags interviewers watch for: everything public · inheritance just to reuse a method · instanceof/switch instead of polymorphism · deep inheritance trees (>3 levels) · getters/setters for every field.
📊 Phase 0 Cheat Sheet
Pillar	One-liner	Tool	Interview trigger
Class/Object	Blueprint vs instance	class, new	"model a real-world entity"
Encapsulation	Hide & protect data	private + methods	"validate", "protect state"
Abstraction	Hide complexity, show contract	interface, abstract	"hide how", "what not how"
Inheritance	Reuse via IS-A	extends	"is a type of"
Polymorphism	One name, many forms	override, overload	"behavior depends on type"
⏭️ Coming Next
PHASE 1 — SOLID Principles (SRP → OCP → LSP → ISP → DIP) with Bad Design → Good Design visuals for each. 👉 Open Phase 1 — SOLID »
Then UML · Design Patterns (with comparison tables: Strategy vs State, Factory vs Builder, Decorator vs Adapter…) · 12 full LLD problems · Advanced LLD · Interview prep.
🎓 LLD Mastery · Phase 0 of 6 · White-background visual guide · Diagrams render via Mermaid.js (needs internet for the CDN). Open this file in any browser.
```
