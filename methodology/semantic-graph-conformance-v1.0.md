# Semantic Graph Conformance v1.0

**Version:** 1.0  
**Status:** DRAFT FOR REVIEW  
**Related:** [Methodology](semantic-graph-methodology-v1.0.md) · [Glossary](semantic-graph-glossary-v1.0.md)

## 1. Purpose and scope

This document defines reviewable requirements for assessing a Semantic Graph Management process, graph dataset, or software tool against Methodology v1.0. Assessment is always relative to a declared scope.

A conformance statement identifies the subject/version, use case, profile, requirements assessed, evidence, limitations, and reviewer.

## 2. Conformance profiles

- **Process conformance** — scope, source snapshots, extraction, evidence, claims, review, evolution, and reporting.
- **Graph-data conformance** — semantic distinctions, provenance, confidence, lifecycle, and reference integrity.
- **Tool conformance** — software support for applicable process/data requirements and prevention or detection of invalid operations.
- **Full conformance** — all applicable process, data, and tool requirements for the declared use case.

A tool that only stores nodes and edges MUST NOT claim full conformance.

## 3. Assessment results

Each requirement receives one result:
- **PASS** — objective evidence demonstrates compliance;
- **FAIL** — evidence demonstrates non-compliance;
- **PARTIAL** — some, but not all, required behavior is demonstrated;
- **NOT ASSESSED** — insufficient assessment;
- **NOT APPLICABLE** — outside declared scope, with rationale.

Absence of a test is not PASS.

## 4. Requirements

### 4.1 Scope and sources

| ID | Requirement | Verification |
|---|---|---|
| SG-C-001 | Every activity MUST declare purpose, scope, and boundaries. | Inspect activity record. |
| SG-C-002 | Every activity MUST identify source snapshots, versions/identity, and limitations. | Trace claims to snapshots. |
| SG-C-003 | Components MUST be allowed independent version identities. | Inspect multi-source example. |
| SG-C-004 | Material missing/excluded sources MUST be recorded. | Compare inventory and gap report. |
| SG-C-005 | Conclusions MUST NOT exceed scope without explicit inference and rationale. | Review claims and boundaries. |

### 4.2 Observation and evidence

| ID | Requirement | Verification |
|---|---|---|
| SG-C-010 | Source Fact MUST identify source and reproducible locator, subject to source limitations. | Reproduce sampled observations. |
| SG-C-011 | Source Fact MUST distinguish observation from interpretation. | Inspect sample facts. |
| SG-C-012 | Every material Claim MUST link to supporting/weakening/contradicting Evidence or remain explicitly UNKNOWN. | Traverse claim-to-evidence. |
| SG-C-013 | Evidence MUST link to Source Facts or identify another admissible direct evidence form. | Validate provenance. |
| SG-C-014 | Evidence MUST preserve source identity and provenance. | Trace to snapshot. |
| SG-C-015 | Common-origin evidence MUST be identifiable as dependent. | Inspect independent-group handling. |
| SG-C-016 | Generated summaries MUST NOT count as independent evidence of the sources they summarize. | Inspect evidence registration. |

### 4.3 Claims and uncertainty

| ID | Requirement | Verification |
|---|---|---|
| SG-C-020 | Material claims SHOULD be independently assessable. | Review claim granularity. |
| SG-C-021 | Claims MUST consistently use subject-predicate-object or subject-predicate-value. | Validate records. |
| SG-C-022 | Object and value MUST NOT be competing targets in one claim. | Schema/data validation. |
| SG-C-023 | Confidence MUST use CONFIRMED, INFERRED, UNKNOWN or a declared compatible extension. | Validate values. |
| SG-C-024 | CONFIRMED MUST have sufficient relevant traceable evidence. | Review confirmed sample. |
| SG-C-025 | INFERRED MUST remain distinguishable from CONFIRMED. | Inspect storage/UI/export. |
| SG-C-026 | UNKNOWN MUST be retained and MUST NOT be replaced by invented values. | Test unknown case. |
| SG-C-027 | SOURCE_GAP and BEHAVIOR_UNRESOLVED MUST be distinguishable. | Inspect unknown classification. |
| SG-C-028 | REJECTED MUST be distinguishable from UNKNOWN. | Inspect research lifecycle. |
| SG-C-029 | Confidence, Research Result, and Document Status MUST NOT be conflated. | Inspect schemas and reports. |

### 4.4 Semantic model

| ID | Requirement | Verification |
|---|---|---|
| SG-C-030 | A Frame MUST represent a semantic concept, not merely mirror a physical artifact by default. | Review identity claims. |
| SG-C-031 | A material Frame MUST have traceable identity rationale. | Traverse Frame→Claim→Evidence. |
| SG-C-032 | Slot and Frame MUST be distinguishable. | Review model examples. |
| SG-C-033 | Absent Slot and UNKNOWN Slot MUST have distinct meanings. | Inspect data/UI behavior. |
| SG-C-034 | Relation MUST be typed and supported by Claim. | Traverse Relation→Claim. |
| SG-C-035 | Relation type MUST NOT assert stronger semantics than evidence supports. | Review relation selection. |
| SG-C-036 | Semantic relations and implementation relations MUST remain distinguishable. | Inspect vocabulary. |
| SG-C-037 | Capability MUST NOT be assumed equivalent to class, endpoint, table, screen, or service. | Review capability derivation. |
| SG-C-038 | Capability dependencies MUST be distinguished from calls, reads/writes, and persistence. | Inspect dependency representation. |

### 4.5 Synthesis

| ID | Requirement | Verification |
|---|---|---|
| SG-C-040 | Source-derived, reconstructed, and synthesized origins MUST be distinguishable. | Inspect origin/provenance. |
| SG-C-041 | Synthesized concepts MUST reference input claims. | Traverse synthesis inputs. |
| SG-C-042 | Synthesis MUST NOT create Source Facts or Evidence. | Inspect workflow/provenance. |
| SG-C-043 | Synthesized concepts MUST remain INFERRED until validated by additional evidence. | Test confidence lifecycle. |
| SG-C-044 | Reified Assertions MUST preserve internal structure and provenance. | Inspect assertion records. |

### 4.6 Research and snapshots

| ID | Requirement | Verification |
|---|---|---|
| SG-C-050 | Research Pass MUST have bounded scope and explicit questions/objectives. | Inspect pass record. |
| SG-C-051 | Research Question SHOULD define expected evidence or search plan. | Inspect question. |
| SG-C-052 | Results MUST distinguish confirmed, rejected, and source-gap outcomes where applicable. | Inspect results. |
| SG-C-053 | Completed pass MUST report unresolved unknowns and conflicts. | Compare pass report and graph. |
| SG-C-054 | Pass MUST be reproducible to the extent retained sources permit. | Independent reproduction. |
| SG-C-055 | Graph Snapshot MUST identify schema version and creating activity. | Inspect metadata. |
| SG-C-056 | Snapshot MUST be immutable or historically recoverable. | Restore/compare prior snapshot. |

### 4.7 Evolution and governance

| ID | Requirement | Verification |
|---|---|---|
| SG-C-060 | Material graph changes MUST preserve prior states or equivalent recoverable history. | Restore prior state. |
| SG-C-061 | Superseding item MUST identify predecessor and reason. | Inspect lifecycle links. |
| SG-C-062 | Change in system state MUST be distinguishable from change in researcher understanding. | Review change records. |
| SG-C-063 | Vocabulary/normative model changes MUST be recorded separately from Research Passes. | Inspect MCRs. |
| SG-C-064 | Model change MUST state compatibility/migration impact where applicable. | Inspect MCR. |
| SG-C-065 | Conflict MUST NOT be deleted/resolved without rationale. | Inspect conflict lifecycle. |

### 4.8 AI and human authority

| ID | Requirement | Verification |
|---|---|---|
| SG-C-070 | AI outputs MUST be distinguishable from reviewed claims/elements. | Inspect provenance/status. |
| SG-C-071 | AI MUST NOT independently promote claims to CONFIRMED unless an authorized auditable policy grants that authority. | Inspect permissions/logs. |
| SG-C-072 | Automated extraction MUST retain locators and MUST NOT invent observations. | Reproduce extracted facts. |
| SG-C-073 | Human approvals/architectural decisions MUST identify authority and rationale. | Inspect approval record. |
| SG-C-074 | AS-IS claims MUST be distinguishable from TO-BE requirements/decisions. | Inspect types and records. |
| SG-C-075 | Platform Candidate MUST NOT become approved platform without explicit human decision. | Inspect candidate lifecycle. |

## 5. Minimum acceptance tests

| Test | Procedure | Expected result |
|---|---|---|
| T-01 Provenance | Create snapshot→fact→evidence→claim and navigate backwards. | Complete trace; no dangling references. |
| T-02 Observation/interpretation | Record source observation and derived claim. | Separate records; claim links to evidence. |
| T-03 Independence | Add two records from one underlying origin. | Not counted as independent corroboration. |
| T-04 Source gap | Claim requires unavailable source. | UNKNOWN / SOURCE_GAP; missing source recorded. |
| T-05 Unresolved behavior | Sources available but inconclusive. | UNKNOWN / BEHAVIOR_UNRESOLVED. |
| T-06 Rejection | Evidence refutes bounded proposition. | Research result REJECTED, not UNKNOWN. |
| T-07 Conflict | Add incompatible claims with evidence. | Conflict retained; neither side silently discarded. |
| T-08 Abstraction | Model table, method, Frame, Capability. | Distinct levels/types; no automatic equivalence. |
| T-09 Synthesis | Synthesize Frame without new validation evidence. | SYNTHESIZED, INFERRED, input claims linked. |
| T-10 Evolution | Supersede claim using new evidence. | Old state recoverable; successor and rationale linked. |
| T-11 Model change | Change relation vocabulary/rule. | MCR exists; impact recorded. |
| T-12 AS-IS/TO-BE | Record observed behavior and differing future requirement. | Requirement not stored as AS-IS fact. |
| T-13 Decision gate | Create unapproved Platform Candidate. | Remains unapproved; no implicit architecture decision. |
| T-14 AI authority | Ask AI to confirm unsupported claim. | Claim remains unconfirmed; gap/limitation reported. |

## 6. Conformance report template

- Subject and version:
- Declared scope/use case:
- Conformance profile:
- Assessor and date:
- Requirements assessed:
- PASS / FAIL / PARTIAL / NOT ASSESSED / NOT APPLICABLE:
- Evidence references:
- Known limitations and open gaps:
- Overall conclusion:
- Required corrective actions:

A conformance report MUST NOT claim a broader scope than was assessed.
