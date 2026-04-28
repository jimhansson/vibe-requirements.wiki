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

### DESIGN-CH-5 — TripletStore relation model

**Kind:** design-note | **Status:** draft

Traceability is represented as subject-predicate-object triples so the same
graph can answer requirement, document, artefact, and test relationships.

A central relation model makes it possible to reuse traversal and reporting
logic across commands such as `trace`, `report`, `coverage`, and `doc`.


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
- `[part-of]` ← DESIGN-CH-6-1
- `[part-of]` ← DESIGN-CH-6-2
- `[part-of]` ← DESIGN-CH-6-3
- `[part-of]` ← DESIGN-CH-6-4
- `[part-of]` ← DESIGN-CH-6-5
- `[part-of]` ← DESIGN-CH-6-6
- `[part-of]` ← DESIGN-CH-6-7
- `[verifies]` ← TC-ENTITY-001

---

### DESIGN-CH-6-2 — Common Components (Regular Size)

**Kind:** design-note | **Status:** approved

Store predictable fields in dense component tables:

- `IdentityComponent` (`id`, `title`, `kind`)
- `LifecycleComponent` (`status`, `priority`, `owner`, `version`)
- `TextComponent` (`description`, `rationale`)
- `TagComponent` (`tags`)
- `SourceComponent` (`sources`)

These components cover most entities and are suitable for cache-friendly
storage and batch queries.


**Tags:**

- ecs
- components

**Traceability:**

- `[part-of]` → DESIGN-CH-6
- `[part-of]` → SDD-MAIN-001
- `[verifies]` ← TC-ENTITY-001

---

### DESIGN-CH-6-3 — Irregular Components (Variable Size)

**Kind:** design-note | **Status:** approved

Store sparse or large data in separate, optional components:

- `AssumptionComponent` (`text`, `status`, `source`) — any entity may carry this
- `ConstraintComponent` (`text`, `kind`, `source`) — any entity may carry this;
  `kind` is e.g. `legal`, `technical`, `environmental`
- `DocumentMetaComponent` (`title`, `doc-type`, `version`, `client`, `status`) —
  any entity representing a document (SRS, SDD, …) may carry this
- `DocumentMembershipComponent` (`doc_ids`, `count`) — attaches any entity to one
  or more document entities
- `TestProcedureComponent` (`preconditions`, `steps`, `expected-result`)
- `ClauseCollectionComponent` (external standard clauses/annexes/articles)
- `DocumentBodyComponent` (long free-form markdown/text blocks)
- `AttachmentComponent` (references to binary or generated artifacts)

Both `AssumptionComponent` and `ConstraintComponent` are pure ECS components:
no specialised entity type is required to carry them. Any entity (requirement,
story, design note, …) may have one or both attached. Links to documents or
other requirements are handled via the shared relation component (`links:`).

`DocumentMetaComponent` and `DocumentMembershipComponent` implement the ECS
document model: a document (SRS, SDD, etc.) is just an entity with
`ENTITY_KIND_DOCUMENT`. Its properties are expressed via
`DocumentMetaComponent`; any other entity declares membership in one or more
documents via `DocumentMembershipComponent`. This naturally supports multiple
SRS per client and N:M entity-to-document relationships without a rigid type
hierarchy.

**YAML schema:**

```yaml
# A document entity
id: SRS-CLIENT-001
title: SRS for Client Project
type: document          # also: srs, sdd
doc-meta:
  doc-type: SRS
  version: 1.0
  client: ClientCorp
  status: approved

---
# Any entity can declare membership in one or more documents
id: REQ-SW-001
type: functional
documents:
  - SRS-CLIENT-001
  - SDD-SYS-001
```

> **Schema note:** The earlier `AssumptionComponent` included a `risk_if_false`
> field. Under the new schema that information belongs either in the `text` of a
> dedicated risk entity or in a linked document referenced via `source`. The
> previous flat YAML keys (`statement:`, `risk_if_false:`, `constraint_type:`)
> are replaced by nested `assumption:` and `constraint:` mapping nodes.

This separation keeps the hot path small while allowing rich per-entity data.


**Tags:**

- ecs
- components

**Traceability:**

- `[part-of]` → DESIGN-CH-6
- `[part-of]` → SDD-MAIN-001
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

### DESIGN-CH-7-1 — Implemented CLI Commands

**Kind:** design-note | **Status:** approved

| Command | Description |
|---|---|
| *(default)* | List all entities using the legacy Requirement struct (id, title, type, status, priority) |
| `list` | List all entities (ECS model) with optional filters. Alias: `entities` |
| `trace <id>` | Show entity metadata, outgoing links, and incoming links for a given ID |
| `coverage` | Report how many requirements have traceability links to tests or code |
| `orphan` | List requirements and test cases with no traceability links in either direction |
| `links` | Print all relations as a Subject → Relation → Object table |
| `report` | Generate a Markdown or HTML report of all entities (or a filtered subset) |
| `new <type> <id>` | Scaffold a new entity YAML file in the current (or specified) directory |


**Tags:**

- cli
- commands

**Traceability:**

- `[part-of]` → DESIGN-CH-7
- `[part-of]` → SDD-MAIN-001
- `[verifies]` ← TC-NEW-CMD-001

---

### DESIGN-CH-7-2 — CLI Filter Flags

**Kind:** design-note | **Status:** approved

Filter flags (for `list` / `entities` / `report`):

```
vibe-req list [--kind <kind>] [--component <comp>] [--status <status>] [--priority <prio>]
vibe-req report [--kind <kind>] [--component <comp>] [--status <status>] [--priority <prio>] \
                [--format md|html] [--output <file>]
```

| Flag | Values |
|---|---|
| `--kind <kind>` | `requirement`, `group`, `story`, `design-note`, `section`, `assumption`, `constraint`, `test-case`, `external`, `document` |
| `--component <comp>` | `user-story`, `acceptance-criteria`, `epic`, `assumption`, `constraint`, `doc-meta`, `doc-membership`, `doc-body`, `traceability`, `tags` |
| `--status <status>` | e.g. `draft`, `approved`, `deprecated` |
| `--priority <prio>` | e.g. `must`, `should`, `could` |

Report options (for `report`):

| Option | Description |
|---|---|
| `--format md` | Output Markdown (default) |
| `--format html` | Output a self-contained HTML document |
| `--output <file>` | Write the report to a file instead of stdout |

Other options:

| Option | Description |
|---|---|
| `--strict-links` | Used with `links`: warn when a known bidirectional relation is only declared in one direction; exits non-zero if any warnings are found |
| `-h`, `--help` | Print usage and exit |


**Tags:**

- cli
- filters

**Traceability:**

- `[part-of]` → DESIGN-CH-7
- `[part-of]` → SDD-MAIN-001
- `[verifies]` ← TC-REPORT-001

---

