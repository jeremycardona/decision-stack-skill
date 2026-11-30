# The Lighter Task — Construction Layer

**Source:** Inspired by progressive overload in strength training — adapted as a heuristic for software construction.
**Layer Role:** Build iteratively from the lightest possible working solution, adding complexity one rep at a time.
**Applies to:** Implementation of DDD aggregates, feature construction, refactoring cycles, Rust development.

---

## Core Philosophy

> "Start where you can lift, build up from there."

Most software projects fail not because the final architecture is wrong, but because they try to lift the heaviest weight on the first rep. The Lighter Task inverts this: start with a **base case** — the simplest thing that could possibly work — and **progressively add weight**. Each iteration is a complete, working system at a higher level of complexity.

The analogy is strength training:
- **Warm-up set:** Light weight, high confidence. You know you can do it.
- **Working sets:** Add plates. Each rep is harder but your form is already established.
- **Failure point:** You find the edge of your current capability. That tells you where to work next.
- **Deload:** Sometimes you need to drop weight and rebuild with better form.

---

## The Rep Model

Each "rep" follows a consistent pattern:

```mermaid
flowchart TB
    subgraph One_Rep["One Rep (Iteration)"]
        A[Start with<br/>current base] --> B[Add one<br/>complexity plate]
        B --> C[Verify it<br/>compiles / works]
        C --> D{Does it hold?}
        D -->|Yes| E[This is your<br/>new base]
        D -->|No| F[Drop weight,<br/>refine form]
        F --> B
    end

    style A fill:#2d3748,stroke:#718096,color:#e2e8f0
    style B fill:#2d3748,stroke:#718096,color:#e2e8f0
    style C fill:#2d3748,stroke:#718096,color:#e2e8f0
    style D fill:#4a5568,stroke:#718096,color:#e2e8f0
    style E fill:#2d3748,stroke:#718096,color:#e2e8f0
    style F fill:#2d3748,stroke:#718096,color:#e2e8f0
```

### What counts as "adding weight"?

| Dimension | Example |
|---|---|
| **Error handling** | Start with `unwrap()`, graduate to `?` + `Result`, then add meaningful error types |
| **State complexity** | Enum with 2 variants → 3 → 4, never all at once |
| **Persistence** | In-memory Vec → simple file store → database |
| **Concurrency** | Single-thread → async/tokio → multi-actor with channels |
| **Type rigor** | Strings → newtypes → generics with trait bounds |
| **API surface** | One function → module → crate with public/private boundaries |
| **Validation** | Trust user input → basic guard clauses → refined type-level validation |

---

## The Progressive Loading Curve

```mermaid
%%{init: {"theme": "dark", "themeVariables": {"darkMode": true}}}%%
flowchart LR
    subgraph Session_1["Session 1"]
        direction TB
        B1[Base Case<br/>Single order,<br/>one product,<br/>no error handling] --> V1[✓ Compiles<br/>Produces output]
    end

    subgraph Session_2["Session 2"]
        direction TB
        B2[Add line items,<br/>basic validation<br/>enums for state] --> V2[✓ Compiles<br/>Tests pass]
    end

    subgraph Session_3["Session 3"]
        direction TB
        B3[Add Result types,<br/>persistence trait,<br/>one test] --> V3[✓ Compiles<br/>All tests]
    end

    subgraph Session_N["Session N"]
        direction TB
        BN[Full aggregate<br/>with concurrency,<br/>domain events] --> VN[✓ Compiles<br/>Integration tests]
    end

    Session_1 --> Session_2 --> Session_3 --> Session_N

    style B1 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style V1 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style B2 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style V2 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style B3 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style V3 fill:#2d3748,stroke:#718096,color:#e2e8f0
    style BN fill:#2d3748,stroke:#718096,color:#e2e8f0
    style VN fill:#2d3748,stroke:#718096,color:#e2e8f0
```

---

## The Five Rules

1. **Every rep must compile.** If you break the build, you're lifting too heavy. Drop a plate and find the weight you can handle.
2. **One plate at a time.** Never add error handling + persistence + concurrency in the same rep. Each rep adds exactly one dimension of complexity.
3. **The base case is sacred.** It is your "easy bar" — something you know you can hit. Whenever you're stuck, go back to the base case and add one fewer plate.
4. **Deload when stuck.** If you hit a wall — borrow checker fighting you, model doesn't hold, tests impossible to write — don't push through. Drop back to the last working state and approach from a different angle.
5. **Form > weight.** Clean, idiomatic Rust at a lower complexity level is worth more than clever, over-engineered code at a higher one. Always.

---

## Application to This Project

### Example: Building the Order Aggregate

**Session 1 (Base Case — the "empty bar")**
```rust
struct Order {
    id: String,
    customer_id: String,
    items: Vec<(String, u32)>,  // (sku, qty)
    total: f64,
}
fn create_order(...) -> Order { ... }
```
- No error handling (`String` IDs, `f64` money)
- Single-thread, in-memory
- Compiles? Good. That's the base.

**Session 2 (Add weight: better types)**
```rust
struct OrderId(pub String);
struct SKU(pub String);
struct Money(pub f64);  // or use `rust_decimal`
struct OrderLine { sku: SKU, qty: u32, price: Money }

struct Order {
    id: OrderId,
    customer_id: CustomerId,
    items: Vec<OrderLine>,
    total: Money,
}
```
- `OrderId` and `SKU` newtypes replace raw strings
- Compiles? Good. New base.

**Session 3 (Add weight: state machine)**
```rust
enum OrderState { Open, Paid, Fulfilled, Cancelled }

struct Order {
    id: OrderId,
    customer_id: CustomerId,
    items: Vec<OrderLine>,
    total: Money,
    state: OrderState,
}
```
- State transitions enforced through methods, not direct mutation
- Compiles? Next rep.

**Session 4 (Add weight: Result-based error handling)**
```rust
enum OrderError { InvalidState, InsufficientStock, LineItemNotFound }
fn add_item(&mut self, sku: SKU, qty: u32) -> Result<(), OrderError> { ... }
fn transition(&mut self, to: OrderState) -> Result<(), OrderError> { ... }
```

...and so on, session by session.

---

## Interfacing with Other Layers

| Layer | Relationship |
|---|---|
| **Design Thinking** | Each rep should be guided by a testable hypothesis from Design Thinking. "This prototype tests whether a Cashier can complete an order in 3 taps." Build the lightest version that answers that question. |
| **DDD** | DDD tells you *what the aggregates are*. The Lighter Task tells you *how to build each one*. A bounded context might take 10-15 sessions to reach full weight. |
| **ADRs** | Record the weight progression. "Session 4: chose `rust_decimal` over `f64` for Money." Future-you will appreciate knowing why a particular plate was added. |

---

## When to Deload

Recognizable patterns:
- A session that doesn't compile by the end → you added too much weight
- You're fighting the borrow checker for >15 minutes → approach the memory model differently
- Tests become fragile or hard to write → your aggregate boundary may be wrong
- You find yourself writing comments to explain complexity → the code is too heavy

Deload strategy: revert to the last working base, identify *one* plate you can keep, and proceed from there. The weight will still be there for the next rep.

---

## Comparison to Other Approaches

| Approach | Core Idea | Weakness |
|---|---|---|
| The Lighter Task | Progressive overload, compile always | Can feel slow early on |
| TDD | Test-first, red-green-refactor | Focuses on correctness, not architectural weight |
| Spike & Stabilize | Exploratory code then harden | Can accumulate technical debt between phases |
| Pure Agile | Deliver small increments | Lacks the "build muscle" metaphor for architectural depth |

The Lighter Task is **complementary** to TDD — test-first for correctness, progressive-load for architectural complexity. Best used together.

---

## References

- Inspired by progressive overload in strength training (periodization, linear progression)
- Related concept: "Make it work, make it right, make it fast" — Kent Beck's design phases
- Related concept: "Walking skeleton" — an end-to-end system that does almost nothing but integrates all the moving parts
- Rust-specific: The compiler as spotter metaphor — Rust won't let you lift with bad form
