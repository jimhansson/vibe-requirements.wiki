# Requirements Report

## Documents (1)

### SDD-MAIN-001 — Software Design Description

**Kind:** document | **Status:** draft

**Traceability:**

- `[part-of]` ← DESIGN-CH-1
- `[part-of]` ← DESIGN-CH-2
- `[part-of]` ← DESIGN-CH-5
- `[part-of]` ← DESIGN-CH-5-1
- `[part-of]` ← DESIGN-CH-6
- `[part-of]` ← DESIGN-CH-6-2
- `[part-of]` ← DESIGN-CH-6-3
- `[part-of]` ← DESIGN-CH-6-4
- `[part-of]` ← DESIGN-CH-7-1
- `[part-of]` ← DESIGN-CH-7-2

---

## Design-notes (10)

### DESIGN-CH-1 — Architecture Overview

**Kind:** design-note | **Status:** approved

The tool discovers requirement files automatically by scanning the entire
repository for recognized file extensions (e.g., `.yaml`/`.yml` files
containing a top-level `id` field). Projects may optionally add a
`.vibe-req.yaml` configuration file at the repository root to provide glob
patterns that restrict or extend discovery. The directory layout below is
the **recommended convention** produced by `vibe-req init`; it is not
enforced:

```
project-repo/
├── requirements/
│   ├── sys/          # System-level requirements (recommended)
│   ├── sw/           # Software requirements (recommended)
│   ├── hw/           # Hardware requirements (recommended)
│   └── safety/       # Safety / regulatory requirements (recommended)
├── stories/          # User stories (recommended)
├── design/           # System design documents (SDD) (recommended)
├── tests/            # Test cases (recommended)
├── external/         # Normative references (standards, directives) (recommended)
└── .vibe-req.yaml    # Optional configuration (glob patterns, ID prefix, schema version, …)

          ┌──────────────────────────────────────┐
          │          vibe-req  (binary)          │
          │                                      │
          │  ┌─────────┐  ┌──────────────────┐   │
          │  │   CLI   │  │   GUI (optional) │   │
          │  └────┬────┘  └────────┬─────────┘   │
          │       │                │             │
          │  ┌────▼────────────────▼──────────┐  │
          │  │         Core Library           │  │
          │  │  parser · validator · linker   │  │
          │  │  reporter · tracer             │  │
          │  └────────────────────────────────┘  │
          └──────────────┬───────────────────────┘
                         │ reads / writes
                    ┌────▼────┐
                    │  files  │  (YAML, …)
                    └─────────┘
```


**Tags:**

- architecture
- overview

**Traceability:**

- `[elaborates]` → REQ-001
- `[elaborates]` → REQ-005
- `[elaborates]` → REQ-006
- `[part-of]` → SDD-MAIN-001
- `[verifies]` ← TC-CONFIG-001

---

### DESIGN-CH-2 — YAML parsing architecture

**Kind:** design-note | **Status:** draft

YAML parsing is split into focused helpers for entity parsing, link parsing,
and shared scalar extraction. This keeps the parser maintainable while still
supporting multi-document streams and traceability aliases.


**Traceability:**

- `[part-of]` → SDD-MAIN-001
- `[elaborates]` → REQ-002
- `[elaborates]` → REQ-007
- `[elaborates]` → REQ-008
- `[verifies]` ← TC-YAML-SIMPLE-001

---

### DESIGN-CH-5 — In-Memory Graph Model (Triplet Store)

**Kind:** design-note | **Status:** approved

To support fast traceability queries and GUI editing, the core model should
maintain an in-memory triplet store:

```
(subject, predicate, object)
```

Examples:

```
(REQ-SW-001, derives-from, REQ-SYS-005)
(REQ-SW-001, implemented-in, src/auth/login.c)
(TC-SW-001, verifies, REQ-SW-001)
(REQ-SW-001, cites, EU-2016-679:article:32)
```

Suggested internal structures:

- `triples: Vec<Triple>` (or equivalent)
- `by_subject: HashMap<EntityId, Vec<TripleId>>`
- `by_object: HashMap<EntityId, Vec<TripleId>>`
- `by_predicate: HashMap<Relation, Vec<TripleId>>`

This keeps write operations simple while enabling efficient traversal for
`trace`, `lint`, and GUI graph views.


**Tags:**

- architecture
- triplet-store
- graph-model

**Traceability:**

- `[part-of]` → SDD-MAIN-001
- `[part-of]` ← DESIGN-CH-5-1
- `[part-of]` ← DESIGN-CH-5-2
- `[part-of]` ← DESIGN-CH-5-3
- `[part-of]` ← DESIGN-CH-5-4
- `[verifies]` ← TC-TRIPLET-STORE-001

---

### DESIGN-CH-5-1 — TripletStore inverse inference

**Kind:** design-note | **Status:** draft

Known relation pairs such as `implements` and `implemented-by` are inferred
so users can author a single direction while the tool still answers queries
in both directions.

Inferred triples are marked as derived so reporting can suppress them when
only declared links should be shown.


**Traceability:**

- `[part-of]` → SDD-MAIN-001
- `[part-of]` → DESIGN-CH-5
- `[verifies]` ← TC-TRIPLET-STORE-001

---

### DESIGN-CH-6 — Entity-Component-Inspired Domain Model

**Kind:** design-note | **Status:** approved

An ECS-inspired model can separate common, regular fields from irregular,
type-specific fields without deep inheritance trees.


**Tags:**

- architecture
- ecs
- domain-model

**Traceability:**

- `[part-of]` → SDD-MAIN-001
- `[refines]` ← DESIGN-CH-12
- `[refines]` ← DESIGN-CH-12-8
- `[part-of]` ← DESIGN-CH-6-1
- `[part-of]` ← DESIGN-CH-6-2
- `[part-of]` ← DESIGN-CH-6-3
- `[part-of]` ← DESIGN-CH-6-4
- `[part-of]` ← DESIGN-CH-6-5
- `[part-of]` ← DESIGN-CH-6-6
- `[part-of]` ← DESIGN-CH-6-7
- `[verifies]` ← TC-ENTITY-001

---

### DESIGN-CH-6-2 — Document metadata component

**Kind:** design-note | **Status:** draft

Document entities carry `doc_meta` so SRS and SDD records can expose stable
metadata like document type, version, client, and document status without
special casing those fields elsewhere in the model.


**Traceability:**

- `[part-of]` → SDD-MAIN-001
- `[part-of]` → DESIGN-CH-6
- `[verifies]` ← TC-ENTITY-001

---

### DESIGN-CH-6-3 — Document membership component

**Kind:** design-note | **Status:** draft

The `documents:` field records which higher-level document an entity belongs
to. Membership is projected into the relation graph as `part-of` so the same
graph powers both document rendering and traceability inspection.


**Traceability:**

- `[part-of]` → SDD-MAIN-001
- `[part-of]` → DESIGN-CH-6
- `[verifies]` ← TC-ENTITY-001

---

### DESIGN-CH-6-4 — Document body component

**Kind:** design-note | **Status:** draft

Free-form authored content, such as design notes and sections, is stored in
a document body component. That keeps longer prose available to reports and
rendered documents without overloading the short description field.


**Traceability:**

- `[part-of]` → SDD-MAIN-001
- `[part-of]` → DESIGN-CH-6
- `[verifies]` ← TC-ENTITY-001

---

### DESIGN-CH-7-1 — Scaffold generation design

**Kind:** design-note | **Status:** draft

The `new` command emits minimal but type-aware YAML scaffolds so users can
quickly create valid entities while preserving the plain-text, versioned
workflow the project is built around.


**Traceability:**

- `[part-of]` → SDD-MAIN-001
- `[part-of]` → DESIGN-CH-7
- `[verifies]` ← TC-NEW-CMD-001

---

### DESIGN-CH-7-2 — Report rendering design

**Kind:** design-note | **Status:** draft

Report generation renders both Markdown and HTML from the same entity and
relation data model, with escaping and inferred-link suppression handled at
the formatter layer rather than duplicated in command logic.


**Traceability:**

- `[part-of]` → SDD-MAIN-001
- `[part-of]` → DESIGN-CH-7
- `[verifies]` ← TC-REPORT-001

---

