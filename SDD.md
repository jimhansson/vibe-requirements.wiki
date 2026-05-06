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

