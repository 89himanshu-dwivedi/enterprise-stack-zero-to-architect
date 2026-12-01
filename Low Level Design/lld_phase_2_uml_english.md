# LLD Phase 2 — UML (English Notes)

## Learning crux

UML (Unified Modeling Language) is a visual language for design. It helps visualise system structure and behaviour before implementation and creates a shared mental model across a team.

### Two UML families

| Family | Question | Diagrams |
|---|---|---|
| Structural (static) | What are the parts and how are they related? | Class |
| Behavioral (dynamic) | How does the system behave at runtime? | Sequence, Activity, State |

## 1. Class Diagram — system blueprint

Shows classes, attributes, methods, and relationships. It is important for visualising entities and their relationships in LLD.

- Class box: top = class name; middle = attributes; bottom = methods.
- Visibility: `+` public, `-` private, `#` protected.
- Online Store example: Customer places Orders; Order owns OrderItems; OrderItem refers to Product; Order uses the Payment interface; CreditCard implements Payment.

### Relationship cheat sheet

| Relationship | UML symbol | Meaning | Source example |
|---|---|---|---|
| Inheritance (IS-A) | `<|--` | Generalization | Dog → Animal |
| Realization | `<|..` | Class implements interface | CreditCard → Payment |
| Composition | `*--` | Strong HAS-A; dependent lifecycle | House–Room; Order–OrderItem |
| Aggregation | `o--` | Weak HAS-A; independent lifecycle | Team–Player; Playlist–Song |
| Association | `-->` | Knows about / linked to | Customer → Order |
| Dependency | `..>` | Temporary use as parameter/local | Order ⇢ EmailService |

**Composition vs Aggregation:** Composition means strong ownership; the part's lifecycle depends on the whole. Aggregation means weak ownership/reference; the part can survive independently. Interview test: if the container is deleted, does the part survive? Choose based on domain lifecycle, not merely because one object has a field reference to another.

## 2. Sequence Diagram — who calls whom, and in what order?

Shows runtime interactions, messages, and returns in a use case.

- Participants: boxes at the top.
- Lifelines: vertical dashed lines.
- Messages: horizontal arrows.
- Activation: execution bar.
- `alt`: if/else branch; `loop`: repeated interaction.
- Source example: User clicks Pay → CheckoutUI calls OrderService → OrderService calls PaymentService → payment result returns → order is saved in Database → confirmation reaches the UI.

**Interview clue:** “Walk me through what happens when the user clicks…” → Sequence diagram.

## 3. Activity Diagram — process / algorithm flow

Shows workflow steps, decisions, and parallel activities.

- ATM example: Insert card → PIN check → retry/block decision → enter amount → balance check → dispense cash → print receipt.
- Fork = split parallel tasks; Join = merge parallel tasks.
- Source example: After an order is placed, email sending, inventory update, and warehouse notification can run in parallel.

**Interview clue:** “Explain the steps of a business process or algorithm” → Activity diagram.

## 4. State Diagram — object lifecycle

Shows the possible states of an object and transitions triggered by events.

- Order: Placed → Paid → Shipped → Delivered.
- Placed can transition to Cancelled.
- Paid can transition to Refunded.
- Traffic light: Red → Green → Yellow → Red.

**Do not confuse:** Activity = process steps/verbs. State = an object's condition/status over time. A State diagram often maps to the State design pattern.

## 5. Which diagram when?

| Question | Diagram |
|---|---|
| Classes, attributes, entities, relationships? | Class |
| Who calls whom and in what order? | Sequence |
| Workflow, process, algorithm, decisions? | Activity |
| Object status, lifecycle, transitions? | State |

**LLD interview order:** Requirements → Class diagram → Sequence diagram for the key use case → State diagram if a lifecycle exists → Activity diagram when process detail is needed.

## 6. Interview rapid-fire

1. **Composition vs Aggregation?** Composition = strong ownership and dependent lifecycle; Aggregation = weak reference and independent lifecycle.
2. **Sequence vs Activity?** Sequence focuses on object collaboration over time; Activity focuses on process/control flow.
3. **Which UML diagram maps to State pattern?** State diagram. Each state may become a class implementing a common interface; transitions switch the current state.
4. **Common red flags?** Wrong inheritance arrow, unclear association direction, drawing every getter/setter (clutter), and mixing Activity with State semantics.

## 7. Applying UML — Salesforce, AI Engineering & Agent Engineering

> **Additional practical mapping — model-added examples.** This section is separate from the uploaded original source.

| Diagram | Salesforce Development | AI Engineering | Agent Engineering |
|---|---|---|---|
| **Class** | Salesforce objects, Apex services, interfaces, Selector/Repository relationships. | RAG components: Document, Chunk, Embedding, Retriever, Generator. | Agent, Tool, Memory, Planner, Policy and Approval interfaces. |
| **Sequence** | LWC → Apex → Flow / Platform Event → external API → callback. | Request → retrieval → rerank → LLM → citation/response. | User → planner → tool selection → tool execution → observation → final response. |
| **Activity** | Lead conversion, approval, case escalation, integration retry flow. | Document ingestion, RAG retrieval pipeline, evaluation workflow. | Plan → permission check → approval gate → execute tool → validate result. |
| **State** | Case, Opportunity, Order or approval lifecycle. | Job: queued → processing → completed/failed; model deployment lifecycle. | Agent run: planning → awaiting approval → executing → completed/failed. |

**Architecture takeaway:** Class = components; Sequence = collaboration; Activity = orchestration; State = lifecycle. The same UML thinking helps design and review Salesforce automation, AI pipelines, and agent workflows.

---

# Original Source — Preserved

The complete uploaded HTML source is reproduced verbatim below. It has not been silently rewritten or corrected.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>LLD Mastery — Phase 2: UML (Visual Guide)</title>
<script src="https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js"></script>
<style>
  :root{
    --bg:#ffffff;--text:#1a1a1a;--muted:#555;--primary:#1565c0;--green:#2e7d32;
    --red:#c62828;--purple:#6a1b9a;--orange:#ef6c00;--border:#e3e3e3;
    --code-bg:#f6f8fa;--sidebar:#fafafa;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{margin:0;background:var(--bg);color:var(--text);
    font-family:"Segoe UI",Roboto,Helvetica,Arial,sans-serif;line-height:1.65;}
  .layout{display:flex;}
  nav.sidebar{width:300px;min-width:300px;background:var(--sidebar);
    border-right:1px solid var(--border);height:100vh;position:sticky;top:0;
    overflow-y:auto;padding:20px 16px;}
  nav.sidebar h2{font-size:15px;text-transform:uppercase;letter-spacing:1px;
    color:var(--primary);margin:18px 0 8px;border-bottom:2px solid var(--primary);padding-bottom:4px;}
  nav.sidebar a{display:block;color:var(--text);text-decoration:none;padding:5px 10px;
    border-radius:6px;font-size:14px;margin:2px 0;}
  nav.sidebar a:hover{background:#e7f0fb;color:var(--primary);}
  nav.sidebar a.sub{padding-left:24px;font-size:13px;color:var(--muted);}
  .brand{font-size:20px;font-weight:700;color:var(--green);padding:6px 10px 14px;
    border-bottom:1px solid var(--border);}
  main{flex:1;padding:36px 56px;max-width:1100px;margin:0 auto;}
  h1{font-size:34px;color:var(--green);border-bottom:3px solid var(--green);padding-bottom:10px;}
  h2.section{font-size:27px;color:var(--primary);margin-top:54px;
    border-left:6px solid var(--primary);padding-left:14px;}
  h3.step{font-size:19px;color:var(--purple);margin-top:26px;}
  h4{font-size:16px;color:var(--orange);margin-bottom:6px;}
  p{margin:8px 0;}
  .lead{font-size:17px;color:var(--muted);}
  .card{border:1px solid var(--border);border-radius:12px;padding:18px 22px;margin:22px 0;
    background:#fff;box-shadow:0 1px 4px rgba(0,0,0,0.04);}
  .pillar-card{border-top:5px solid var(--primary);}
  .diagram{background:#ffffff !important;border:1px solid var(--border);border-radius:10px;
    padding:18px;margin:16px 0;text-align:center;overflow-x:auto;}
  .mermaid{background:#ffffff !important;}
  pre{background:var(--code-bg);border:1px solid var(--border);border-radius:10px;
    padding:16px;overflow-x:auto;font-size:14px;}
  code{font-family:"Consolas","Courier New",monospace;}
  pre code{color:#24292e;}
  .inline{background:#eef1f4;padding:2px 6px;border-radius:5px;font-size:13px;}
  table{border-collapse:collapse;width:100%;margin:18px 0;font-size:14px;}
  th,td{border:1px solid var(--border);padding:10px 12px;text-align:left;vertical-align:top;}
  th{background:#f0f4f8;color:var(--primary);}
  tr:nth-child(even){background:#fafbfc;}
  .ok{color:var(--green);font-weight:600;}
  .no{color:var(--red);font-weight:600;}
  .callout{border-radius:10px;padding:14px 18px;margin:16px 0;border-left:6px solid;}
  .tip{background:#e8f5e9;border-color:var(--green);}
  .warn{background:#fff3e0;border-color:var(--orange);}
  .trap{background:#ffebee;border-color:var(--red);}
  .info{background:#e3f2fd;border-color:var(--primary);}
  .badge{display:inline-block;padding:3px 10px;border-radius:20px;font-size:12px;
    font-weight:600;color:#fff;margin-right:6px;}
  .b-green{background:var(--green);}
  .b-red{background:var(--red);}
  .b-blue{background:var(--primary);}
  .num{display:inline-block;width:34px;height:34px;line-height:34px;text-align:center;
    border-radius:8px;color:#fff;font-weight:700;margin-right:8px;}
  .legend{display:flex;flex-wrap:wrap;gap:10px;margin:12px 0;}
  .legend span{background:#eef4fb;border:1px solid #cfe0f5;border-radius:8px;
    padding:6px 12px;font-size:13px;}
  hr{border:none;border-top:1px solid var(--border);margin:40px 0;}
  .top-link{position:fixed;bottom:24px;right:24px;background:var(--primary);color:#fff;
    padding:10px 16px;border-radius:30px;text-decoration:none;font-size:13px;box-shadow:0 3px 8px rgba(0,0,0,.2);}
  footer{margin-top:60px;padding-top:20px;border-top:1px solid var(--border);color:var(--muted);font-size:13px;}
  @media(max-width:900px){nav.sidebar{display:none;}main{padding:20px;}}
</style>
</head>
<body>
<div class="layout">

  <!-- ============ INDEX ============ -->
  <nav class="sidebar">
    <div class="brand">🎓 LLD Mastery</div>
    <a href="index.html" style="display:block;background:#1565c0;color:#fff;text-align:center;border-radius:8px;padding:8px;margin:8px 0 4px;font-weight:600;text-decoration:none;">🏠 Home Index</a>
    <h2>Phase 2 Index</h2>
    <a href="#intro">🧭 What is UML &amp; Why</a>
    <a href="#map">🗺️ UML Diagram Map</a>
    <a class="sub" href="#class">1 · Class Diagram</a>
    <a class="sub" href="#rel">🔗 Relationship Cheat Sheet</a>
    <a class="sub" href="#sequence">2 · Sequence Diagram</a>
    <a class="sub" href="#activity">3 · Activity Diagram</a>
    <a class="sub" href="#state">4 · State Diagram</a>
    <a href="#which">🌳 Which Diagram When?</a>
    <a href="#interview">🎤 Interview Mode</a>
    <a href="#cheatsheet">📊 Cheat Sheet</a>
    <h2>Navigate</h2>
    <a href="LLD_Mastery_Phase1_SOLID.html">⬅️ Phase 1 — SOLID</a>
    <a href="LLD_Mastery_Phase3A_Creational.html">➡️ Phase 3 — Patterns</a>
  </nav>

  <!-- ============ MAIN ============ -->
  <main>
    <h1 id="top">🎓 Phase 2 — UML (Unified Modeling Language)</h1>
    <p class="lead">UML is the <strong>visual language of design</strong>. In an LLD interview you will draw these on a whiteboard. Master 4 diagrams: <strong>Class, Sequence, Activity, State</strong>.</p>

    <!-- INTRO -->
    <h2 class="section" id="intro">🧭 What is UML &amp; Why It Exists</h2>
    <h3 class="step">STEP 1 — What problem does it solve?</h3>
    <p>Code is linear text; design is a web of relationships. UML lets you <strong>see structure &amp; behavior</strong> before writing a single line — and communicate it to others fast.</p>
    <h3 class="step">STEP 2 — What if we don't use it?</h3>
    <div class="diagram"><div class="mermaid">
flowchart TD
    A["No shared design language"] --> B["Everyone imagines a different system"]
    B --> C["Misaligned code, rework"]
    C --> D["Wasted weeks"]
    A --> E["UML diagrams"]
    E --> F["Shared mental model"]
    F --> G["Aligned, fast LLD"]
    style D fill:#c62828,color:#fff
    style G fill:#2e7d32,color:#fff
    </div></div>
    <h3 class="step">STEP 3 — Two big families</h3>
    <table>
      <tr><th>Family</th><th>Answers</th><th>Diagrams</th></tr>
      <tr><td>🏗️ <strong>Structural</strong> (static)</td><td>"What are the parts &amp; how do they relate?"</td><td>Class diagram</td></tr>
      <tr><td>🎬 <strong>Behavioral</strong> (dynamic)</td><td>"How do things behave over time?"</td><td>Sequence, Activity, State</td></tr>
    </table>

    <!-- MAP -->
<!-- MAP -->
    <h2 class="section" id="map">🗺️ UML Diagram Map</h2>
    <div class="diagram"><div class="mermaid">
mindmap
  root((UML))
    Structural
      Class Diagram
        (blueprint of classes)
    Behavioral
      Sequence
        (who calls whom, in order)
      Activity
        (workflow / flowchart)
      State
        (object lifecycle)
    </div></div>

    <!-- ============ 1. CLASS DIAGRAM ============ -->
    <div class="card pillar-card">
    <h2 class="section" id="class"><span class="num" style="background:#1565c0">1</span>Class Diagram</h2>
    <div class="callout info">📜 <strong>Purpose:</strong> The <strong>most important</strong> LLD diagram. Shows classes, their attributes, methods, and <strong>relationships</strong>. This is what interviewers ask you to draw first.</div>

    <h3 class="step">Box anatomy</h3>
    <div class="diagram"><div class="mermaid">
classDiagram
    class BankAccount {
        - String accountId
        - double balance
        + deposit(amount) void
        + withdraw(amount) boolean
        + getBalance() double
    }
    </div></div>
    <div class="legend">
      <span>Top = <strong>Class name</strong></span>
      <span>Middle = <strong>Attributes</strong></span>
      <span>Bottom = <strong>Methods</strong></span>
      <span><span class="inline">+</span> public</span>
      <span><span class="inline">-</span> private</span>
      <span><span class="inline">#</span> protected</span>
    </div>

    <h3 class="step">Full example — Online Store</h3>
    <div class="diagram"><div class="mermaid">
classDiagram
    class Customer {
        - String name
        + placeOrder() Order
    }
    class Order {
        - int id
        - Date date
        + addItem(item)
        + total() double
    }
    class OrderItem {
        - int qty
        + subtotal() double
    }
    class Product {
        - String title
        - double price
    }
    class Payment {
        &lt;&lt;interface&gt;&gt;
        + pay(amount)
    }
    class CreditCard
    Customer "1" --> "*" Order : places
    Order "1" *-- "*" OrderItem : contains
    OrderItem "*" --> "1" Product : refers
    Order --> Payment : uses
    Payment &lt;|.. CreditCard
    </div></div>
    </div>

    <!-- RELATIONSHIPS -->
    <div class="card pillar-card">
    <h2 class="section" id="rel">🔗 Relationship Cheat Sheet (memorize this!)</h2>
    <table>
      <tr><th>Relationship</th><th>Arrow</th><th>Meaning</th><th>Lifetime</th><th>Example</th></tr>
      <tr><td><strong>Inheritance</strong> (IS-A)</td><td><span class="inline">&lt;|--</span></td><td>generalization</td><td>—</td><td>Dog → Animal</td></tr>
      <tr><td><strong>Realization</strong> (implements)</td><td><span class="inline">&lt;|..</span></td><td>class implements interface</td><td>—</td><td>CreditCard → Payment</td></tr>
      <tr><td><strong>Composition</strong> (HAS-A strong)</td><td><span class="inline">*--</span></td><td>part dies with whole</td><td>dependent</td><td>House ◆ Room</td></tr>
      <tr><td><strong>Aggregation</strong> (HAS-A weak)</td><td><span class="inline">o--</span></td><td>part lives independently</td><td>independent</td><td>Team ◇ Player</td></tr>
      <tr><td><strong>Association</strong> (uses-a)</td><td><span class="inline">--&gt;</span></td><td>knows about / linked</td><td>independent</td><td>Customer → Order</td></tr>
      <tr><td><strong>Dependency</strong> (uses temporarily)</td><td><span class="inline">..&gt;</span></td><td>uses as parameter/local</td><td>transient</td><td>Order ⇢ EmailService</td></tr>
    </table>

    <h3 class="step">Composition vs Aggregation (classic trap)</h3>
    <div class="diagram"><div class="mermaid">
flowchart LR
    subgraph Comp["COMPOSITION (strong) — diamond filled"]
      H["House"] -->|"owns &amp; destroys"| R["Room\n(dies with House)"]
    end
    subgraph Agg["AGGREGATION (weak) — diamond hollow"]
      T["Team"] -->|"references"| P["Player\n(survives Team)"]
    end
    style Comp fill:#fff
    style Agg fill:#fff
    </div></div>
    <table>
      <tr><th>Aspect</th><th>Composition ◆</th><th>Aggregation ◇</th></tr>
      <tr><td>Bond</td><td>Strong "part-of"</td><td>Weak "has-a"</td></tr>
      <tr><td>Lifetime</td><td>Part dies with whole</td><td>Part lives on its own</td></tr>
      <tr><td>Example</td><td>House &amp; Rooms · Order &amp; OrderItems</td><td>Team &amp; Players · Playlist &amp; Songs</td></tr>
    </table>
    <div class="callout info">🔍 <strong>Interview clue:</strong> "If the container is deleted, does the part survive?" Yes → Aggregation. No → Composition.</div>
    </div>

    <!-- ============ 2. SEQUENCE ============ -->
    <div class="card pillar-card">
    <h2 class="section" id="sequence"><span class="num" style="background:#2e7d32">2</span>Sequence Diagram</h2>
    <div class="callout info">📜 <strong>Purpose:</strong> Shows <strong>WHO calls WHOM and in what ORDER</strong> over time. Perfect for explaining a use-case flow (e.g., "what happens when a user checks out").</div>

    <h3 class="step">Anatomy</h3>
    <div class="legend">
      <span><strong>Participants</strong> = boxes at top</span>
      <span><strong>Lifelines</strong> = vertical dashed lines</span>
      <span><strong>Messages</strong> = horizontal arrows</span>
      <span><span class="inline">--&gt;&gt;</span> return</span>
      <span><strong>Activation</strong> = thin bar</span>
    </div>

    <h3 class="step">Example — User checkout flow</h3>
    <div class="diagram"><div class="mermaid">
sequenceDiagram
    actor User
    participant UI as CheckoutUI
    participant OS as OrderService
    participant PS as PaymentService
    participant DB as Database

    User->>UI: click "Pay"
    UI->>OS: placeOrder(cart)
    activate OS
    OS->>PS: charge(amount)
    activate PS
    PS-->>OS: paymentSuccess
    deactivate PS
    OS->>DB: saveOrder()
    activate DB
    DB-->>OS: orderId
    deactivate DB
    OS-->>UI: confirmation(orderId)
    deactivate OS
    UI-->>User: show success ✓
    </div></div>

    <h3 class="step">With conditional (alt) &amp; loop</h3>
    <div class="diagram"><div class="mermaid">
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: login(user, pass)
    alt valid credentials
        S-->>C: token ✓
    else invalid
        S-->>C: 401 Unauthorized ✗
    end
    loop every 30s
        C->>S: heartbeat
    end
    </div></div>
    <div class="callout info">🔍 <strong>Interview clue:</strong> "Walk me through what happens when…" → draw a sequence diagram. Use <span class="inline">alt</span> for if/else, <span class="inline">loop</span> for repetition.</div>
    </div>

    <!-- ============ 3. ACTIVITY ============ -->
    <div class="card pillar-card">
    <h2 class="section" id="activity"><span class="num" style="background:#ef6c00">3</span>Activity Diagram</h2>
    <div class="callout info">📜 <strong>Purpose:</strong> A <strong>flowchart</strong> of a process/algorithm — shows steps, decisions, parallel work. Answers "what is the workflow?"</div>

    <h3 class="step">Example — ATM withdrawal workflow</h3>
    <div class="diagram"><div class="mermaid">
flowchart TD
    Start([Start]) --> Insert[Insert Card]
    Insert --> PIN{PIN correct?}
    PIN -->|No| Retry{Attempts &lt; 3?}
    Retry -->|Yes| Insert2[Re-enter PIN] --> PIN
    Retry -->|No| Block[Block card]:::bad --> End1([End])
    PIN -->|Yes| Amt[Enter amount]
    Amt --> Bal{Balance enough?}
    Bal -->|No| Err[Show error]:::bad --> Amt
    Bal -->|Yes| Cash[Dispense cash]:::good
    Cash --> Receipt[Print receipt]
    Receipt --> End2([End])
    classDef bad fill:#ffcdd2,stroke:#c62828
    classDef good fill:#c8e6c9,stroke:#2e7d32
    </div></div>

    <h3 class="step">Parallel activities (fork/join)</h3>
    <div class="diagram"><div class="mermaid">
flowchart TD
    A[Order placed] --> F(( ))
    F --> B[Send email]
    F --> C[Update inventory]
    F --> D[Notify warehouse]
    B --> J(( ))
    C --> J
    D --> J
    J --> E[Complete]
    </div></div>
    <div class="callout info">🔍 <strong>Interview clue:</strong> "Describe the business process / algorithm steps" → activity diagram. The filled bars = fork (split) and join (merge) for parallel tasks.</div>
    </div>

    <!-- ============ 4. STATE ============ -->
    <div class="card pillar-card">
    <h2 class="section" id="state"><span class="num" style="background:#6a1b9a">4</span>State Diagram</h2>
    <div class="callout info">📜 <strong>Purpose:</strong> Shows an object's <strong>lifecycle</strong> — the states it can be in and the <strong>transitions</strong> (events) between them. Directly maps to the <strong>State pattern</strong> (Phase 3).</div>

    <h3 class="step">Example — Order lifecycle</h3>
    <div class="diagram"><div class="mermaid">
stateDiagram-v2
    [*] --> Placed
    Placed --> Paid : payment success
    Placed --> Cancelled : cancel
    Paid --> Shipped : dispatch
    Shipped --> Delivered : arrive
    Delivered --> [*]
    Paid --> Refunded : refund
    Refunded --> [*]
    Cancelled --> [*]
    </div></div>

    <h3 class="step">Example — Traffic light (cyclic)</h3>
    <div class="diagram"><div class="mermaid">
stateDiagram-v2
    [*] --> Red
    Red --> Green : timer 30s
    Green --> Yellow : timer 25s
    Yellow --> Red : timer 5s
    </div></div>
    <div class="callout info">🔍 <strong>Interview clue:</strong> words like "status", "lifecycle", "can be in one of these states", "transitions when…" → state diagram → often implement with the <strong>State pattern</strong>.</div>
    <div class="callout warn">⚠️ <strong>Don't confuse:</strong> Activity = process flow (verbs/steps). State = object's condition over time (nouns/statuses).</div>
    </div>

    <!-- WHICH ONE -->
    <h2 class="section" id="which">🌳 Which Diagram Should I Draw?</h2>
    <div class="diagram"><div class="mermaid">
flowchart TD
    Q{What am I describing?}
    Q -->|"Structure: classes &amp; relations"| C["Class Diagram"]
    Q -->|"Interaction: who calls whom, order"| S["Sequence Diagram"]
    Q -->|"A process / algorithm / workflow"| A["Activity Diagram"]
    Q -->|"An object's states &amp; transitions"| ST["State Diagram"]
    style C fill:#1565c0,color:#fff
    style S fill:#2e7d32,color:#fff
    style A fill:#ef6c00,color:#fff
    style ST fill:#6a1b9a,color:#fff
    </div></div>
    <div class="callout tip">🏆 <strong>LLD interview order:</strong> (1) Requirements → (2) <strong>Class diagram</strong> (entities) → (3) <strong>Sequence diagram</strong> (key flow) → (4) <strong>State diagram</strong> if there's a lifecycle. Activity when a complex process needs detailing.</div>

    <!-- INTERVIEW -->
    <h2 class="section" id="interview">🎤 Interview Mode — Rapid Fire</h2>
    <div class="card">
      <p><span class="badge b-blue">Q</span><strong>"Difference between aggregation and composition?"</strong></p>
      <p><span class="badge b-green">A</span>Both are HAS-A. <strong>Composition</strong> (◆) = strong ownership, part dies with whole (House→Rooms). <strong>Aggregation</strong> (◇) = weak, part survives independently (Team→Players). Test: "delete the whole — does the part survive?"</p>
    </div>
    <div class="card">
      <p><span class="badge b-blue">Q</span><strong>"When would you use a sequence diagram over an activity diagram?"</strong></p>
      <p><span class="badge b-green">A</span>Sequence = <strong>object interactions</strong> over time (who calls whom, messages, returns). Activity = a single <strong>process/algorithm flow</strong> with decisions, regardless of which objects. Sequence emphasizes <em>collaboration</em>; activity emphasizes <em>control flow</em>.</p>
    </div>
    <div class="card">
      <p><span class="badge b-blue">Q</span><strong>"Which UML diagram maps to the State design pattern?"</strong></p>
      <p><span class="badge b-green">A</span>The <strong>State diagram</strong>. Each state becomes a class implementing a common interface; transitions become methods that switch the current state.</p>
    </div>
    <div class="callout trap">🚩 <strong>Red flags:</strong> using a filled arrowhead for inheritance · confusing association direction · drawing every getter/setter (clutter) · mixing activity &amp; state semantics.</div>

    <!-- CHEAT SHEET -->
    <h2 class="section" id="cheatsheet">📊 UML Cheat Sheet</h2>
    <table>
      <tr><th>Diagram</th><th>Type</th><th>Answers</th><th>Key elements</th><th>Interview trigger</th></tr>
      <tr><td><strong>Class</strong></td><td>Structural</td><td>What classes &amp; relations exist?</td><td>Boxes, arrows, multiplicity</td><td>"Design the entities"</td></tr>
      <tr><td><strong>Sequence</strong></td><td>Behavioral</td><td>Who calls whom &amp; when?</td><td>Lifelines, messages, alt/loop</td><td>"Walk me through the flow"</td></tr>
      <tr><td><strong>Activity</strong></td><td>Behavioral</td><td>What's the workflow?</td><td>Steps, decisions, fork/join</td><td>"Describe the process"</td></tr>
      <tr><td><strong>State</strong></td><td>Behavioral</td><td>What states &amp; transitions?</td><td>States, events, transitions</td><td>"Model the lifecycle/status"</td></tr>
    </table>

    <h3 class="step">Arrow quick-reference</h3>
    <table>
      <tr><th>Symbol</th><th>Relationship</th><th>Read as</th></tr>
      <tr><td><span class="inline">&lt;|--</span></td><td>Inheritance</td><td>"is a"</td></tr>
      <tr><td><span class="inline">&lt;|..</span></td><td>Realization</td><td>"implements"</td></tr>
      <tr><td><span class="inline">*--</span></td><td>Composition</td><td>"owns (dies with)"</td></tr>
      <tr><td><span class="inline">o--</span></td><td>Aggregation</td><td>"has (independent)"</td></tr>
      <tr><td><span class="inline">--&gt;</span></td><td>Association</td><td>"knows / linked to"</td></tr>
      <tr><td><span class="inline">..&gt;</span></td><td>Dependency</td><td>"uses temporarily"</td></tr>
    </table>

    <!-- NEXT -->
    <h2 class="section" id="next">⏭️ Coming Next</h2>
    <div class="callout info">
      <strong>PHASE 3 — Design Patterns</strong>: Creational (Singleton, Factory, Abstract Factory, Builder, Prototype) → Structural → Behavioral, each with Why/When/Why-not, decision trees, and the <strong>comparison tables</strong> (Strategy vs State, Factory vs Builder, Decorator vs Adapter, Observer vs Pub/Sub, Facade vs Adapter). 👉 <a href="LLD_Mastery_Phase3A_Creational.html"><strong>Open Phase 3A — Creational »</strong></a>
    </div>

    <footer>🎓 LLD Mastery · Phase 2 of 6 · White-background visual guide · Mermaid.js diagrams (CDN needs internet). Previous: <a href="LLD_Mastery_Phase1_SOLID.html">Phase 1 — SOLID</a>.</footer>
  </main>
</div>

<a class="top-link" href="#top">↑ Top</a>

<script>
  mermaid.initialize({
    startOnLoad:true,
    theme:"default",
    themeVariables:{
      background:"#ffffff",
      primaryColor:"#e3f2fd",
      primaryBorderColor:"#1565c0",
      primaryTextColor:"#1a1a1a",
      lineColor:"#555",
      fontFamily:"Segoe UI, Roboto, sans-serif"
    },
    flowchart:{ useMaxWidth:true, htmlLabels:true }
  });
</script>
</body>
</html>
```

--