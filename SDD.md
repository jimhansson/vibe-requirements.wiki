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

### DESIGN-CH-2 — File Format: YAML (Primary)

**Kind:** design-note | **Status:** approved

Related requirements: REQ-002, REQ-007, REQ-008.

A requirement file (e.g., `requirements/sw/REQ-SW-001.yaml`):

```yaml
id: REQ-SW-001
title: "User authentication"
type: functional
status: approved
priority: high
description: |
  The system shall authenticate users before granting access to any
  protected resource.
rationale: |
  Prevents unauthorized access in accordance with the project security policy.
verification: test
tags:
  - security
  - authentication
sources:
  - external: EU-2016-679:article:32   # GDPR Article 32
links:
  parent: REQ-SW-002
  derives-from: REQ-SYS-005
  implemented-in: src/auth/login.c
  verified-by: tests/auth/test_login.c
```

The canonical format for an external source reference in any requirement
file is:

```
<EXT-ID>:<section-type>:<section-number>
```

Where `<section-type>` is one of `clause`, `article`, `annex`, or `section`,
and `<EXT-ID>` is the `id` field of the corresponding external normative
source document. Example: `EU-2016-679:article:32`,
`EN-ISO-13849-2023:clause:4.5.2`, `EXT-MACH-DIR:annex:I-1.1.2`.

An external normative source file (`external/EU-Machinery-Dir-2006-42-EC.yaml`):

```yaml
id: EXT-MACH-DIR
title: "EU Machinery Directive 2006/42/EC"
type: directive
issuer: "European Parliament and of the Council"
year: 2006
clauses:
  - id: annex-I-1.1.2
    title: "Principles of safety integration"
    summary: |
      Machinery must be designed and constructed so that it is fitted for
      its function and can be operated, adjusted, and maintained without
      putting persons at risk.
```

A test case file (e.g., `tests/TC-SW-001.yaml`):

```yaml
id: TC-SW-001
title: "User authentication with valid credentials"
description: |
  Verify that the system grants access to a protected resource when
  a user provides valid credentials.
preconditions:
  - A registered user account with username "testuser" exists.
  - The protected resource endpoint is available.
steps:
  - step: 1
    action: "Submit a login request with username 'testuser' and the correct password."
    expected-output: "The system returns an authentication token and HTTP 200."
  - step: 2
    action: "Use the authentication token to request the protected resource."
    expected-output: "The system returns the resource content and HTTP 200."
expected-result: "The user gains access to the protected resource."
verification: test
status: approved
links:
  verifies: REQ-SW-001
```

YAML files may also contain multiple entities in one physical file using
YAML document separators:

```yaml
---
id: REQ-SW-001
title: "User authentication"
type: functional
status: approved
priority: high
description: |
  The system shall authenticate users before granting access to protected resources.
---
id: REQ-SW-002
title: "Session timeout"
type: non-functional
status: draft
priority: medium
description: |
  The system shall expire inactive sessions after a configurable timeout.
```

For multi-document YAML, each YAML document maps to exactly one entity.


**Tags:**

- file-format
- yaml

**Traceability:**

- `[elaborates]` → REQ-002
- `[elaborates]` → REQ-007
- `[elaborates]` → REQ-008
- `[part-of]` → SDD-MAIN-001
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

### DESIGN-CH-5-1 — Link Mutation API (GUI + CLI)

**Kind:** design-note | **Status:** approved

Related requirements: REQ-066, REQ-068, REQ-069.

The core library should expose link mutation operations instead of letting
GUI/CLI modify file models directly:

```
add_link(subject, relation, object) -> Result<LinkId, Error>
remove_link(link_id) -> Result<(), Error>
remove_links(filter) -> Result<usize, Error>
```

Write-through variants for immediate persistence to disk:

```
add_link_and_flush(subject, relation, object) -> Result<LinkId, Error>
remove_link_and_flush(link_id) -> Result<(), Error>
remove_links_and_flush(filter) -> Result<usize, Error>
```

Required behavior:

- Validate entity existence before insertion.
- Reject exact duplicate links unless relation explicitly allows multiplicity.
- Enforce relation constraints (`verifies` should typically originate from
  test-case entities, etc.).
- Preserve consistency between in-memory graph and per-file object model.
- In write-through mode, update YAML files atomically as part of the same
  operation.


**Tags:**

- triplet-store
- api
- mutation

**Traceability:**

- `[part-of]` → DESIGN-CH-5
- `[part-of]` → SDD-MAIN-001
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

### DESIGN-CH-6-4 — Traceability Component

**Kind:** design-note | **Status:** approved

Traceability is an ECS component attached to any entity — not a separate
`TraceabilityLink` entity type.

```c
TraceabilityComponent {
    entries: flat string of "\n"-separated "target_id\trelation_type" pairs
    count:   number of outgoing links
}
```

**YAML key:** `traceability` — a relation-keyed mapping where each key is a
relation type and each value is a single target ID (scalar) or a list of
target IDs (sequence):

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
  `TraceabilityComponent` maps directly to a `(entity_id, relation_type,
  target_id)` triple.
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

### DESIGN-CH-7-1 — Implemented CLI Commands

**Kind:** design-note | **Status:** approved

| Command | Description |
|---|---|
| *(default)* | List all entities using the legacy Requirement struct (id, title, type, status, priority) |
| `list` | List all entities (ECS model) with optional filters. Alias: `entities` |
| `trace <id>` | Show entity metadata, outgoing links, and incoming links for a given ID |
| `status` | Print counts by status, priority, and kind |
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

