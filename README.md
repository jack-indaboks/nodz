# nōdz kernel

Minimalist, atomic, JSON-native knowledge graph engine

---

## Overview

**nōdz kernel** turns JSON documents into a *linkable knowledge graph*. Each piece of information is stored as a self‑contained object called a **nod**, and any nod can reference (or "mirror") another—so the *same* fact can live in many places without duplication.

Use nōdz if you need:

- **Hard‑link‑style reuse:** one source of truth that can appear in multiple contexts.
- **Schema‑less flexibility:** attach any JSON‑serializable fields you like.
- **Deterministic traversal:** programmatically walk the graph and always get the same result.
- **Zero runtime dependencies:** a single ES‑module class you can drop into Node, Deno, or the browser.

Behind the scenes, the kernel is just one class—`Nodz`—and it never executes code or enforces business rules. You decide how and where to store the JSON; nōdz handles IDs, links, and re‑hydration.

## Quick Start

```sh
npm install nodz
```

```ts
import { Nodz } from "nodz";

const nod = new Nodz({ title: "My first nod" });
const child = nod.create({ type: "subconcept" });
```

---

## Core Principles

- **Minimalism:** The kernel deals only with data—no built‑in business logic or execution layer.
- **Atomicity:** Every nod is a self‑contained, uniquely identifiable object.
- **Composition:** nodz can reference (inherit from) and include other nodz without duplication.
- **Deterministic Mirroring:** Graph traversal and mirroring return predictable results.

## Data Model

Each `Nodz` instance stores:

- `id` (unique nod ID, UUID-like)
- `_nōdz` (array of child nod IDs)
- `_supernōdz` (array of nod IDs this nod inherits from, for composition)
- Any number of arbitrary, JSON-safe data fields

## API Overview

Interact with the kernel through the `Nodz` class and its instance methods:

```ts
import { Nodz } from "nodz";

const root = new Nodz();
const child = root.create({ title: "Child nod" });
```

---

## Mirroring

Child nodz are stored only as reference IDs inside their parent. When a nod is loaded, those references are automatically **re‑hydrated** into live `Nodz` instances. Because every reference points to the *same* underlying nod, a single nod can appear in multiple places as a first‑class citizen—much like Unix hard links or Workflowy mirrors.

- Re‑hydration stops after 12 levels to prevent runaway recursion.
- Cycles are detected so your app won’t hang.

## Persistence

The kernel expects a JSON‑based storage backend provided by the host app—flat files, IndexedDB, SQLite, or anything that can read/write JSON.

## License & Governance

- **License:** MIT
- **Funding:** Voluntary donations, not-for-profit
- **Governance:** BDFL with open community contributions

## Roadmap

- **MVP (current):** Kernel core, CLI shim, minimal API focusing on nod creation, linking, serialization, and re‑hydration.

Planned features (extensions, flagship app, etc.) will be documented after the MVP is stable.

