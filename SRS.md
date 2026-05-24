# Requirements Report

## Documents (1)

### SRS-MAIN-001 — Software Requirements Specification

**Kind:** document | **Status:** draft

**Traceability:**

- `[part-of]` ← NFR-001
- `[part-of]` ← NFR-002
- `[part-of]` ← NFR-003
- `[part-of]` ← NFR-004
- `[part-of]` ← NFR-005
- `[part-of]` ← NFR-006
- `[part-of]` ← REQ-001
- `[part-of]` ← REQ-002
- `[part-of]` ← REQ-003
- `[part-of]` ← REQ-004
- `[part-of]` ← REQ-005
- `[part-of]` ← REQ-006
- `[part-of]` ← REQ-007
- `[part-of]` ← REQ-008
- `[part-of]` ← REQ-010
- `[part-of]` ← REQ-011
- `[part-of]` ← REQ-012
- `[part-of]` ← REQ-013
- `[part-of]` ← REQ-014
- `[part-of]` ← REQ-015
- `[part-of]` ← REQ-020
- `[part-of]` ← REQ-021
- `[part-of]` ← REQ-022
- `[part-of]` ← REQ-023
- `[part-of]` ← REQ-024
- `[part-of]` ← REQ-025
- `[part-of]` ← REQ-026
- `[part-of]` ← REQ-027
- `[part-of]` ← REQ-028
- `[part-of]` ← REQ-029
- `[part-of]` ← REQ-030
- `[part-of]` ← REQ-031
- `[part-of]` ← REQ-032
- `[part-of]` ← REQ-033
- `[part-of]` ← REQ-034
- `[part-of]` ← REQ-035
- `[part-of]` ← REQ-040
- `[part-of]` ← REQ-041
- `[part-of]` ← REQ-042
- `[part-of]` ← REQ-050
- `[part-of]` ← REQ-051
- `[part-of]` ← REQ-052
- `[part-of]` ← REQ-053
- `[part-of]` ← REQ-054
- `[part-of]` ← REQ-055
- `[part-of]` ← REQ-056
- `[part-of]` ← REQ-057
- `[part-of]` ← REQ-058
- `[part-of]` ← REQ-059
- `[part-of]` ← REQ-060
- `[part-of]` ← REQ-061
- `[part-of]` ← REQ-062
- `[part-of]` ← REQ-063
- `[part-of]` ← REQ-064
- `[part-of]` ← REQ-065
- `[part-of]` ← REQ-066
- `[part-of]` ← REQ-067
- `[part-of]` ← REQ-068
- `[part-of]` ← REQ-069
- `[part-of]` ← REQ-070
- `[part-of]` ← REQ-071
- `[part-of]` ← REQ-072

---

## Requirements (62)

### NFR-001 — CLI startup time

**Kind:** requirement | **Status:** draft | **Priority:** should

The CLI shall start up and respond to commands in under 500 ms on typical
hardware.


**Tags:**

- performance
- cli

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### NFR-002 — Scalability to 10 000 requirement files

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall handle repositories with at least 10 000 requirement files
without significant performance degradation.


**Tags:**

- performance
- scalability

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### NFR-003 — No network access for core operations

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall not require network access for core operations (create,
validate, report).


**Tags:**

- offline
- reliability

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### NFR-004 — Documented and stable file format schema

**Kind:** requirement | **Status:** draft | **Priority:** must

The file format schema shall be documented and stable; breaking changes
shall require a major version increment.


**Tags:**

- stability
- versioning
- format

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### NFR-005 — Buildable from source on Linux

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall be buildable from source on Linux with a documented build
procedure.


**Tags:**

- build
- linux
- portability

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### NFR-006 — Optional delayed/batched write mode

**Kind:** requirement | **Status:** draft | **Priority:** should

The architecture should support an optional delayed/batched write mode with
explicit flush semantics as an alternative to default write-through
behavior.


**Tags:**

- architecture
- write-mode
- performance

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-001 — Plain text file storage

**Kind:** requirement | **Status:** draft | **Priority:** must

Requirements and related documents shall be stored as plain text files
within the project repository.


**Tags:**

- storage
- vcs

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[elaborates]` ← DESIGN-CH-1

---

### REQ-002 — YAML as primary file format

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall support YAML as a primary file format for requirement files.


**Tags:**

- format
- yaml

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[elaborates]` ← DESIGN-CH-2
- `[verifies]` ← TC-YAML-SIMPLE-001

---

### REQ-003 — Pluggable alternative file formats

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall be designed so that alternative file formats (e.g., TOML,
S-expressions, plain Markdown front-matter) can be added without
redesigning the core.


**Tags:**

- format
- extensibility

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[elaborates]` ← DESIGN-CH-3

---

### REQ-004 — Human-readable and human-editable files

**Kind:** requirement | **Status:** draft | **Priority:** must

Requirement files shall be human-readable and human-editable without the
tool (i.e., in any text editor).


**Tags:**

- usability
- format

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-005 — Zero-config auto-discovery

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall perform zero-config auto-discovery of all requirement files
anywhere in the repository; an optional `.vibe-req.yaml` configuration
file may specify glob patterns to restrict or extend the search scope.


**Tags:**

- discovery
- configuration

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[elaborates]` ← DESIGN-CH-1
- `[verifies]` ← TC-CONFIG-001
- `[verifies]` ← TC-IGNORE-DIRS-001

---

### REQ-006 — Recommended directory convention

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool should document and promote a recommended directory convention
(e.g., `requirements/`, `stories/`, `design/`, `tests/`, `external/`)
and the `init` command should scaffold this structure when requested.


**Tags:**

- convention
- init

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[elaborates]` ← DESIGN-CH-1

---

### REQ-007 — YAML multi-document stream support

**Kind:** requirement | **Status:** draft | **Priority:** must

For YAML input, the tool shall support YAML multi-document streams so
multiple entities can be stored in one physical file using `---` document
separators.


**Tags:**

- format
- yaml
- multi-document

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[elaborates]` ← DESIGN-CH-2
- `[verifies]` ← TC-YAML-SIMPLE-001

---

### REQ-008 — Error location in multi-document files

**Kind:** requirement | **Status:** draft | **Priority:** must

Validation and parse errors in YAML multi-document files shall identify
both file path and document position (index and/or line/column where
available).


**Tags:**

- error-handling
- validation
- multi-document

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[elaborates]` ← DESIGN-CH-2

---

### REQ-010 — Requirement document type

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall support a Requirement document type with at minimum a
project-unique identifier; all other fields (title, description, type,
status, priority, links, etc.) are optional and shall not be required by
the tool.


**Tags:**

- document-type
- requirement

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-ENTITY-001
- `[verifies]` ← TC-NEW-CMD-001

---

### REQ-011 — User Story document type

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall support a User Story document type with: key, title,
narrative ("As a ... I want ... so that ..."), acceptance criteria, and links.


**Tags:**

- document-type
- user-story

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-ENTITY-001
- `[verifies]` ← TC-NEW-CMD-001

---

### REQ-012 — System Design Document (SDD) document type

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall support a System Design Document (SDD) document type that
can reference and be referenced by requirements.


**Tags:**

- document-type
- sdd

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-013 — External Source document type

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall support an External Source document type to represent
normative references such as standards or legal directives, including
clauses or articles that generate derived requirements.


**Tags:**

- document-type
- external-source

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-ENTITY-001
- `[verifies]` ← TC-NEW-CMD-001

---

### REQ-014 — Hardware Artefact link type

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall support a Hardware Artefact link type so that requirements
can be traced to schematics, PCB files, mechanical drawings, or BOM
entries.


**Tags:**

- hardware
- link-type

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-015 — Test Case document type

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall support a Test Case document type with at minimum: unique
key, title, description, preconditions, test steps, expected results,
verification method (inspection, analysis, demonstration, test), status,
and links to the requirements it verifies.


**Tags:**

- document-type
- test-case

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-ENTITY-001
- `[verifies]` ← TC-NEW-CMD-001

---

### REQ-020 — Project-unique human-readable identifier

**Kind:** requirement | **Status:** draft | **Priority:** must

Each requirement shall have a project-unique, human-readable identifier
(e.g., `REQ-SYS-042`).


**Tags:**

- identifier
- uniqueness

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-ENTITY-001

---

### REQ-021 — Optional type field - open vocabulary

**Kind:** requirement | **Status:** draft | **Priority:** may

A requirement may optionally carry a type field; the tool shall not
prescribe or validate a fixed set of allowed values - the type vocabulary
is left to user or project configuration.


**Tags:**

- fields
- type
- open-vocabulary

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-022 — Optional status field - open vocabulary

**Kind:** requirement | **Status:** draft | **Priority:** may

A requirement may optionally carry a status field; the tool shall not
prescribe or validate a fixed set of allowed values - the status vocabulary
is left to user or project configuration.


**Tags:**

- fields
- status
- open-vocabulary

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-023 — Optional priority field - open vocabulary

**Kind:** requirement | **Status:** draft | **Priority:** may

A requirement may optionally carry a priority field; the tool shall not
prescribe or validate a fixed set of allowed values - the priority
vocabulary is left to user or project configuration.


**Tags:**

- fields
- priority
- open-vocabulary

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-024 — Optional sources field

**Kind:** requirement | **Status:** draft | **Priority:** may

A requirement may optionally declare one or more sources, which can be
another requirement key or an external normative reference.


**Tags:**

- fields
- sources
- traceability

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-025 — Optional tags field

**Kind:** requirement | **Status:** draft | **Priority:** may

A requirement may optionally carry user-defined tags (labels) for
free-form categorization.


**Tags:**

- fields
- tags
- categorization

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-ENTITY-001

---

### REQ-026 — Optional rationale field

**Kind:** requirement | **Status:** draft | **Priority:** may

A requirement may optionally carry a rationale field explaining why the
requirement exists.


**Tags:**

- fields
- rationale

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-ENTITY-001

---

### REQ-027 — Optional verification method field - open vocabulary

**Kind:** requirement | **Status:** draft | **Priority:** may

A requirement may optionally carry a verification method field; the tool
shall not prescribe or validate a fixed set of allowed values.


**Tags:**

- fields
- verification
- open-vocabulary

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-028 — Arbitrary user-defined additional fields

**Kind:** requirement | **Status:** draft | **Priority:** must

Requirements and all other entity types shall support arbitrary
user-defined additional fields beyond those listed in this specification;
the tool shall preserve and pass through unrecognized fields without
treating them as errors.


**Tags:**

- fields
- extensibility
- forward-compatibility

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-029 — Entity validation function

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall provide an entity validation function that verifies:
(a) no identifier is used more than once across all files in the
repository, (b) every link target refers to an identifier that actually
exists, and (c) every external normative source reference resolves to a
known external source document; validation failures shall be reported with
enough context for the user to locate and correct the problem.


**Tags:**

- validation
- identifier
- links
- external-sources

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[elaborates]` ← DESIGN-CH-7-4

---

### REQ-030 — Requirement-to-requirement links

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall allow a requirement to be linked to one or more other
requirements (parent, child, derives-from, conflicts-with, implements).


**Tags:**

- traceability
- links

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-TRIPLET-STORE-001
- `[verifies]` ← TC-YAML-SIMPLE-001

---

### REQ-031 — Requirement-to-test-case links

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall allow a requirement to be linked to test cases or
verification records.


**Tags:**

- traceability
- links
- test-case

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-TRIPLET-STORE-001
- `[verifies]` ← TC-YAML-SIMPLE-001

---

### REQ-032 — Requirement-to-source-code links

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall allow a requirement to be linked to source code files or
specific Git commits.


**Tags:**

- traceability
- links
- source-code

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-TRIPLET-STORE-001
- `[verifies]` ← TC-YAML-SIMPLE-001

---

### REQ-033 — Requirement-to-hardware-artefact links

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall allow a requirement to be linked to hardware design
artefacts (schematics, drawings, BOM rows).


**Tags:**

- traceability
- links
- hardware

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-034 — Requirement-to-external-normative-source links

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall allow a requirement to be linked to external normative
sources (standard, directive, clause).


**Tags:**

- traceability
- links
- external-sources

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-TRIPLET-STORE-001

---

### REQ-035 — Traceability report

**Kind:** requirement | **Status:** draft | **Priority:** should

The CLI shall produce a traceability report showing the full link graph
for a given requirement or for all requirements.


**Tags:**

- traceability
- cli
- report

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-REPORT-001

---

### REQ-040 — External normative source as first-class document

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall support defining an external normative source (e.g.,
EN ISO 13849, EU Machinery Directive 2006/42/EC) as a first-class document
in the repository.


**Tags:**

- external-source
- normative

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-041 — Referenceable clauses in normative sources

**Kind:** requirement | **Status:** draft | **Priority:** must

Specific clauses or articles of a normative source shall be referenceable
so that derived requirements can declare their origin precisely (e.g.,
`source: EN-ISO-13849-2023:clause:4.5.2`).


**Tags:**

- external-source
- traceability
- clause

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-042 — Report requirements derived from a standard or directive

**Kind:** requirement | **Status:** draft | **Priority:** should

The CLI shall be able to report which requirements are derived from a given
standard or directive and flag any that are not yet implemented or verified.


**Tags:**

- external-source
- reporting
- cli

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-050 — Cross-platform CLI

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall provide a CLI that runs on Linux, macOS, and Windows.


**Tags:**

- cli
- portability

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-051 — CRUD commands for requirements and documents

**Kind:** requirement | **Status:** draft | **Priority:** must

The CLI shall provide commands to create, read, update, and delete
requirements and related documents.


**Tags:**

- cli
- crud

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[elaborates]` ← DESIGN-CH-7-4
- `[verifies]` ← TC-NEW-CMD-001

---

### REQ-052 — validate command

**Kind:** requirement | **Status:** draft | **Priority:** must

The CLI shall provide a `validate` command that runs the entity validation
function (REQ-029) and reports all broken links, duplicate identifiers, and
unresolvable references.


**Tags:**

- cli
- validation

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-053 — report command

**Kind:** requirement | **Status:** draft | **Priority:** should

The CLI shall provide a `report` command that generates a human-readable
summary (e.g., Markdown or HTML) of the requirement set.


**Tags:**

- cli
- reporting

**Traceability:**

- `[part-of]` → SRS-MAIN-001
- `[verifies]` ← TC-REPORT-001

---

### REQ-054 — trace command

**Kind:** requirement | **Status:** draft | **Priority:** should

The CLI shall provide a `trace` command that outputs the traceability graph
for one or all requirements.


**Tags:**

- cli
- traceability

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-055 — status command

**Kind:** requirement | **Status:** draft | **Priority:** should

The CLI shall provide a `status` command showing counts of requirements per
status and priority.


**Tags:**

- cli
- reporting

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-056 — Non-zero exit code on validation failure

**Kind:** requirement | **Status:** draft | **Priority:** must

The CLI shall exit with a non-zero code when validation fails, making it
suitable for use in CI pipelines.


**Tags:**

- cli
- ci
- validation

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-057 — Single self-contained executable

**Kind:** requirement | **Status:** draft | **Priority:** should

The CLI shall ideally be distributed as a single self-contained executable
with no runtime dependencies.


**Tags:**

- cli
- distribution
- portability

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-058 — Graceful handling of malformed input files

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall gracefully handle malformed or invalid input files: when a
file cannot be parsed or fails schema validation, the tool shall report the
error (including file path and, where possible, the line/column or field
name) and continue processing all remaining files rather than aborting.


**Tags:**

- cli
- error-handling
- validation

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-059 — --fail-fast flag

**Kind:** requirement | **Status:** draft | **Priority:** should

The CLI shall provide a `--fail-fast` flag that causes processing to stop
immediately on the first encountered parse or validation error; this flag is
intended for use in CI pipelines where early termination is preferred.


**Tags:**

- cli
- ci
- error-handling

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-060 — Optional native GUI application

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall provide an optional native GUI application (not
browser-based) for browsing and editing requirements.


**Tags:**

- gui
- native

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-061 — GUI reads and writes same file formats as CLI

**Kind:** requirement | **Status:** draft | **Priority:** must

The GUI shall read and write the same file formats used by the CLI with
no intermediary database.


**Tags:**

- gui
- file-format
- consistency

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-062 — Filterable and sortable requirement list

**Kind:** requirement | **Status:** draft | **Priority:** should

The GUI shall provide a filterable, sortable list of all requirements and
documents in the repository.


**Tags:**

- gui
- list-view
- filtering
- sorting

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-063 — Visual traceability graph view

**Kind:** requirement | **Status:** draft | **Priority:** should

The GUI shall provide a visual traceability graph view.


**Tags:**

- gui
- traceability
- graph

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-064 — Inline editor for requirement fields

**Kind:** requirement | **Status:** draft | **Priority:** should

The GUI shall provide an inline editor for requirement fields.


**Tags:**

- gui
- editor

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-065 — No web browser or JavaScript runtime required

**Kind:** requirement | **Status:** draft | **Priority:** must

The GUI shall not require installation of a web browser or JavaScript
runtime.


**Tags:**

- gui
- native
- no-browser

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-066 — Write-through persistence by default

**Kind:** requirement | **Status:** draft | **Priority:** must

By default, accepted entity and link mutations from CLI or GUI shall be
persisted directly to repository files (write-through mode) rather than
only updating in-memory state.


**Tags:**

- persistence
- write-through
- gui
- cli

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-067 — Entity provenance metadata

**Kind:** requirement | **Status:** draft | **Priority:** must

The tool shall maintain entity provenance metadata mapping each entity key
to its owning location (file path and document position within
multi-document files) so updates are written to the correct document.


**Tags:**

- persistence
- provenance
- multi-document

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-068 — Atomic failure on persistence error

**Kind:** requirement | **Status:** draft | **Priority:** must

If persistence of an accepted mutation fails, the operation shall fail
without leaving the in-memory model and on-disk files in diverged states.


**Tags:**

- persistence
- error-handling
- consistency

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-069 — Atomic file updates

**Kind:** requirement | **Status:** draft | **Priority:** must

File updates performed by mutation operations shall be atomic at file
level (e.g., temporary file plus rename) to avoid partial writes.


**Tags:**

- persistence
- atomicity
- file-update

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-070 — Subsystem categorization including hardware subsystems

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall allow requirements to be categorized by subsystem, including
hardware subsystems (e.g., `subsystem: power-supply`).


**Tags:**

- hardware
- subsystem
- categorization

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-071 — Hardware-specific link types

**Kind:** requirement | **Status:** draft | **Priority:** should

The tool shall support link types specific to hardware artefacts:
`allocates-to-hardware`, `verified-by-hw-test`, `implemented-in-schematic`.


**Tags:**

- hardware
- link-type
- traceability

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

### REQ-072 — Subsystem-filtered report generation

**Kind:** requirement | **Status:** draft | **Priority:** should

The report generator shall be able to produce a requirements subset filtered
by subsystem (hardware or software).


**Tags:**

- hardware
- reporting
- subsystem
- filtering

**Traceability:**

- `[part-of]` → SRS-MAIN-001

---

