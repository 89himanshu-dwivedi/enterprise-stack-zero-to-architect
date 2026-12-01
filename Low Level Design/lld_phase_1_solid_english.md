# LLD Phase 1 — SOLID Principles (English Notes)

## Learning crux

The five SOLID principles aim to make code easier to change, test, and extend. They reduce the risk that a change in one feature breaks unrelated parts of the system.

| Letter | Principle | Recall rule |
|---|---|---|
| S | Single Responsibility | One reason to change |
| O | Open/Closed | Extend, don't modify |
| L | Liskov Substitution | Subtypes must fit the parent contract |
| I | Interface Segregation | Clients should not depend on methods they do not use |
| D | Dependency Inversion | Depend on abstractions, not concrete details |

## S — Single Responsibility Principle (SRP)

A class should have only one reason to change. A responsibility means one actor or reason for change, not one method.

- **Bad:** An Employee class calculates salary, saves to the database, generates reports, and sends email.
- **Good:** Keep employee data separate from SalaryCalculator, EmployeeRepository, ReportGenerator, and EmailService.
- **Analogy:** A kitchen gives separate roles to a knife, pan, and oven.
- **Apply when:** Unrelated concerns are mixed in one class.
- **Avoid over-splitting:** Do not create many meaningless tiny classes when responsibilities always change together.
- **Interview smell:** God classes, Manager/Util/And names, or a class that “saves AND formats AND emails”.

## O — Open/Closed Principle (OCP)

Software entities should be open for extension but closed for modification. New behaviour should not require repeatedly editing stable, tested code.

- **Bad:** A growing if/else or switch statement based on shape type.
- **Good:** Define a Shape interface; Circle, Square, and Triangle implement their own area(). Add a new class for a new shape.
- **Analogy:** Plug a new device into a power strip instead of rewiring the wall.
- **Enabled by:** Polymorphism and patterns such as Strategy and Factory.
- **Warning:** Do not create abstractions for every imagined future change. Apply OCP at likely change points.
- **Interview smell:** “Every new type forces us to edit the same existing method.”

## L — Liskov Substitution Principle (LSP)

A subtype should be usable wherever its base type is expected without breaking expected behaviour.

- **Rectangle/Square trap:** A caller sets width=5 and height=4 on a Rectangle and expects area=20. If Square forces width=height, the area may become 16; the parent contract is broken.
- **Better:** Let Rectangle and Square implement a shared Shape abstraction.
- **Bird example:** An Ostrich cannot honour a Bird.fly() promise. Model the FlyingBird capability with a separate interface.
- **Violation clues:** An override throws; stronger preconditions; weaker postconditions; empty/no-op overrides; callers need instanceof checks.

## I — Interface Segregation Principle (ISP)

A client should not be forced to depend on methods it does not use. Prefer small, focused interfaces over one large interface.

- **Bad:** A Worker interface requires work(), eat(), and sleep(); a Robot must implement eat() and sleep().
- **Good:** Separate Workable and Eatable; Human implements both, while Robot implements only Workable.
- **Memory hook:** ISP is “SRP for interfaces.”
- **Interview smell:** Empty method bodies, unsupported operations, or oversized interfaces.

## D — Dependency Inversion Principle (DIP)

High-level modules should not directly depend on low-level modules. Both should depend on abstractions; concrete details implement those abstractions.

- **Bad:** `new EmailSender()` inside NotificationService.
- **Good:** Define MessageSender; EmailSender and SmsSender implement it; inject MessageSender into NotificationService through its constructor.
- **Analogy:** A laptop charger depends on a standard wall socket, not on a specific power plant.
- **Remember:** DIP is the principle; Dependency Injection (DI) is a technique; IoC is a broader concept.
- **Interview smell:** `new ConcreteClass()` inside business logic and dependencies that cannot be mocked.

## SOLID smell → solution

| Smell | Principle | Typical fix |
|---|---|---|
| God class | SRP | Split responsibilities |
| Growing switch/type checks | OCP | Polymorphism / Strategy |
| Override throws or breaks expectations | LSP | Fix the hierarchy or model capabilities |
| Empty interface methods | ISP | Small focused interfaces |
| `new Concrete()` inside business logic | DIP | Inject an abstraction |

## Interview quick-fire

1. **Giant if/else on payment type?** OCP; use a PaymentMethod abstraction and Strategy-style implementations.
2. **Square extends Rectangle?** LSP risk if width/height setters violate expected behaviour; use a shared Shape abstraction.
3. **`new Database()` inside a service?** DIP/tight coupling; inject a Repository abstraction.
4. **Robot forced to implement eat()?** ISP; split Workable and Eatable.

## Golden thread

DIP supports flexible extension (OCP); ISP keeps interfaces focused (SRP); LSP protects inheritance. Design patterns are practical recipes for implementing these principles.

## Next phase

Phase 2 — UML: Class, Sequence, Activity, and State diagrams.

---

# Original Source — Preserved

The uploaded source HTML is reproduced verbatim below. It has not been rewritten or silently corrected in this section.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>LLD Mastery — Phase 1: SOLID Principles (Visual Guide)</title>
<script src="https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js"></script>
<style>
  :root{
    --bg:#ffffff;
    --text:#1a1a1a;
    --muted:#555;
    --primary:#1565c0;
    --green:#2e7d32;
    --red:#c62828;
    --purple:#6a1b9a;
    --orange:#ef6c00;
    --border:#e3e3e3;
    --code-bg:#f6f8fa;
    --sidebar:#fafafa;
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
  .letter{display:inline-block;width:34px;height:34px;line-height:34px;text-align:center;
    border-radius:8px;color:#fff;font-weight:700;margin-right:8px;}
  .two-col{display:flex;gap:16px;flex-wrap:wrap;}
  .two-col > div{flex:1;min-width:300px;}
  .bad-box{border:1px solid #ffcdd2;background:#fff5f5;border-radius:10px;padding:12px 16px;}
  .good-box{border:1px solid #c8e6c9;background:#f4fbf4;border-radius:10px;padding:12px 16px;}
  hr{border:none;border-top:1px solid var(--border);margin:40px 0;}
  .top-link{position:fixed;bottom:24px;right:24px;background:var(--primary);color:#fff;
    padding:10px 16px;border-radius:30px;text-decoration:none;font-size:13px;box-shadow:0 3px 8px rgba(0,0,0,.2);}
  footer{margin-top:60px;padding-top:20px;border-top:1px solid var(--border);color:var(--muted);font-size:13px;}
  @media(max-width:900px){nav.sidebar{display:none;}main{padding:20px;}.two-col>div{min-width:100%;}}
</style>
</head>
<body>
<div class="layout">

  <!-- ============ INDEX ============ -->
  <nav class="sidebar">
    <div class="brand">🎓 LLD Mastery</div>
    <a href="index.html" style="display:block;background:#1565c0;color:#fff;text-align:center;border-radius:8px;padding:8px;margin:8px 0 4px;font-weight:600;text-decoration:none;">🏠 Home Index</a>
    <h2>Phase 1 Index</h2>
    <a href="#intro">🧭 What is SOLID?</a>
    <a href="#why">⚡ Why SOLID exists</a>
    <a class="sub" href="#srp">S · Single Responsibility</a>
    <a class="sub" href="#ocp">O · Open/Closed</a>
    <a class="sub" href="#lsp">L · Liskov Substitution</a>
    <a class="sub" href="#isp">I · Interface Segregation</a>
    <a class="sub" href="#dip">D · Dependency Inversion</a>
    <a href="#tree">🌳 SOLID Decision Tree</a>
    <a href="#smells">👃 Code Smell → Principle</a>
    <a href="#interview">🎤 Interview Mode</a>
    <a href="#cheatsheet">📊 Cheat Sheet</a>
    <h2>Navigate</h2>
    <a href="LLD_Mastery_Phase0_OOP.html">⬅️ Phase 0 — OOP</a>
    <a href="LLD_Mastery_Phase2_UML.html">➡️ Phase 2 — UML</a>
  </nav>

  <!-- ============ MAIN ============ -->
  <main>
    <h1 id="top">🎓 Phase 1 — SOLID Principles</h1>
    <p class="lead">5 rules that turn OOP atoms into <strong>clean, scalable, change-friendly</strong> design. Each principle: Problem → Bad Design → Good Design → Visual → Interview Clues.</p>

    <!-- INTRO -->
    <h2 class="section" id="intro">🧭 What is SOLID?</h2>
    <div class="diagram"><div class="mermaid">
mindmap
  root((SOLID))
    S["SRP - Single Responsibility\nOne reason to change"]
    O["OCP - Open/Closed\nExtend, don't modify"]
    L["LSP - Liskov Substitution\nSubtypes must fit"]
    I["ISP - Interface Segregation\nNo fat interfaces"]
    D["DIP - Dependency Inversion\nDepend on abstractions"]
    </div></div>
    <div class="callout info">🧠 <strong>Memory hook:</strong> <span class="inline">S-O-L-I-D</span> — coined by Robert C. Martin (Uncle Bob). Goal: code that's easy to <strong>change</strong>, <strong>test</strong>, and <strong>extend</strong> without breaking.</div>

    <!-- WHY -->
    <h2 class="section" id="why">⚡ Why SOLID Exists</h2>
    <div class="diagram"><div class="mermaid">
flowchart TD
    A["Software keeps changing"] --> B["Bad design = rigid + fragile"]
    B --> C["One change breaks 10 things"]
    C --> D["Fear of touching code"]
    D --> E["Project rots"]
    A --> F["SOLID = flexible design"]
    F --> G["Changes are local + safe"]
    G --> H["Code lives long, scales"]
    style E fill:#c62828,color:#fff
    style H fill:#2e7d32,color:#fff
    </div></div>
    <table>
      <tr><th>Symptom (no SOLID)</th><th>SOLID cure</th></tr>
      <tr><td>🪨 <strong>Rigidity</strong> — hard to change</td><td>SRP, OCP</td></tr>
      <tr><td>💥 <strong>Fragility</strong> — change breaks unrelated parts</td><td>SRP, LSP</td></tr>
      <tr><td>🔒 <strong>Immobility</strong> — can't reuse</td><td>ISP, DIP</td></tr>
      <tr><td>🍝 <strong>Viscosity</strong> — hacks easier than clean code</td><td>All 5</td></tr>
    </table>

    <!-- ============ S - SRP ============ -->
    <div class="card pillar-card">
    <h2 class="section" id="srp"><span class="letter" style="background:#6a1b9a">S</span>Single Responsibility Principle</h2>
    <div class="callout info">📜 <strong>Definition:</strong> A class should have <strong>only ONE reason to change</strong> — it should do one job.</div>

    <h3 class="step">STEP 1 — Problem it solves</h3>
    <p>Classes that do too many things become tangled: a change to one responsibility risks breaking others.</p>

    <h3 class="step">STEP 2 — Real-world analogy</h3>
    <p>🔪 <strong>Swiss-army knife vs chef's kitchen:</strong> One tool doing everything is clumsy. A kitchen has a separate knife, pan, and oven — each perfected for one job.</p>

    <h3 class="step">STEP 3 — Bad vs Good (Visual)</h3>
    <div class="two-col">
      <div class="bad-box">
        <h4 class="no">❌ Bad — God class</h4>
        <div class="diagram"><div class="mermaid">
classDiagram
    class Employee {
        + calculateSalary()
        + saveToDatabase()
        + generateReport()
        + sendEmail()
    }
        </div></div>
        <p>4 reasons to change: payroll, DB, reporting, email — all coupled.</p>
      </div>
      <div class="good-box">
        <h4 class="ok">✅ Good — split responsibilities</h4>
        <div class="diagram"><div class="mermaid">
classDiagram
    class Employee
    class SalaryCalculator
    class EmployeeRepository
    class ReportGenerator
    class EmailService
    Employee ..> SalaryCalculator
    Employee ..> EmployeeRepository
    Employee ..> ReportGenerator
    Employee ..> EmailService
        </div></div>
        <p>Each class = one reason to change.</p>
      </div>
    </div>

    <h3 class="step">STEP 4 — Code</h3>
<pre><code>// BAD
class Employee {
    void calculateSalary() {...}
    void saveToDatabase()  {...}   // DB concern
    void generateReport()  {...}   // reporting concern
    void sendEmail()       {...}   // notification concern
}

// GOOD
class Employee { /* data only */ }
class SalaryCalculator   { double calculate(Employee e){...} }
class EmployeeRepository { void save(Employee e){...} }
class ReportGenerator    { String report(Employee e){...} }
class EmailService       { void send(Employee e){...} }</code></pre>

    <h4>✅ When / ❌ When not</h4>
    <table>
      <tr><th class="ok">✅ Apply When</th><th class="no">❌ Don't Over-split When</th></tr>
      <tr><td>A class mixes unrelated concerns</td><td>Splitting creates 100 anemic 1-line classes</td></tr>
      <tr><td>Multiple teams edit same class for different reasons</td><td>The "responsibilities" always change together</td></tr>
    </table>
    <div class="callout info">🔍 <strong>Interview clue:</strong> class name has "And"/"Manager"/"Util" doing many things · "this class saves AND formats AND emails".</div>
    <div class="callout warn">⚠️ <strong>Common mistake:</strong> confusing "one responsibility" with "one method." A responsibility = one <em>actor/reason</em> for change, not one function.</div>
    </div>

    <!-- ============ O - OCP ============ -->
    <div class="card pillar-card">
    <h2 class="section" id="ocp"><span class="letter" style="background:#1565c0">O</span>Open/Closed Principle</h2>
    <div class="callout info">📜 <strong>Definition:</strong> Software entities should be <strong>open for extension, closed for modification</strong>. Add new behavior without editing existing code.</div>

    <h3 class="step">STEP 1 — Problem it solves</h3>
    <p>Every new feature forcing edits to tested, working code = high risk of regressions.</p>

    <h3 class="step">STEP 2 — Real-world analogy</h3>
    <p>🔌 <strong>Power strip:</strong> add a new device by plugging in — you don't rewire the wall. New sockets = extension, not modification.</p>

    <h3 class="step">STEP 3 — Bad vs Good (Visual)</h3>
    <div class="two-col">
      <div class="bad-box">
        <h4 class="no">❌ Bad — edit on every new type</h4>
        <div class="diagram"><div class="mermaid">
flowchart TD
    A["calculateArea(shape)"] --> B{"shape type?"}
    B -->|circle| C["pi*r*r"]
    B -->|square| D["s*s"]
    B -->|triangle?| E["EDIT THIS METHOD AGAIN"]
    style E fill:#c62828,color:#fff
        </div></div>
      </div>
      <div class="good-box">
        <h4 class="ok">✅ Good — polymorphic extension</h4>
        <div class="diagram"><div class="mermaid">
classDiagram
    class Shape {
        &lt;&lt;interface&gt;&gt;
        + area() double
    }
    class Circle
    class Square
    class Triangle
    Shape &lt;|.. Circle
    Shape &lt;|.. Square
    Shape &lt;|.. Triangle
        </div></div>
        <p>Add <span class="inline">Triangle</span> = new class. Zero edits to existing code.</p>
      </div>
    </div>

    <h3 class="step">STEP 4 — Code</h3>
<pre><code>// BAD - modify method for each new shape
double area(Shape s){
    if(s.type==CIRCLE) return Math.PI*s.r*s.r;
    else if(s.type==SQUARE) return s.side*s.side;
    // add triangle -> EDIT here again (risk!)
}

// GOOD - extend by adding classes
interface Shape { double area(); }
class Circle   implements Shape { public double area(){ return Math.PI*r*r; } }
class Square   implements Shape { public double area(){ return side*side; } }
class Triangle implements Shape { public double area(){ return 0.5*b*h; } } // NEW, no edits</code></pre>

    <div class="callout tip">🔗 <strong>Powered by:</strong> Polymorphism (Phase 0) + patterns like <strong>Strategy</strong> &amp; <strong>Factory</strong> (Phase 3).</div>
    <div class="callout info">🔍 <strong>Interview clue:</strong> growing <span class="inline">if/else</span> or <span class="inline">switch</span> on a type · "every time we add X we change this file".</div>
    <div class="callout warn">⚠️ <strong>Mistake:</strong> over-abstracting upfront for changes that never come (speculative generality). Apply OCP where change is <em>likely</em>.</div>
    </div>

    <!-- ============ L - LSP ============ -->
    <div class="card pillar-card">
    <h2 class="section" id="lsp"><span class="letter" style="background:#2e7d32">L</span>Liskov Substitution Principle</h2>
    <div class="callout info">📜 <strong>Definition:</strong> Subtypes must be <strong>substitutable</strong> for their base type <em>without breaking behavior</em>. If <span class="inline">S</span> is a subtype of <span class="inline">T</span>, code using <span class="inline">T</span> must work with <span class="inline">S</span>.</div>

    <h3 class="step">STEP 1 — Problem it solves</h3>
    <p>Inheritance that <em>looks</em> right but breaks expectations → surprises at runtime.</p>

    <h3 class="step">STEP 2 — The classic trap: Rectangle / Square</h3>
    <div class="two-col">
      <div class="bad-box">
        <h4 class="no">❌ Bad — Square IS-A Rectangle?</h4>
        <div class="diagram"><div class="mermaid">
flowchart TD
    A["Rectangle r = new Square()"] --> B["r.setWidth(5)"]
    B --> C["r.setHeight(4)"]
    C --> D["expect area = 20"]
    D --> E["Square forces w=h -> area=16"]
    E --> F["BROKEN expectation"]
    style F fill:#c62828,color:#fff
        </div></div>
      </div>
      <div class="good-box">
        <h4 class="ok">✅ Good — don't force the IS-A</h4>
        <div class="diagram"><div class="mermaid">
classDiagram
    class Shape {
        &lt;&lt;interface&gt;&gt;
        + area() double
    }
    class Rectangle
    class Square
    Shape &lt;|.. Rectangle
    Shape &lt;|.. Square
        </div></div>
        <p>Both implement <span class="inline">Shape</span> independently — no false inheritance.</p>
      </div>
    </div>

    <h3 class="step">STEP 3 — Another smell: throwing in override</h3>
<pre><code>// BAD - Ostrich IS-A Bird but can't fly
class Bird { void fly(){...} }
class Ostrich extends Bird {
    void fly(){ throw new UnsupportedOperationException(); } // breaks LSP!
}

// GOOD - separate capability
interface Bird {}
interface FlyingBird extends Bird { void fly(); }
class Sparrow implements FlyingBird { public void fly(){...} }
class Ostrich implements Bird {}   // simply doesn't have fly()</code></pre>

    <h4>LSP violation checklist 🚩</h4>
    <table>
      <tr><th>Red flag</th><th>Meaning</th></tr>
      <tr><td>Override throws <span class="inline">UnsupportedOperationException</span></td><td>Subtype can't honor the contract</td></tr>
      <tr><td>Override <em>strengthens</em> preconditions</td><td>Demands more than base → breaks callers</td></tr>
      <tr><td>Override <em>weakens</em> postconditions</td><td>Returns less than promised</td></tr>
      <tr><td>Empty / no-op override</td><td>Subtype doesn't really fit</td></tr>
    </table>
    <div class="callout info">🔍 <strong>Interview clue:</strong> "this subclass overrides but throws" · "Square breaks Rectangle tests" · <span class="inline">instanceof</span> checks before using a subtype.</div>
    </div>

    <!-- ============ I - ISP ============ -->
    <div class="card pillar-card">
    <h2 class="section" id="isp"><span class="letter" style="background:#ef6c00">I</span>Interface Segregation Principle</h2>
    <div class="callout info">📜 <strong>Definition:</strong> No client should be forced to depend on methods it doesn't use. Prefer <strong>many small interfaces</strong> over one fat one.</div>

    <h3 class="step">STEP 1 — Real-world analogy</h3>
    <p>🍽️ <strong>Restaurant menu:</strong> a fat single menu forcing every diner to read 500 items is painful. Separate menus (drinks, mains, desserts) let each pick what's relevant.</p>

    <h3 class="step">STEP 2 — Bad vs Good (Visual)</h3>
    <div class="two-col">
      <div class="bad-box">
        <h4 class="no">❌ Bad — fat interface</h4>
        <div class="diagram"><div class="mermaid">
classDiagram
    class Worker {
        &lt;&lt;interface&gt;&gt;
        + work()
        + eat()
        + sleep()
    }
    class Robot
    Worker &lt;|.. Robot
        </div></div>
        <p><span class="inline">Robot</span> forced to implement <span class="inline">eat()</span> &amp; <span class="inline">sleep()</span> → empty/garbage methods.</p>
      </div>
      <div class="good-box">
        <h4 class="ok">✅ Good — split interfaces</h4>
        <div class="diagram"><div class="mermaid">
classDiagram
    class Workable {
        &lt;&lt;interface&gt;&gt;
        + work()
    }
    class Eatable {
        &lt;&lt;interface&gt;&gt;
        + eat()
    }
    class Human
    class Robot
    Workable &lt;|.. Human
    Eatable &lt;|.. Human
    Workable &lt;|.. Robot
        </div></div>
        <p><span class="inline">Robot</span> implements only <span class="inline">Workable</span>.</p>
      </div>
    </div>

    <h3 class="step">STEP 3 — Code</h3>
<pre><code>// BAD
interface Worker { void work(); void eat(); void sleep(); }
class Robot implements Worker {
    public void work(){...}
    public void eat(){ /* nonsense */ }
    public void sleep(){ /* nonsense */ }
}

// GOOD
interface Workable { void work(); }
interface Eatable  { void eat(); }
class Human implements Workable, Eatable { ... }
class Robot implements Workable { public void work(){...} } // clean</code></pre>

    <div class="callout info">🔍 <strong>Interview clue:</strong> classes with empty method bodies · "implements X but half the methods throw / do nothing" · huge interface with 20 methods.</div>
    <div class="callout tip">🔗 <strong>Related:</strong> ISP is "SRP for interfaces."</div>
    </div>

    <!-- ============ D - DIP ============ -->
    <div class="card pillar-card">
    <h2 class="section" id="dip"><span class="letter" style="background:#c62828">D</span>Dependency Inversion Principle</h2>
    <div class="callout info">📜 <strong>Definition:</strong> High-level modules should not depend on low-level modules. <strong>Both should depend on abstractions.</strong> Abstractions shouldn't depend on details; details depend on abstractions.</div>

    <h3 class="step">STEP 1 — Real-world analogy</h3>
    <p>🔌 <strong>Wall socket standard:</strong> your laptop charger depends on the <em>socket interface</em>, not on a specific power plant. Swap the power source freely.</p>

    <h3 class="step">STEP 2 — Bad vs Good (Visual)</h3>
    <div class="two-col">
      <div class="bad-box">
        <h4 class="no">❌ Bad — high-level glued to low-level</h4>
        <div class="diagram"><div class="mermaid">
flowchart TD
    A["NotificationService"] --> B["new EmailSender()"]
    B --> C["Want SMS? Edit NotificationService"]
    style C fill:#c62828,color:#fff
        </div></div>
      </div>
      <div class="good-box">
        <h4 class="ok">✅ Good — both depend on abstraction</h4>
        <div class="diagram"><div class="mermaid">
classDiagram
    class NotificationService
    class MessageSender {
        &lt;&lt;interface&gt;&gt;
        + send(msg)
    }
    class EmailSender
    class SmsSender
    NotificationService --> MessageSender
    MessageSender &lt;|.. EmailSender
    MessageSender &lt;|.. SmsSender
        </div></div>
      </div>
    </div>

    <h3 class="step">STEP 3 — The "inversion" visual</h3>
    <div class="diagram"><div class="mermaid">
flowchart LR
    subgraph Before["Before (direct)"]
      H1["High-level"] --> L1["Low-level detail"]
    end
    subgraph After["After (inverted)"]
      H2["High-level"] --> ABS["Abstraction (interface)"]
      L2["Low-level detail"] --> ABS
    end
    style ABS fill:#1565c0,color:#fff
    </div></div>
    <p>The arrow from low-level <strong>flips</strong> to point at the abstraction — that's the "inversion."</p>

    <h3 class="step">STEP 4 — Code</h3>
<pre><code>// BAD - tight coupling
class NotificationService {
    private EmailSender sender = new EmailSender(); // concrete!
    void notify(String m){ sender.send(m); }
}

// GOOD - depend on abstraction + inject
interface MessageSender { void send(String m); }
class EmailSender implements MessageSender { public void send(String m){...} }
class SmsSender   implements MessageSender { public void send(String m){...} }

class NotificationService {
    private final MessageSender sender;
    NotificationService(MessageSender sender){ this.sender = sender; } // injected
    void notify(String m){ sender.send(m); }
}
// new NotificationService(new SmsSender()); // swap freely</code></pre>

    <div class="callout tip">🔗 <strong>Leads to:</strong> Dependency Injection &amp; IoC (Phase 5). DIP is the principle; DI is the technique.</div>
    <div class="callout info">🔍 <strong>Interview clue:</strong> <span class="inline">new ConcreteClass()</span> inside business logic · "hard to unit test because it creates real DB/email" · can't mock dependencies.</div>
    </div>

    <!-- ============ DECISION TREE ============ -->
    <h2 class="section" id="tree">🌳 SOLID Decision Tree</h2>
    <div class="diagram"><div class="mermaid">
flowchart TD
    Start["Reviewing a class/design"] --> Q1{"Does it do more than one job?"}
    Q1 -->|Yes| SRP["Apply SRP - split it"]
    Q1 -->|No| Q2{"Adding a type forces editing existing code?"}
    Q2 -->|Yes| OCP["Apply OCP - polymorphism/Strategy"]
    Q2 -->|No| Q3{"Subclass breaks parent's contract?"}
    Q3 -->|Yes| LSP["Apply LSP - fix hierarchy"]
    Q3 -->|No| Q4{"Class forced to implement unused methods?"}
    Q4 -->|Yes| ISP["Apply ISP - split interface"]
    Q4 -->|No| Q5{"High-level code news-up concrete classes?"}
    Q5 -->|Yes| DIP["Apply DIP - inject abstraction"]
    Q5 -->|No| Clean["Design is SOLID"]
    style SRP fill:#6a1b9a,color:#fff
    style OCP fill:#1565c0,color:#fff
    style LSP fill:#2e7d32,color:#fff
    style ISP fill:#ef6c00,color:#fff
    style DIP fill:#c62828,color:#fff
    style Clean fill:#2e7d32,color:#fff
    </div></div>

    <!-- ============ SMELLS ============ -->
    <h2 class="section" id="smells">👃 Code Smell → Which Principle?</h2>
    <table>
      <tr><th>You see this smell…</th><th>Violated principle</th><th>Fix</th></tr>
      <tr><td>God class doing DB + logic + UI</td><td class="no">SRP</td><td>Split by responsibility</td></tr>
      <tr><td>Growing <span class="inline">switch(type)</span> / if-else chains</td><td class="no">OCP</td><td>Polymorphism / Strategy</td></tr>
      <tr><td>Override throws or returns nonsense</td><td class="no">LSP</td><td>Fix or break the hierarchy</td></tr>
      <tr><td>Empty method bodies to satisfy interface</td><td class="no">ISP</td><td>Split into small interfaces</td></tr>
      <tr><td><span class="inline">new Concrete()</span> in business logic, untestable</td><td class="no">DIP</td><td>Inject an abstraction</td></tr>
    </table>

    <!-- ============ INTERVIEW ============ -->
    <h2 class="section" id="interview">🎤 Interview Mode — Rapid Fire</h2>
    <div class="card">
      <p><span class="badge b-blue">Q</span><strong>"Which SOLID principle does a giant if/else on payment type violate, and how do you fix it?"</strong></p>
      <p><span class="badge b-green">A</span><strong>OCP</strong>. Replace the conditional with a <span class="inline">PaymentMethod</span> interface and one class per type (Strategy pattern). New payment = new class, zero edits to existing code. Bonus: also improves <strong>SRP</strong>.</p>
    </div>
    <div class="card">
      <p><span class="badge b-blue">Q</span><strong>"Square extends Rectangle — what's wrong?"</strong></p>
      <p><span class="badge b-green">A</span>Violates <strong>LSP</strong>. Setting width/height independently breaks for Square (it forces them equal), so a Square can't substitute a Rectangle. Fix: both implement a <span class="inline">Shape</span> abstraction instead of inheriting.</p>
    </div>
    <div class="card">
      <p><span class="badge b-blue">Q</span><strong>"Your service does new Database() inside it — why is that bad?"</strong></p>
      <p><span class="badge b-green">A</span>Violates <strong>DIP</strong>. High-level logic is glued to a concrete low-level detail → can't swap or mock for tests. Inject a <span class="inline">Repository</span> interface via constructor.</p>
    </div>
    <div class="callout trap">🚩 <strong>Red flags interviewers watch for:</strong> can't name the 5 principles · explains SRP as "one method" · over-engineers tiny code with 10 interfaces · doesn't connect OCP→Strategy or DIP→DI.</div>

    <!-- ============ CHEAT SHEET ============ -->
    <h2 class="section" id="cheatsheet">📊 SOLID Cheat Sheet</h2>
    <table>
      <tr><th>Letter</th><th>Principle</th><th>One-liner</th><th>Trigger / Smell</th><th>Tool</th></tr>
      <tr><td><strong>S</strong></td><td>Single Responsibility</td><td>One reason to change</td><td>God class</td><td>Split classes</td></tr>
      <tr><td><strong>O</strong></td><td>Open/Closed</td><td>Extend, don't modify</td><td>Growing if/else on type</td><td>Polymorphism, Strategy</td></tr>
      <tr><td><strong>L</strong></td><td>Liskov Substitution</td><td>Subtypes must fit</td><td>Override throws/empty</td><td>Fix hierarchy</td></tr>
      <tr><td><strong>I</strong></td><td>Interface Segregation</td><td>No fat interfaces</td><td>Empty method bodies</td><td>Small interfaces</td></tr>
      <tr><td><strong>D</strong></td><td>Dependency Inversion</td><td>Depend on abstractions</td><td><span class="inline">new Concrete()</span> in logic</td><td>DI / interfaces</td></tr>
    </table>

    <div class="callout tip">🏆 <strong>Golden thread:</strong> SOLID principles work together — DIP enables OCP, ISP supports SRP, LSP guards inheritance. Design patterns (Phase 3) are concrete recipes that <em>implement</em> these principles.</div>

    <!-- NEXT -->
    <h2 class="section" id="next">⏭️ Coming Next</h2>
    <div class="callout info">
      <strong>PHASE 2 — UML</strong>: Class · Sequence · Activity · State diagrams — the visual language you'll use to communicate every LLD design. 👉 <a href="LLD_Mastery_Phase2_UML.html"><strong>Open Phase 2 — UML »</strong></a><br>Then Phase 3 Design Patterns with full comparison tables.
    </div>

    <footer>🎓 LLD Mastery · Phase 1 of 6 · White-background visual guide · Mermaid.js diagrams (CDN needs internet). Previous: <a href="LLD_Mastery_Phase0_OOP.html">Phase 0 — OOP</a>.</footer>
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
