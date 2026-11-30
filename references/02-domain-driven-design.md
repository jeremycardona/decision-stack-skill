# Domain-Driven Design — Organization Layer

**Source:** Eric Evans, "Domain-Driven Design: Tackling Complexity in the Heart of Software" (2003)
**Layer Role:** Carve the domain into scalable, internally-consistent models.
**Applies to:** System architecture, module decomposition, aggregate boundaries, entity modeling, ubiquitous language.

---

## Core Philosophy

> "The heart of the software is its ability to solve a domain problem — all other features are secondary."

DDD is not about databases, frameworks, or microservices. It is about **understanding the domain deeply** and letting the architecture emerge from that understanding. For a complex, long-lived system — a hybrid cafe + online store with role systems, multi-location, RPG mechanics — this is the difference between a codebase you can still navigate in year 3 and one you're afraid to touch.

---

## Strategic Design — Carving the World

### Bounded Contexts
A bounded context is a **semantic boundary** around a model. Inside it, terms have specific, consistent meaning. Outside, they may mean something different.

**Example:** "Customer" in the **Ordering** context has a shipping address and payment method. "Customer" in the **Character/Tier** context has an XP score, tier level, and role affinity. These are *different models* that happen to refer to the same real-world person.

### Ubiquitous Language
A shared language between developers, domain experts, and the business. Every term is precise. No translation layer between how the business talks and how the code is structured.

### Context Map
A diagram showing bounded contexts and their relationships (relationships, downstream/upstream, shared kernels, etc.).

---

## Tactical Design — Building the Model

### Entity
An object with a distinct identity that runs through time. Two entities with the same attributes are still different if they have different IDs.
- *Example: a `Customer` — even if they change their name, they're still the same customer.*

### Value Object
An object defined solely by its attributes. Immutable, interchangeable.
- *Example: `Money(amount: f64, currency: Currency)`, `ShippingAddress { street, city, zip }`. Two addresses with the same values are equivalent.*

### Aggregate
A cluster of entities and value objects treated as a single unit. One **Aggregate Root** guards access to the whole cluster. External references only point to the root.
- *Example: An `Order` aggregate root owns `OrderLine`s. You load the whole aggregate or none of it. Consistency boundaries.*

### Domain Event
Something that happened in the domain that other parts of the system care about.
- *Example: `OrderPlaced`, `CustomerTierUpgraded`, `InventoryDepleted`.*

### Repository
A collection-like interface for retrieving aggregates from persistent storage. Keeps the domain model ignorant of infrastructure.

### Domain Service
A stateless operation that doesn't naturally fit on an entity or value object. Encapsulates domain logic that involves multiple aggregates.

---

## Process Flow

```mermaid
flowchart TB
    subgraph Strategic["Strategic Design"]
        direction LR
        A[Explore Domain] --> B[Identify<br/>Bounded Contexts]
        B --> C[Establish<br/>Ubiquitous Language]
        C --> D[Map Context<br/>Relationships]
    end

    subgraph Tactical["Tactical Design"]
        direction LR
        E[Define<br/>Aggregates] --> F[Identify Entities<br/>& Value Objects]
        F --> G[Model Domain<br/>Events & Services]
        G --> H[Design<br/>Repositories]
    end

    Strategic -->|Feeds into| Tactical

    style Strategic fill:#2d3748,stroke:#718096,color:#e2e8f0
    style Tactical fill:#2d3748,stroke:#718096,color:#e2e8f0
```

### The Refactoring Loop

```mermaid
flowchart LR
    D[Deepen<br/>Understanding] --> R[Refactor Model]
    R --> L[Re-evaluate<br/>Bounded Contexts]
    L --> D

    D -.->|Insight triggers| R
    R -.->|New boundaries emerge| L

    style D fill:#2d3748,stroke:#718096,color:#e2e8f0
    style R fill:#2d3748,stroke:#718096,color:#e2e8f0
    style L fill:#2d3748,stroke:#718096,color:#e2e8f0
```

---

## Application to This Project

### Proposed Bounded Contexts (initial — will evolve)

| Context | Core Concept | Aggregate Root(s) |
|---|---|---|
| **Ordering** | Customer places an order (in-store or online) | `Order` |
| **Payment** | Payment processing, refunds, reconciliation | `Transaction` |
| **Inventory** | Stock tracking, location-based stock, alerts | `StockItem` |
| **Customer** | Customer identity, profile, account history | `Customer` |
| **Character** | RPG tier system, XP, achievements, roles | `PlayerCharacter` |
| **Employee** | Staff records, class assignments, shift history | `Employee`, `Shift` |
| **Location** | Multi-location management, configuration | `Location` |
| **Shipping** | Label generation, carrier integration, tracking | `Shipment` |
| **Pricing** | Product pricing, modifiers, discounts, promotions | `PriceRule` |
| **Fulfillment** | Packing, staging, handoff to shipping | `PickList`, `Package` |

### Ubiquitous Language Example

Instead of:
- "user role" (ambiguous — customer role? employee role? system permission?)
- "item" (ambiguous — inventory item? line item? menu item?)

Use:
- **"Character Class"** — the employee's functional role (Cashier, Packer, Stocker, Manager)
- **"Customer Tier"** — the customer's progression level (Guest → Member → Regular → VIP)
- **"SKU"** — a stockable product unit
- **"Line Item"** — an entry on an order referencing a SKU with quantity and price
- **"Station"** — a physical or logical position in a location (counter, packing bench, etc.)

### Rust-Specific Mapping

| DDD Concept | Rust Mapping |
|---|---|
| Entity | Struct with `Id` newtype, `PartialEq` by identity only |
| Value Object | Struct with `#[derive(Copy, Clone, PartialEq)]`, immutability |
| Aggregate Root | Struct owning its children, no public `Vec`/direct mutation — exposed through methods |
| Domain Event | Enum variants in a domain events module |
| Repository | Trait in the domain layer, impl in the infrastructure layer |
| Illegal State | Enforce with types — `SealedOrder` vs `OpenOrder`, not boolean flags |
| Module Boundary | Crate / module with `pub(crate)` visibility, minimal public API |

---

## Interfacing with Other Layers

| Layer | Relationship |
|---|---|
| **Design Thinking** | DDD takes the POV from Design Thinking and asks: "What bounded context does this live in? What aggregates need to exist?" |
| **The Lighter Task** | Start with one aggregate (e.g. `Order` in the Ordering context). Get it compiling. Then add the next aggregate. Then connect contexts. One rep at a time. |
| **ADRs** | Every bounded context boundary, aggregate design choice, and language definition should be recorded. "Why is this a separate context?" is exactly what ADRs capture. |

---

## Principles to Hold

1. **The domain model is the heart.** Infrastructure is secondary. Persistence, HTTP, frameworks — all serve the domain, not the other way around.
2. **Smaller aggregates.** A common mistake is making aggregates too large. Smaller aggregates = better concurrency, clearer boundaries, fewer merge conflicts.
3. **Bounded contexts are political boundaries.** They reflect how the business actually thinks about the world. Don't force-fit technical boundaries onto domain logic.
4. **Invest in the model early.** A wrong model propagated for a year is expensive. Take the time to get the ubiquitous language right before writing infrastructure.
5. **Refactor ruthlessly.** As understanding deepens, the model *must* change. This is not a sign of failure — it's the whole point.

---

## References

- Eric Evans — "Domain-Driven Design: Tackling Complexity in the Heart of Software"
- Vaughn Vernon — "Implementing Domain-Driven Design"
- Alberto Brandolini — "Event Storming" (great for discovering bounded contexts collaboratively)
- Martin Fowler — bliki entries on Bounded Context, Aggregate, Value Object
