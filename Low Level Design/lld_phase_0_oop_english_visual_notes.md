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

