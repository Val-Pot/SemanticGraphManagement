# Semantic Graph Methodology v1.0

**Version:** 1.0  
**Status:** DRAFT FOR REVIEW  
**Purpose:** normative foundation for Semantic Graph Management

## 1. Purpose and scope

Semantic Graph Management (SGM) is the disciplined construction, validation, maintenance, and evolution of a semantic graph. It converts heterogeneous source material into a reviewable semantic model while preserving the distinction between observation, evidence, interpretation, uncertainty, and human decision.

SGM includes two activities:

- **Graph Construction** — creating an initial graph from a defined scope and source set.
- **Graph Evolution** — extending, correcting, restructuring, or otherwise changing an existing graph while preserving its history and provenance.

The initial application is evidence-based reconstruction of existing software systems. The method is independent of programming language, graph database, serialization format, and AI provider.

The method does not prescribe a target architecture, mandate refactoring, equate code structures with domain concepts, or make architectural decisions. A graph is a model of supported knowledge, not a replacement for the system being studied.

## 2. Fundamental principles

### 2.1 Evidence before interpretation

Every material semantic assertion MUST have an explainable evidence chain:

```text
Physical Source → Source Snapshot → Source Fact → Evidence
                → Semantic Claim → Graph Element → Decision Input
```

A table, class, endpoint, method name, comment, or document heading does not by itself establish a domain concept or architectural boundary.

### 2.2 Separate observation from interpretation

A Source Fact records what is directly observed. A Semantic Claim records what the researcher concludes from observations. These MUST NOT be silently merged.

Example:
- Observation: `updateCart()` executes a query reading table `cart`.
- Claim: the operation reads persisted cart state.
- Higher-level interpretation: the operation participates in a Cart capability.

Each step has its own rationale and provenance.

### 2.3 Preserve uncertainty

UNKNOWN is a valid result. At minimum distinguish:
- `SOURCE_GAP` — required source material is unavailable or incomplete;
- `BEHAVIOR_UNRESOLVED` — relevant sources are available but do not establish the behavior.

An unresolved disagreement MUST be recorded as a Conflict. Unknowns and conflicts MUST NOT be hidden to make a graph appear complete.

### 2.4 Preserve source context

Evidence is meaningful relative to the source version from which it was obtained. Each research activity MUST identify the snapshots it uses. Backend, frontend, database, and external systems may have independent versions.

### 2.5 Keep abstraction levels distinct

Physical implementation, observed behavior, semantic concepts, capabilities, dependencies, and architectural candidates are different levels. A conclusion at one level does not automatically establish a conclusion at another.

A foreign key can establish a structural database relation, but not necessarily business ownership. A code call can establish a call relation, but not by itself a capability dependency.

### 2.6 Make changes reviewable

Material changes MUST preserve prior state, record the new state, and explain the reason. Historical claims may be superseded but MUST NOT be silently erased.

### 2.7 Keep human decisions explicit

AI and automation MAY extract observations and propose claims or structures. They MUST NOT silently promote proposals to confirmed knowledge, fabricate provenance, or make architectural decisions without an explicitly authorized human decision process.

## 3. Sources and snapshots

Sources may include code, database schemas, SQL, stored procedures, migrations, API contracts, configuration, tests, runtime traces, logs, operations material, documentation, and external-system contracts.

No universal source ranking applies to every question. Source relevance and strength depend on what is being established: a schema is strong evidence for a declared foreign key; a runtime trace may be stronger evidence for a particular execution path.

A Source Snapshot SHOULD record:
- source identity and type;
- repository, database, service, or system;
- commit, tag, release, schema version, or capture time;
- file path, object name, environment, or locator;
- acquisition method and integrity hash where available;
- known limitations and missing material.

When sources disagree, preserve the observations, identify their versions and contexts, record a Conflict, and resolve it only when evidence justifies doing so. Do not silently prefer documentation, code, or runtime in every case.

## 4. Core knowledge model

### 4.1 Source Fact
A minimal source-grounded observation with a stable identifier, source reference, locator, observation, and extraction context. It SHOULD avoid semantic conclusions.

### 4.2 Evidence
A record explaining how one or more Source Facts support, weaken, or contradict a Semantic Claim. Evidence is not the Claim. It records provenance, evidence type, relevance/strength, and independence grouping where applicable.

Observations derived from the same underlying source or generated artifact MUST NOT be counted as independent corroboration merely because they have separate records.

### 4.3 Semantic Claim
An atomic assertion about the modeled subject, represented as `subject + predicate + object` or `subject + predicate + value`. Object and value are alternative targets and MUST NOT be populated as competing values in one claim.

A claim records evidence, confidence, lifecycle status, provenance, and review information.

### 4.4 Confidence
- `CONFIRMED` — sufficient, relevant, traceable evidence establishes the claim within the declared scope.
- `INFERRED` — a reasoned interpretation supported by evidence but not directly established to the required standard.
- `UNKNOWN` — not established.

Confidence is distinct from Research Result and Document Status.

### 4.5 Frame
A semantically meaningful object or concept able to participate in independent semantic relations. A Frame is not automatically a class, table, endpoint, service, or document. Its identity and material properties MUST be supported by claims.

### 4.6 Slot
A named property, role, or value of a Frame. It may hold a literal or reference another Frame. An absent Slot means the model does not assert that property; an UNKNOWN Slot means the property is relevant but its value or meaning is not established.

### 4.7 Relation
A typed semantic connection between Frames, supported by claims. Relation type MUST express no stronger meaning than evidence supports. `USES` does not imply `READS`, `WRITES`, `OWNS`, or `PERSISTS`.

### 4.8 Capability
A functional ability or responsibility established by research. It is not automatically equal to a class, endpoint, service, table, screen, or feature. A capability may span multiple components.

### 4.9 Conflict
A record of incompatible claims or evidence that cannot currently be reconciled. It identifies affected claims/evidence, scope, status, and resolution rationale. Conflict is not the same as a rejected hypothesis.

### 4.10 Derived concepts and synthesis
Distinguish:
- **Source-derived** — corresponds directly to an observed source object or explicit concept;
- **Reconstructed** — recovered from multiple observations as a coherent concept;
- **Synthesized** — a higher-level abstraction proposed from several claims.

Synthesis is interpretation. It MUST NOT create Source Facts or Evidence. A synthesized concept remains INFERRED until validated by additional suitable evidence.

### 4.11 Reified Assertion
A proposition with internal structure that cannot be adequately expressed as a simple triple may be represented as an Assertion Frame. Reification is a representation technique, not automatically a new domain concept.

## 5. Research and construction cycle

Each activity MUST define:
1. **Scope** — subject, questions, included/excluded components, time/environment boundaries, intended detail, limitations.
2. **Source inventory and snapshots** — relevant sources, versions, and unavailable materials.
3. **Research questions** — bounded questions, expected evidence, search plan, and closure criteria.
4. **Source extraction** — minimal observations with reproducible locators.
5. **Evidence registration** — links from observations to claims, including provenance and independence.
6. **Claim assessment** — atomic claims, confidence, alternative interpretations, and conflicts.
7. **Graph construction/update** — Frames, Slots, Relations, Capabilities, and dependencies justified by claims.
8. **Gap analysis** — UNKNOWN claims, source gaps, behavior questions, and open conflicts.
9. **Validation and review** — provenance, references, confidence, consistency, and scope.
10. **Snapshot and report** — graph snapshot, source snapshots, changed elements, results, gaps, and next actions.

A Research Pass is complete when its defined work is complete, not when every question has been answered.

## 6. Graph Evolution and lifecycle

Evolution may add or amend facts, evidence, claims, frames, slots, relations, capabilities, and dependencies; change confidence; resolve/reopen conflicts; split or merge concepts; supersede records; or change the model vocabulary.

Every material change MUST preserve the previous state, new state, rationale, supporting evidence or decision, actor/time, and predecessor/successor links.

A Research Pass changes knowledge about the subject. A Model Change Record (MCR) changes the language or rules used to represent that knowledge. These MUST remain separate. A model change records its question, motivation, experiment or analysis, compatibility impact, result, and approval.

A Graph Snapshot identifies its schema version, creation activity, and parent snapshot where applicable. It MUST be immutable or historically recoverable.

## 7. AI, decisions, and AS-IS / TO-BE

AI MAY locate source regions, extract candidate facts, propose claims and relations, suggest groupings, and identify gaps. AI MUST NOT fabricate observations, claim unperformed inspection, treat summaries as independent evidence, silently upgrade confidence, delete unknowns/conflicts, or change normative vocabulary without an approved model change.

The graph may support capability/dependency analysis and Platform Candidates. These are decision inputs, not decisions. A candidate retains links to its capabilities, claims, evidence, dependencies, unknowns, and boundary questions. Approval requires an explicit human authority and rationale.

Keep separate:
- **AS-IS** — claims about the observed system within identified snapshots;
- **TO-BE** — requirements, proposals, constraints, and decisions about a desired future state.

A TO-BE requirement MUST NOT be represented as an AS-IS fact.

## 8. Quality criteria

A graph is acceptable for a declared purpose when its scope and snapshots are explicit; material claims have traceable provenance; observations and interpretations are separate; confidence is consistent; unknowns and conflicts remain visible; semantic elements are justified; abstraction levels are not conflated; changes preserve history; AI proposals are distinguishable from reviewed knowledge; and decisions remain traceable and human-approved.

Completeness is always relative to a declared scope and purpose.

## 9. Companion documents and versioning

- `semantic-graph-glossary-v1.0.md` defines controlled terminology.
- `semantic-graph-conformance-v1.0.md` defines reviewable conformance requirements.
- Existing prototype structures and JSON Schemas provide a more concrete structural specification; this document does not silently replace them.

Normative changes to principles, definitions, confidence, provenance, or lifecycle require a new version or approved amendment. Each change identifies affected rules, rationale, compatibility impact, affected artifacts, and review status.

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** have their ordinary standards-document meanings. Normative requirements are intended to be testable by review or implementation checks.
