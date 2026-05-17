# switch-craft
Fintech engineering notes from the switch room — C++, Go, payment protocols, and systems that move money.

---

Most payment engineering knowledge never leaves private Confluence wikis, internal Slack threads, and the heads of engineers who've spent years in regulated environments.

This is my attempt to change that — at least a little.

`switch-craft` is where I document real patterns, hard-won decisions, and the kind of context that only comes from building financial switch systems in production. Not tutorials. Not toy examples. Notes from the trenches.

---

## What lives here

### ⚙️ C++ Systems & Performance
Low-level mechanics that matter in always-on financial infrastructure.

- **Struct Alignment & Packing in Shared Memory**  
  How compiler-inserted padding silently inflates transaction structs, why it matters in multi-process switch architectures, and how reordering fields for natural alignment eliminates it — measurable footprint reduction, zero functional change.

- **Shared Memory IPC Patterns for Payment Switches**  
  Multi-process design in EFT switch systems: how processes share transaction state safely, crash recovery strategies, and why `mmap` + semaphores beats message queues on latency-sensitive paths.

- **Memory Lifecycle in Long-Running Financial Processes**  
  Heap fragmentation, allocation patterns, and how to reason about memory in processes that run for months without restart.

---

### 🌐 Payment Protocols & Network Integration
The stuff network specs mention but don't fully explain.

- **ISO 8583 — A Practical Field Reference**  
  The fields that actually matter for Visa/Mastercard integrations, bitmap parsing in C++, and the edge cases the spec glosses over.

- **Integrating Visa & Mastercard into a Core Switch**  
  Real notes from a production integration — certification gotchas, message flow, reversal handling, and reconciliation patterns that hold up under load.

- **UPI in a Switch Environment**  
  NPCI spec quirks, timeout handling, reversal flows, and settlement reconciliation from an EFT switch perspective.

- **EMV 3DS Authentication — Implementation Notes**  
  How the 3D Secure flow works end-to-end: ACS, Directory Server, the frictionless vs. challenge path decision, and what happens when timeouts cascade into chargebacks.

- **EFT vs. POS Switch Architecture — Where They Diverge**  
  The architectural decisions that separate an EFT switch from a POS switch, and why those differences matter when you're asked to build both.

---

### 🔄 Go for Systems Engineers
Practical Go from the perspective of someone who came from C++.

- **Migrating a C++ Payment Module to Go — What Actually Changes**  
  Not a language comparison. A write-up of what the migration actually looked like: struct parity, error handling philosophy, the things Go does better, and where you'll miss C++.

- **Allocation Patterns to Avoid in High-Throughput Go**  
  Go's GC is fine until it isn't. `sync.Pool`, escape analysis, and the allocations that surface under real transaction load.

- **Structuring a Go Payment Service Without Losing Your Mind**  
  Interface design, error wrapping, and the project layout patterns that scale when you're building compliance-sensitive financial software.

---

### 🗄️ Oracle & Database Engineering
Databases in financial systems aren't like other databases.

- **Schema Design for EFT Transaction Tables**  
  Partition strategy, index design, and the stored procedure patterns that survive high TPS without locking the world.

- **Query Optimization for Real-Time Settlement Queries**  
  The queries that look fine in dev and fall apart under load — and how to fix them before your SLA does.

---

### 🏦 Fintech Systems Thinking
Broader architectural and domain write-ups.

- **How a Financial Switch Actually Works**  
  An honest explanation of the EFT switch — request flow, authorization, clearing, settlement, and reversal — written for engineers, not product managers.

- **Fraud Signal Design in Payment Systems**  
  What fraud management actually looks like at the switch layer — velocity checks, pattern matching, and the tradeoffs between false positive rate and chargeback exposure.

- **Clearing vs. Settlement — Why Engineers Get This Wrong**  
  A precise explanation of two terms that get conflated constantly, with real consequences for system design.

---

## About this repo

```
Status        : 🟡 Actively building out
Format        : Write-ups, reference notes, annotated examples
Code samples  : Where they add clarity — not for the sake of it
Audience      : Backend engineers working in or moving into fintech
```

Most of my day-to-day work lives in private infrastructure. This is the shareable surface of 4+ years building payment systems in production — at Volane International, working on EFT/POS switch systems, Visa/Mastercard/UPI integrations, banking applications, and systems serving 100,000+ customers.

---

## Get in touch

If something here is wrong, incomplete, or you want to talk payment systems:

**Krishna Prasad**  
📧 krishnaprasadr197@gmail.com  
🌐 https://therealcayde.github.io/

---

*Built in the switch room. Documented for the next engineer who needs it.*
