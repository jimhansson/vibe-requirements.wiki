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

### DESIGN-CH-1 — Configuration module design

**Kind:** design-note | **Status:** draft

The configuration module is responsible for loading repository-local
settings from `.vibe-req.yaml` and exposing focused helpers such as
`config_is_ignored_dir()`.

The design keeps the implementation small and dependency-light so config
lookup remains predictable in local development and in CI environments.


**Traceability:**

- `[part-of]` → SDD-MAIN-001
- `[elaborates]` → REQ-001
- `[elaborates]` → REQ-005
- `[elaborates]` → REQ-006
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

### DESIGN-CH-6 — Entity component model

**Kind:** design-note | **Status:** draft

The Entity structure uses a component-oriented layout so optional metadata
such as document membership, user story fields, and traceability can evolve
without forcing every entity kind into a rigid schema.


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

### DESIGN-CH-6-4 — Traceability Component

**Kind:** design-note | **Status:** approved

Traceability is an ECS component attached to any entity — not a separate
`TraceabilityLink` entity type.

```c
TraceabilityComponent {
    entries: flat string of "\n"-separated "target_key\trelation_type" pairs
    count:   number of outgoing links
}
```

**YAML key:** `traceability` — a relation-keyed mapping where each key is a
relation type and each value is a single target key (scalar) or a list of
target keys (sequence):

```yaml
traceability:
  derived-from: REQ-SYS-005
  verified-by:
    - TC-SW-001
    - TC-SW-002
  implemented-in: src/auth/login.c
```

**Relation types** are free-form strings (e.g. `"implements"`, `"verifies"`,
`"refines"`, `"derived-from"`).

**N:M relationships** are natural because any entity can carry the component
and each entry points to any target entity or artefact.

**Integration with TripletStore:** The component and the triplet store serve
complementary roles that avoid duplication:

- `TraceabilityComponent` on an `Entity` is the per-entity view populated
  during YAML parsing. It is a fixed-size, stack-allocatable struct (no heap).
- `TripletStore` is the global indexed view. Each entry in
  `TraceabilityComponent` maps directly to a `(entity_key, relation_type,
  target_key)` triple.
- `entity_traceability_to_triplets(entity, store)` loads the component's
  entries into the store as triples; the store deduplicates automatically.
- Queries that need global lookup (e.g. "find everything verified by TC-SW-001")
  are served by `triplet_store_find_by_object()`; per-entity forward reads are
  served by the component directly.


**Tags:**

- ecs
- traceability

**Traceability:**

- `[part-of]` → DESIGN-CH-6
- `[part-of]` → SDD-MAIN-001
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

