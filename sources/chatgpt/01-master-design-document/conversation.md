# Master Design Document

## Assistant

The new master design revision is prepared, Sir.

**Document revision: 29 December 2026 — Field of Intent**

There is one useful discovery: your GitHub repository already exists.

****

Public · main · initial commit: 23 December 2026

(Exists)

The root currently contains `.gitignore` and `LICENSE`\. The licence is CC0 1.0; I have added a question about whether that is intentional for the software itself. No application source or master design document was visible in the repository root.

## What this revision establishes

1. **Field of Intent** replaces TaskViz and ToDoVisualizer as the current working/repository title. Public branding remains undecided.
2. Python + TikZ/PGF + LuaLaTeX remain the technical direction. Graphviz is explicitly excluded.
3. SemVer 2.0.0 and the design-document-as-temporary-API policy are formally recorded.
4. Development status is separated from planned functionality.
5. Requirements receive stable IDs, with explicit decision-status labels.
6. Confirmed architectural principles are distinguished from experiments and unanswered questions.
7. The UI, data schema, CSV/TSV decision, rendering algorithms and package choices are not prematurely frozen.
8. The voice-to-assistant-to-Google-Sheets workflow is retained as a separate roadmap question.
9. Codex-specific instructions have been removed.
10. A coding-agent handoff chapter gives the next agent explicit operating constraints.

I have deliberately resisted turning exploratory conversations into supposedly settled decisions. The document contains **32 numbered open questions** for subsequent review.

The previous workspace document could not be edited in place from this session, so this is a complete replacement revision in Markdown. It has not yet been committed to GitHub.

**[Download the complete master design document](sandbox:/mnt/data/Field_of_Intent_Master_Design.md)**

Markdown · 729 lines · 44.7 KB

(Ready)

---

# Field of Intent — Master Design &amp; Development Specification

**Document control**

**Document status\:** Consolidated working draft
**Document revision date\:** 2026-12-29
**Project / repository working title\:** Field of Intent
**Repository\:** 
**Repository slug\:** `field-of-intent`
**Software version\:** Not yet assigned
**Publication / product branding\:** Not finalised

> **Purpose of this document**
>
> This is the current authoritative working specification for Field of Intent. It consolidates decisions and exploratory work from the project's design, Python/TikZ, flowchart-practices, UI, roadmap, and testing discussions. It is written so that another coding agent can understand the project's intent, preserve established decisions, see what is not yet decided, and continue without silently converting proposals into requirements.

---

## 0\. How to read and maintain this document

### 0.1 Decision-status labels

Every substantive statement should be understood according to its status. New requirements and design claims should carry stable IDs (Section 1.5).

| Status | Meaning |
|--------|--------|
| **DECIDED** | Explicitly agreed. Do not change silently. |
| **DIRECTION** | A retained architectural or product direction, but details may still need testing. |
| **PROVISIONAL** | A plausible working assumption. Verify before making it foundational. |
| **PROPOSAL** | Suggested option, not approved. |
| **OPEN** | A question that requires a decision or experiment. |
| **DEFERRED** | Intentionally postponed; preserve the idea without adding it to current scope. |
| **SUPERSEDED** | Replaced by a later decision. Kept only for history or traceability. |

A statement without an explicit decision status should not be assumed to override an explicit user decision elsewhere in this document.

### 0.2 Authority and precedence

1. The human project owner is the final authority. No coding agent may silently change a **DECIDED** item, approve a version bump, or broaden the product scope.
2. This document is the current canonical design specification and, for pre-1.0 development, the project's temporary internal API/contract (see Section 8).
3. Implementations are evidence of what currently works, not automatic authority to redefine the intended design. When code and this document disagree, report the discrepancy rather than silently treating either side as correct.
4. Exploratory notes and examples in the appendices are non-normative unless explicitly promoted into the main specification.
5. Where a previous workspace discussion is not represented in sufficient detail in this consolidation, the item is marked **OPEN** or **PROVISIONAL** rather than reconstructed as a firm requirement.

### 0.3 Change procedure

For any material design, code, or version change\:

1. Identify the affected requirement/design IDs.
2. Compare the proposal with existing decisions and current implementation.
3. Report contradictions, changed assumptions, missing tests, and documentation updates required.
4. Classify the change under the project's SemVer policy.
5. Obtain explicit owner approval before changing the declared software version or treating a breaking design change as accepted.
6. Update this document and its revision history alongside the implementation change.

### 0.4 Scope of the consolidation

This revision incorporates the project summaries and decisions available across the Field of Intent project conversations, including\:

- the Python node/edge data model and Python-to-LuaLaTeX/TikZ visualisation direction;
- flowchart and diagramming principles;
- UI and visualiser goals that are available in the working project context;
- feature-roadmap and testing/use-case discussions;
- the earlier TaskViz naming phase and the subsequent move to Field of Intent;
- the discussion about requirement IDs, a canonical Markdown specification, and possible generated documentation views.

Some earlier workspace details are available here only as summaries, not as complete transcripts. Accordingly, uncertain details are retained in the open-items register rather than presented as settled requirements.

---

## 1\. Project identity, purpose, and principles

### 1.1 Current project identity

**DECIDED — FOI-ID-001\:** The current working and repository title is **Field of Intent**\.

**DECIDED — FOI-ID-002\:** The GitHub repository slug is `field-of-intent`\.

**DIRECTION — FOI-ID-003\:** Treat *Field of Intent* as a working project/repository name, not as an irrevocably selected public product brand. Naming and branding may be revisited later without requiring the underlying architecture or requirements to change.

**SUPERSEDED — FOI-ID-004\:** `TaskViz` and `ToDoVisualizer` are historical working labels. Do not use either as the current project title in new files, user-facing copy, package names, or documentation unless discussing project history.

### 1.2 Purpose

**DIRECTION — FOI-PUR-001\:** Field of Intent is intended to be a focused graph visualisation and exploration tool. It should turn structured descriptions of entities and their relationships into useful, automatically arranged visual representations.

**DIRECTION — FOI-PUR-002\:** The project is not merely a to-do list with connecting lines. The value of representing information as nodes and edges is to make relationships, structure, dependencies, context, and potentially feedback visible enough to support insight.

**DIRECTION — FOI-PUR-003\:** The system should do the heavy lifting of turning structured input into a coherent visualisation. The intended experience is not to offer another general-purpose diagram editor, mind-map application, or manual chart-drawing canvas.

### 1.3 Product philosophy

**DECIDED — FOI-PRIN-001: Simple but powerful.** Prefer a small, capable, dependable tool over a broad platform with a large feature surface.

**DECIDED — FOI-PRIN-002: Resist feature creep.** Do not add a feature merely because it is technically possible or customary in adjacent products. Each capability must justify its maintenance and cognitive cost.

**DIRECTION — FOI-PRIN-003: A focused instrument may become feature-complete.** The project need not grow into an ecosystem. A stable set of capabilities that performs the core work exceptionally well is a valid long-term endpoint.

**DIRECTION — FOI-PRIN-004: Insight over decoration.** Graph presentation must help users understand the represented structure. A graph that is visually elaborate but no more informative than a simple list has not demonstrated the project's central value.

**DIRECTION — FOI-PRIN-005: Automation over manual layout.** The visualiser should calculate or apply graph layout and rendering on the user's behalf. Manual positioning may be considered only when it serves a clearly justified use case; it is not the present defining purpose.

**DIRECTION — FOI-PRIN-006: Conventions before invention.** Do not invent a new notation style when established flowchart, graph, or technical-illustration conventions already communicate the intended meaning. Mixing established conventions is acceptable when necessary for clarity and consistency. Any new notation must solve a demonstrated problem and be documented.

**DIRECTION — FOI-PRIN-007: Human-friendly without sacrificing precision.** The tool and its documentation should remain approachable and readable while retaining the ability to represent complex structures accurately.

### 1.4 Intended application range

**DIRECTION — FOI-SCOPE-001\:** The conceptual domain should not be restricted to conventional tasks. The model may eventually represent goals, intentions, abstract concepts, processes, dependencies, feedback systems, and other kinds of entities and relations.

**PROVISIONAL — FOI-SCOPE-002\:** Dynamic feedback-system visualisation is a motivating longer-term direction. It is not yet a specification for a simulation engine.

**DEFERRED — FOI-SCOPE-003\:** Numerical simulation, temporal evolution, differential-equation modelling, and a general-purpose “everything simulator” are not part of the confirmed initial implementation scope. They may be reconsidered after the static/structural visualisation tool proves useful.

### 1.5 Stable requirement and design IDs

**DECIDED — FOI-SPEC-001\:** Durable requirements, architectural constraints, product goals, and open decisions should receive stable IDs. IDs enable reliable discussion, implementation traceability, contradiction checking, and later generation of alternative documentation views.

Suggested prefixes\:

| Prefix | Use |
|--------|--------|
| `FOI-ID-` | Project identity and naming |
| `FOI-PUR-` | Purpose and product goals |
| `FOI-PRIN-` | Design principles |
| `FOI-REQ-` | Functional requirements |
| `FOI-NFR-` | Non-functional requirements |
| `FOI-DATA-` | Data model and file-format rules |
| `FOI-PY-` | Python processing layer |
| `FOI-TIKZ-` | TikZ/LaTeX rendering |
| `FOI-UI-` | User interface and interaction |
| `FOI-TEST-` | Tests and use cases |
| `FOI-DOC-` | Documentation and specification tooling |
| `FOI-SEMVER-` | Version policy and change governance |
| `FOI-ROADMAP-` | Development milestones and deferred goals |
| `FOI-OPEN-` | Unresolved decisions |

IDs must remain stable when wording changes. Do not recycle a retired ID for a different requirement. A requirement that is withdrawn should be marked **SUPERSEDED** or **DEFERRED**, with a note explaining why.

Example (illustrative, not a new UI commitment)\:



```text
FOI-REQ-EXAMPLE-001
The application shall accept a structured graph description and produce a visual graph without requiring the user to position every node manually.
Status: DIRECTION
```



---

## 2\. Scope and product boundaries

### 2.1 Core capability

**DIRECTION — FOI-REQ-001\:** Accept a structured representation of a graph consisting of nodes and edges.

**DIRECTION — FOI-REQ-002\:** Preserve the identity of graph entities independently of their visible labels where that distinction is needed for reliable references and later changes.

**DIRECTION — FOI-REQ-003\:** Use Python to interpret, validate, transform, and prepare the graph data for rendering.

**DECIDED DIRECTION — FOI-REQ-004\:** Use TikZ/PGF as the graph-rendering technology, with LuaLaTeX as the intended TeX compilation route. Exact pipeline details and layout facilities still require implementation tests.

**DIRECTION — FOI-REQ-005\:** Produce clear, high-quality vector-based visual output. The exact set of exported formats and the preview mechanism remain open.

**DIRECTION — FOI-REQ-006\:** Make node/edge relationships and graph structure legible enough to support exploration and insight, not merely display a list of records.

### 2.2 Explicit non-goals and exclusions

**DECIDED — FOI-BOUND-001\:** Field of Intent is not intended to become a general-purpose manual diagram editor or mind-map drawing tool.

**DECIDED — FOI-BOUND-002\:** Do not base the rendering architecture on Graphviz. The chosen rendering direction is Python plus TikZ/PGF and LuaLaTeX.

**DECIDED — FOI-BOUND-003\:** Do not assume a Codex-specific, Codex-first, or other single-agent-specific development workflow. The development environment and integrations will be chosen separately by the project owner.

**DIRECTION — FOI-BOUND-004\:** Avoid building a large plugin ecosystem, collaboration platform, or broad productivity suite unless a concrete requirement later justifies such a change.

**DIRECTION — FOI-BOUND-005\:** Do not treat simulation as a prerequisite for delivering a useful first visualiser.

---

## 3\. High-level architecture

### 3.1 Intended conceptual pipeline

The retained architecture is a small pipeline with clear responsibilities\:



```text
Structured graph input
        ↓
Python ingestion and validation
        ↓
Python graph representation / transformation
        ↓
TikZ/PGF generation
        ↓
LuaLaTeX compilation
        ↓
Vector visual output
        ↓
Application preview / inspection
```



This is the intended direction, not a claim that every stage has already been implemented.

### 3.2 Responsibilities

| Layer | Intended responsibility | Status |
|--------|--------|--------|
| Input/data source | Describe nodes, edges, labels, and any supported attributes | Format and schema open |
| Python | Read input, validate references, build an internal graph representation, generate renderer input | Direction retained; implementation status unverified |
| TikZ/PGF | Express graph elements and visual styles | Technology direction retained |
| LuaLaTeX | Compile the generated LaTeX/TikZ document | Intended route; test/toolchain details open |
| Layout | Arrange nodes and edges in a legible way | Algorithm and parameters open |
| UI/preview | Let the user inspect and work with the generated visualisation | User experience required; detailed UI specification needs consolidation |

### 3.3 Architectural separation

**DIRECTION — FOI-ARCH-001\:** Keep data interpretation, graph semantics, layout/render generation, and UI presentation conceptually separate. This should make the system easier to test and allow later changes to one layer without rewriting all others.

**PROVISIONAL — FOI-ARCH-002\:** A Python intermediate representation (IR) is a likely way to separate input format from TikZ output. Its exact classes, fields, and public interfaces are not yet specified.

**DIRECTION — FOI-ARCH-003\:** Treat TikZ source as generated output from the data/processing pipeline unless a later, explicit use case requires direct user-authored TikZ.

**OPEN — FOI-ARCH-004\:** Decide whether the application should compile on every edit, debounce changes, compile on demand, or support more than one preview mode. Do not implement an expensive live-render loop before establishing its practical performance and UX value.

---

## 4\. Graph data model and input representation

### 4.1 Graph concepts

**DIRECTION — FOI-DATA-001\:** The fundamental graph model contains nodes and edges. An edge relates a source node to a target node; whether all edges are directed, whether undirected edges are also supported, and how direction is represented remain open.

**DIRECTION — FOI-DATA-002\:** Nodes and edges need meaningful names or identifiers. Human-readable labels and machine-stable identifiers may need to be distinct; the exact division has not yet been finalised.

**PROVISIONAL — FOI-DATA-003\:** Stable node IDs should not depend solely on mutable display labels. This would allow labels to change without silently breaking edge references. Confirm the final identifier policy before freezing a schema.

**OPEN — FOI-DATA-004\:** Determine which node and edge attributes are essential for the first useful version. Categories, relation types, weights, notes, flags, and visual hints have been discussed as possibilities, but they are not all approved core fields.

### 4.2 Input format: CSV or TSV

**OPEN — FOI-DATA-005\:** CSV versus TSV has been explored, but no final format decision is recorded in the available project summaries.

TSV is a serious candidate because ordinary prose labels often contain commas, while tabs are less common in labels. CSV has broader familiarity and tooling support. This trade-off should be tested against the actual data-entry workflow rather than settled by convention alone.

Before finalising a format, specify\:

- encoding (UTF-8 is the practical default candidate);
- header and column naming rules;
- quoting and escaping behaviour;
- handling of tabs/newlines within labels;
- empty values and optional fields;
- duplicate IDs and invalid references;
- whether one file or separate node and edge files are used;
- deterministic ordering and round-trip behaviour.

**PROVISIONAL — FOI-DATA-006\:** Separate node and edge tables are a plausible simple starting point, but are not yet a mandatory schema.

### 4.3 Validation expectations

**DIRECTION — FOI-DATA-007\:** Invalid or ambiguous graph input should be detected before rendering where practical. At minimum, the future validator should be able to report malformed records, duplicate identifiers, and edges that refer to missing nodes.

**OPEN — FOI-DATA-008\:** Decide whether cycles, self-loops, parallel edges, isolated nodes, disconnected components, and duplicate relationships are valid graph structures, warnings, or errors. Do not reject them merely because a particular flowchart convention would avoid them; the tool may later represent broader graph types.

### 4.4 Candidate data entry approaches

The discussions have considered structured tables as the origin of node and edge information, with Python placing and translating those entities for the renderer. A compact textual graph-input syntax was also considered. Neither has been selected as the sole authoring interface.

The design must distinguish\:

- the user's authoring format;
- the internal graph representation;
- the generated TikZ representation.

Those formats do not need to be identical.

---

## 5\. Python processing layer

### 5.1 Retained role

**DIRECTION — FOI-PY-001\:** Python is the data-processing and orchestration layer between graph input and TikZ/LaTeX rendering.

The intended responsibilities are\:

- load and parse the selected input format;
- validate node and edge records;
- resolve references between nodes and edges;
- construct an internal representation of the graph;
- calculate or prepare layout and style information as required;
- generate TikZ/LaTeX input;
- invoke or coordinate the LuaLaTeX compilation step;
- report useful errors to the UI or command-line caller.

### 5.2 Package and environment decisions

**OPEN — FOI-PY-002\:** The final dependency list, package versions, packaging metadata, and supported Python version are not established in this revision.

A Python virtual environment has been discussed in prior development work, but the current local environment has not been inspected in this consolidation. Do not assume that a particular environment name, Python version, or package list is canonical.

Potential repository artefacts to evaluate include `pyproject.toml`, a lock file, and a concise installation/development guide. Select tooling only when its purpose is clear; avoid unnecessary dependency growth.

### 5.3 Error handling

**DIRECTION — FOI-PY-003\:** Errors should identify the offending record or relationship and explain what the user can do to correct it. Tracebacks may be retained for developer diagnostics but should not be the only feedback available to a normal user.

**OPEN — FOI-PY-004\:** Determine the boundary between validation errors, recoverable warnings, layout warnings, TeX compilation errors, and UI-level errors.

---

## 6\. TikZ, LuaLaTeX, and visual conventions

### 6.1 Rendering technology

**DECIDED DIRECTION — FOI-TIKZ-001\:** Retain TikZ/PGF for graph and diagram rendering.

**DECIDED DIRECTION — FOI-TIKZ-002\:** LuaLaTeX is the intended compilation route for generated TikZ documents. Exact TeX distribution, package versions, compilation invocation, and output handling remain to be tested and documented.

**DECIDED — FOI-TIKZ-003\:** Graphviz is not part of the chosen rendering stack.

### 6.2 Layout and algorithms

**OPEN — FOI-TIKZ-004\:** Select layout strategies through practical experiments. Layered/hierarchical, force-directed, spring-like, and other graph-layout approaches may be evaluated, but no single algorithm is approved as the universal solution.

**DIRECTION — FOI-TIKZ-005\:** Prefer legible automatic layout and stable, repeatable output over manually positioning every element.

**OPEN — FOI-TIKZ-006\:** Establish how layout parameters are exposed, stored, and overridden. Avoid exposing a large parameter surface before users need it.

### 6.3 Notation and visual semantics

**DIRECTION — FOI-TIKZ-007\:** Follow established flowchart and graph-notation conventions where they communicate reliably. A deliberate mixture of established conventions is acceptable where one convention alone is insufficient.

**DIRECTION — FOI-TIKZ-008\:** Visual encodings (shape, line, arrow, colour, grouping, and labels) should have consistent meanings. Do not assign arbitrary decoration that suggests semantics the data model does not support.

**OPEN — FOI-TIKZ-009\:** Create a compact visual style guide after the essential graph types and use cases have been selected. Do not prematurely freeze a large taxonomy of node and edge shapes.

### 6.4 Output

**DIRECTION — FOI-TIKZ-010\:** Vector output is important to the project's visual quality and downstream usability.

**OPEN — FOI-TIKZ-011\:** Specify primary output and preview formats (for example PDF, SVG, or another suitable vector representation) after testing the chosen application and rendering pipeline. This document does not yet mandate a particular final export format.

---

## 7\. User interface and interaction

### 7.1 Confirmed product-level expectations

**DIRECTION — FOI-UI-001\:** The application should present a useful visualisation generated from structured graph information; its purpose is not to be a manual diagram canvas.

**DIRECTION — FOI-UI-002\:** The interface should help the user inspect and understand the graph rather than require them to understand internal implementation details.

**DIRECTION — FOI-UI-003\:** Keep the UI focused. A small number of high-value interactions is preferable to a large collection of secondary panels and controls.

### 7.2 Details not yet ratified

The earlier design-template discussion proposed a data-entry surface, an automatically refreshed preview, zooming and scrolling, and locating/highlighting relevant graph elements. These are plausible UI requirements, but the available summaries do not establish that each was formally accepted in the dedicated UI workspace.

Therefore, treat the following as **OPEN**, not as implementation instructions\:

- which framework or UI toolkit to use;
- whether input editing happens inside the application or in external structured files;
- whether preview updates are live, debounced, manual, or hybrid;
- zoom, pan, fit-to-view, selection, search, and highlighting behaviour;
- whether nodes/edges can be edited directly in the visual view;
- how errors and warnings are shown;
- which operating systems are first-class targets;
- what accessibility and keyboard-navigation behaviour is required.

**IMPORTANT\:** Do not infer the final UI specification from generic assumptions about graph editors. Reconcile this section with the dedicated UI workspace before committing to a framework or interaction model.

---

## 8\. Versioning and specification governance

### 8.1 SemVer 2.0.0

**DECIDED — FOI-SEMVER-001\:** Field of Intent adopts the principles and version syntax of Semantic Versioning 2.0.0: `MAJOR.MINOR.PATCH`, with optional pre-release and build metadata.

The conventional meanings are\:

- **MAJOR\:** incompatible public API changes;
- **MINOR\:** backward-compatible functionality additions;
- **PATCH\:** backward-compatible bug fixes.

SemVer 2.0.0 defines `0.y.z` as initial development: anything may change, and the public API should not be assumed stable. Field of Intent will nevertheless apply a stricter internal discipline during `0.x.y` development so that changes remain reviewable and deliberate.

### 8.2 Design document as the temporary pre-1.0 API

**DECIDED — FOI-SEMVER-002\:** Until a formal public API and user documentation exist, this master design document is the project's effective internal API/specification for pre-publish `0.x.y` versions.

This is an internal governance rule, not a claim that the project already has a stable external API.

**DECIDED — FOI-SEMVER-003\:** Version changes are gatekept by the project owner. An agent may analyse and recommend a version increment, but must not unilaterally declare or publish a new project version.

### 8.3 Internal interpretation for 0.x.y

For consistency during initial development, use the following working interpretation\:

- `0.x.(y+1)` — PATCH-like: bug fixes, internal refactoring, tests, and corrections that do not intentionally alter documented behaviour or design commitments.
- `0.(x+1).0` — MINOR-like: additive capability or an intentional expansion that preserves existing documented expectations.
- A change that invalidates a documented assumption, input contract, data model, or expected user behaviour is **breaking in design terms**, even though SemVer permits instability throughout `0.x`\. Such a change must be highlighted explicitly, with affected IDs and migration consequences, and approved by the owner before the document and implementation are changed.

These are project-specific internal rules layered over SemVer's pre-1.0 allowance. They do not alter the published SemVer specification.

### 8.4 Required version-change audit

Before recommending or accepting any version change, perform an audit\:

1. Identify the current and proposed versions.
2. Summarise the change and classify it as a fix, additive capability, or breaking design change.
3. Identify affected requirement IDs.
4. Check whether the implementation matches the current design document.
5. Check whether the proposed implementation contradicts or extends the design document.
6. Identify tests that should be added, changed, or rerun.
7. Identify documentation, examples, and open questions requiring updates.
8. Recommend the SemVer increment and explain why.
9. Wait for the owner's decision before changing the declared version.

### 8.5 Code/specification drift

**DECIDED — FOI-SEMVER-004\:** A version check must consider both directions of drift\:

- **Code ahead of specification\:** implementation contains behaviour or structure that the design does not describe.
- **Specification ahead of code\:** design promises or plans behaviour that implementation does not provide.

Also distinguish intentional roadmap items from incomplete implementation. A planned capability is not a defect merely because it has not yet been built; it becomes a defect when the current release claims to provide it or the specification describes it as implemented.

---

## 9\. Development status and repository baseline

### 9.1 Verified repository state (2026-12-29)

The GitHub repository is present\:

- Repository\:
- Visibility: public
- Default branch: `main`
- Initial commit: 2026-12-23, message `Initial commit`
- Root files observed: `.gitignore` and `LICENSE`
- No README, master design document, application source tree, Python packaging metadata, or tests were present in the root listing inspected for this revision.

The `.gitignore` currently contains extensive LaTeX/TikZ auxiliary-file exclusions. The observed `LICENSE` file contains **CC0 1.0 Universal** text.

**OPEN — FOI-DEV-001\:** Confirm whether CC0 1.0 is intentionally meant to apply to software source code, documentation, or the whole repository. Do not change the licence without owner approval. If the code and documentation require different licensing treatment, decide that explicitly before publication grows.

**PROVISIONAL — FOI-DEV-002\:** The repository's LaTeX-oriented `.gitignore` is consistent with the chosen rendering direction. Python-specific ignore rules may need to be added when the Python project structure is introduced.

### 9.2 Implementation status

**Current verified status\:** repository initialised; no application implementation was visible in the repository root contents inspected for this revision.

The following implementation details are not yet verified from the repository\:

- Python source/package structure;
- dependency manifest or lock file;
- data schemas and example graph input;
- Python-to-TikZ generator;
- LuaLaTeX compilation wrapper;
- UI implementation;
- automated tests and fixtures;
- release/version metadata.

Do not describe these components as implemented until code or tests demonstrate that they exist.

### 9.3 Development history consolidated from project discussions

The following is a summary of work and decisions discussed in the project workspaces. It records direction and status, not a claim that the corresponding code has been completed.

**Python and TikZ bridge**

- The intended technical direction is to move from a Python-side node/edge representation to LuaLaTeX/TikZ visualisations.
- Dynamic feedback systems have been a motivating application class.
- Package selection and the Python development environment were discussed, but the final dependency set is not recorded here as approved.
- TSV was explored as an alternative to CSV; no definitive file-format decision is recorded.

**Flowchart and visualisation practices**

- The visualiser should perform the graph layout/rendering work rather than become another manual chart or mind-map drawing tool.
- Existing visual-notation conventions should be preferred over invented notation, while allowing a deliberate mix when appropriate.
- Vector graphics were identified as important to the solution.
- Naming nodes and edges was considered an immediate modelling need; the exact identifier/label syntax remains unresolved.

**Roadmap and testing**

- Node and edge naming/identity, structured input, and Python placement/rendering form the near-term technical questions.
- Unit tests and use cases have been discussed as a distinct workstream; the actual test framework and initial test suite remain unverified.
- A voice-command-to-assistant workflow that adds rows to a Google Sheet without manual copy/paste was separately recorded as a roadmap goal. Its exact relationship to the Field of Intent graph visualiser remains unresolved; do not make it a dependency of the core graph-rendering milestone without further confirmation.

**Documentation architecture**

- Requirement/design IDs have been accepted.
- The current specification should remain readable as a human-authored document.
- A future generated documentation site may provide genuinely different projections (for example by subsystem, implementation state, dependencies, or unresolved decisions). It must do more than restyle the same linear manual.
- The canonical representation does not need to become a graph database. Markdown can remain the source while generated views provide alternative navigation and organisation.

### 9.4 Current milestone assessment

**DIRECTION — FOI-DEV-003\:** The project is at the repository/specification consolidation and implementation-start stage. It should now move toward a tested end-to-end rendering slice rather than expanding into a broad feature plan.

A useful first technical proof should demonstrate the complete chain\:

1. a small, explicit graph input;
2. Python parsing and validation;
3. a minimal internal graph representation;
4. generated TikZ;
5. successful LuaLaTeX compilation;
6. a legible vector graph output.

This is a recommended next milestone, not a declaration that all input, schema, and UI choices are already settled.

---

## 10\. Testing and use cases

### 10.1 Testing principle

**DIRECTION — FOI-TEST-001\:** Build tests around meaningful graph behaviours and failure modes, not merely around implementation details. The test suite should help prevent changes that break the documented data contract or rendering pipeline.

### 10.2 Initial test areas to define

The first test plan should consider\:

- valid minimal graph input;
- empty graph and isolated node behaviour;
- multiple edges and repeated references;
- missing source/target node references;
- duplicate identifiers;
- special characters and non-ASCII labels;
- labels containing commas, quotes, tabs, or line breaks (once input syntax is chosen);
- deterministic generation for identical input and settings;
- generated TeX compilation success;
- output artefact existence and basic validity;
- useful error reporting for invalid input or failed compilation.

These are test candidates, not an assertion that all corresponding behaviours have already been specified. The rules for cycles, self-loops, parallel edges, and disconnected components must be decided in the data-model section before tests enforce them.

### 10.3 Test tooling

**OPEN — FOI-TEST-002\:** Select the testing framework and test layout after the Python package structure is chosen. Do not introduce multiple test frameworks without a demonstrated need.

---

## 11\. Documentation and specification projections

### 11.1 Canonical source

**DECIDED — FOI-DOC-001\:** Maintain one authoritative, human-readable master specification. Markdown is the current preferred canonical format because it is plain-text, diffable, portable, and straightforward to maintain in Git.

**DECIDED — FOI-DOC-002\:** Stable IDs and explicit status labels are accepted as the lightweight structure around the prose.

**DIRECTION — FOI-DOC-003\:** Avoid premature graph-database modelling of the specification. The fact that the product visualises graphs does not imply the specification itself must be stored as a graph.

### 11.2 Possible generated views

**PROPOSAL — FOI-DOC-004\:** In the future, generate a small local or static website from the canonical specification and its metadata. Its value would be distinct projections of the same source, not a cosmetic reformatting of a linear document.

Possible projections include\:

- by subsystem (data, Python, rendering, UI, testing);
- by decision maturity (decided, provisional, open, deferred);
- by implementation status (planned, implemented, tested, contradicted, unverified);
- by version/change impact;
- by dependencies and affected requirement IDs;
- an open-decisions register;
- a minimal milestone view.

**IMPORTANT\:** This documentation website is a possible documentation aid, not a current product requirement or a prerequisite for the first implementation. Start with a maintainable Markdown source. Generate a site only when the alternative views are useful enough to justify the extra tooling.

### 11.3 Candidate repository documentation files

The following repository files are worth investigating. This is a candidate list, not an instruction to create every file immediately\:

| File | Possible purpose | Status |
|--------|--------|--------|
| `README.md` | Short project introduction, current status, quick entry point | Recommended; not yet present in inspected root |
| `DESIGN.md` | This master design specification | Intended canonical file; not yet present in inspected root |
| `ROADMAP.md` | Optional concise milestone/status view, if it adds value beyond DESIGN.md | Optional |
| `CHANGELOG.md` | User-visible record of released changes | Useful once versioned releases begin |
| `CONTRIBUTING.md` | Contribution and development workflow | Defer until contribution workflow exists |
| `SECURITY.md` | Security reporting policy | Assess before public use grows |
| `CODE_OF_CONDUCT.md` | Community conduct policy | Optional; decide based on intended community model |

Do not duplicate the master specification across several files. If these documents are introduced, define which file is authoritative for each kind of information and link between them.

---

## 12\. Roadmap: current, next, and deferred work

Roadmap items are deliberately separated from requirements. A roadmap idea is not a promise that it belongs in the next release.

### 12.1 Current baseline

- **FOI-ROADMAP-001 — Repository and specification baseline\:** repository exists; consolidate the master specification and establish its place in the repository.
- **FOI-ROADMAP-002 — Confirm the first data contract\:** decide the minimum viable node/edge input structure and whether CSV or TSV is preferable.
- **FOI-ROADMAP-003 — End-to-end rendering proof\:** implement a small Python → TikZ → LuaLaTeX → vector-output pipeline and test it.

### 12.2 Near-term candidates

- **FOI-ROADMAP-004 — Validation and test fixtures\:** establish meaningful error cases and a minimal automated test suite.
- **FOI-ROADMAP-005 — Layout experiments\:** compare a small number of suitable graph-layout approaches using representative examples.
- **FOI-ROADMAP-006 — UI requirements reconciliation\:** merge the confirmed UI workspace decisions before selecting a UI toolkit or implementing interaction details.
- **FOI-ROADMAP-007 — Usable preview/inspection workflow\:** implement only the interactions that demonstrably improve graph inspection and day-to-day use.

### 12.3 Longer-term or separately scoped ideas

- **FOI-ROADMAP-008 — Dynamic feedback-system support\:** explore richer dynamic representations after the static graph pipeline is reliable.
- **FOI-ROADMAP-009 — Simulation capabilities\:** consider numerical evolution or simulation only if a concrete use case justifies the complexity.
- **FOI-ROADMAP-010 — Voice-to-assistant-to-Sheets workflow\:** preserve the previously recorded automation goal, but first decide whether it belongs to this project, another tool, or a loosely coupled workflow.
- **FOI-ROADMAP-011 — Generated specification views\:** investigate a small documentation-site generator once there are enough tagged requirements to make alternative projections useful.

---

## 13\. Open decisions and items requiring owner review

The following list is deliberately explicit. These are not settled design choices. Resolve them in the appropriate workspace or development environment, then update this specification with the decision and affected IDs.

### Product and scope

1. **FOI-OPEN-001\:** Is the initial target primarily flowcharts, general directed graphs, dependency graphs, or a deliberately constrained mix?
2. **FOI-OPEN-002\:** Which concrete first use case best demonstrates insight beyond a to-do list?
3. **FOI-OPEN-003\:** What is the smallest feature-complete core that would make the tool genuinely useful?
4. **FOI-OPEN-004\:** Which dynamic-system concepts should remain future-facing, and which (if any) belong in the first data model?
5. **FOI-OPEN-005\:** Is *Field of Intent* expected to remain the long-term product name, or only the project/repository name pending branding work?

### Data model and input

6. **FOI-OPEN-006\:** CSV or TSV? What do actual labels and data-entry workflows favour?
7. **FOI-OPEN-007\:** One file or separate node/edge files? Is another simple representation more suitable?
8. **FOI-OPEN-008\:** What are the required fields for nodes and edges? Which attributes are optional or deferred?
9. **FOI-OPEN-009\:** Are stable IDs separate from visible labels? What syntax should reference endpoints?
10. **FOI-OPEN-010\:** Are edge names/IDs needed independently of edge labels?
11. **FOI-OPEN-011\:** How are directed and undirected relationships represented?
12. **FOI-OPEN-012\:** How should the system treat cycles, self-loops, parallel edges, disconnected components, and isolated nodes?
13. **FOI-OPEN-013\:** Which relationship types or visual attributes are required for the first working version, if any?

### Python, rendering, and packaging

14. **FOI-OPEN-014\:** What Python version and packaging approach should be supported?
15. **FOI-OPEN-015\:** What is the minimal Python dependency list? Which tasks can rely on the standard library?
16. **FOI-OPEN-016\:** Which TeX distribution and LuaLaTeX packages are required, and how should installation be documented?
17. **FOI-OPEN-017\:** Which TikZ/PGF graph-layout facilities or external algorithms should be tested first?
18. **FOI-OPEN-018\:** What output format is primary, and how should vector output be previewed in the application?
19. **FOI-OPEN-019\:** How should reproducibility and deterministic layout be handled?

### UI and workflow

20. **FOI-OPEN-020\:** What exact UI requirements from the dedicated UI workspace should be imported into this master specification?
21. **FOI-OPEN-021\:** Which platform(s) are first priority?
22. **FOI-OPEN-022\:** Is structured input edited inside the application, externally, or both?
23. **FOI-OPEN-023\:** Which preview interactions are essential: zoom, pan, fit, search, selection, focus/highlight, filtering, or others?
24. **FOI-OPEN-024\:** What is the acceptable preview latency, and should rendering be live, debounced, or user-triggered?
25. **FOI-OPEN-025\:** Is direct manipulation of nodes/edges in the visual output wanted, or should the UI remain a viewer/editor for underlying structured data?

### Testing, documentation, and release

26. **FOI-OPEN-026\:** What initial use cases should become acceptance tests?
27. **FOI-OPEN-027\:** Which test framework and continuous-integration checks are appropriate?
28. **FOI-OPEN-028\:** Confirm whether the current CC0 1.0 licence is intentional for the source code, documentation, and other repository contents.
29. **FOI-OPEN-029\:** Which candidate Markdown files should be created in the repository now, and which can wait?
30. **FOI-OPEN-030\:** At what point would generated documentation projections provide enough value to justify their maintenance?
31. **FOI-OPEN-031\:** What is the boundary and ownership of the voice-command/assistant/Google-Sheets automation goal?
32. **FOI-OPEN-032\:** What is the first declared software version? No version number is assigned by this revision.

---

## 14\. Handoff instructions for another coding agent

The following instructions are intended to prevent accidental drift when work moves between agents or development environments.

1. Read this document before proposing or changing the architecture.
2. Use **Field of Intent** as the current project/repository working title. Do not revive TaskViz or ToDoVisualizer as current names.
3. Preserve the Python + TikZ/PGF + LuaLaTeX direction. Do not substitute Graphviz.
4. Do not assume a Codex-specific workflow, editor integration, or agent toolchain. The owner will decide development-environment integrations separately.
5. Preserve the product philosophy: simple but powerful, insight-oriented, automated graph visualisation, and resistance to feature creep.
6. Treat status labels literally. **OPEN**, **PROPOSAL**, **PROVISIONAL**, and **DEFERRED** items are not approved requirements.
7. Do not silently settle CSV/TSV, graph schema, UI framework, layout algorithm, or output format. Run small experiments and report trade-offs first.
8. Prefer an end-to-end vertical slice that proves data ingestion through rendered vector output before expanding the feature surface.
9. Use requirement IDs in implementation notes, tests, issues, and change summaries where practical.
10. When code and this document disagree, report the exact mismatch and affected IDs. Do not silently edit the design to match an accidental implementation, or rewrite functioning code to match an outdated assumption, without owner review.
11. For any proposed release/version update, perform the audit in Section 8.4 and leave version approval to the owner.
12. Keep examples and exploratory syntax clearly labelled as non-normative until explicitly approved.

---

## Appendix A — Non-normative data-shape sketches

The examples below preserve ideas discussed during exploration. They are deliberately not final schemas.

### A.1 Candidate node table



```tsv
node_id	label
start	Begin
analyse	Analyse the situation
finish	Finish
```



### A.2 Candidate edge table



```tsv
edge_id	source	target	label
edge-001	start	analyse	leads to
edge-002	analyse	finish	completes
```



Questions still open: whether `edge_id` is needed, whether `label` is optional, whether source/target direction is universal, and whether additional attributes belong in the initial schema.

### A.3 Exploratory compact graph notation

A notation in the following general spirit was discussed\:



```text
"a" / "longer label" -> {
    "actual node name" / "wow",
    "maybe just uuid" / "descriptive"
}
```



This is a thought experiment about separating an internal identifier from a visible label. It is **not** an approved syntax and should not be implemented as the canonical input format without further discussion.

---

## Appendix B — Revision history

| Date | Revision | Summary |
|--------|--------|--------|
| 2025-11-13 (earlier design-document workspace) | Earlier draft | Initial master design-document work under the previous project naming and architecture assumptions. |
| 2026-12-29 | Consolidated working draft | Renamed the current working/repository title to Field of Intent; separated decisions from proposals; recorded SemVer and temporary design-document-as-API policy; consolidated architecture and development status; added stable IDs, repository baseline, roadmap, open-decision register, and coding-agent handoff instructions. |

**End of current master design specification.**

---

## My suggested next action

I would not create the entire documentation ecosystem yet. First put this document into the repository as `DESIGN.md`, review the 32 open decisions in your chosen development environment, and then create only the README and any other files that have a clear purpose.

One particularly important review is Section 7: the dedicated UI workspace needs to be reconciled before another agent starts making framework and interaction decisions.
