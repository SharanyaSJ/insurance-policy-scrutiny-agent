# Insurance Policy Scrutiny AI Agent

**Intelligent Insurance Compliance. Automated Risk Detection. Auditable Decisions.**

An enterprise Agentic AI system built on **Kogo OS** that automates corporate insurance compliance auditing across the procurement lifecycle — **RFP → Quote → Policy**.

Combining a five-state machine workflow, deterministic clause comparison across 25 baseline requirements, persistent memory, and one-flag-at-a-time Human-in-the-Loop (HITL) review, the agent identifies hidden sub-limits, eligibility restrictions, coverage deviations, and undeclared policy slip-ins before final sign-off.

---

## Overview

### Business Problem

In corporate group health insurance procurement, evaluating insurer quotations and final policy wordings against an organization's Request for Proposal (RFP) is a complex and time-consuming process.

Manual reviews frequently overlook:

- **Hidden Sub-limits:** Restrictions and co-pay caps buried in policy annexures.
- **Compound Coverage Drift:** Differences between insurer commitments in the Quote and the final issued Policy.
- **Undeclared Slip-in Clauses:** Additional exclusions, restrictions, or ambiguous conditions introduced into the final policy.
- **Compliance Gaps:** Missing or modified coverage requirements that can expose organizations to uncovered claims.

### Solution

The Insurance Policy Scrutiny Agent automates the compliance review lifecycle using 10 modular Kogo OS skills governed by an event-driven five-state workflow.

It extracts baseline requirements, evaluates insurer quotations, performs three-way document comparison, prioritizes deviations by severity, and guides reviewers through controlled HITL checkpoints before producing a final compliance verdict.

---

## System Architecture

### Five-State Event-Driven Workflow

```mermaid
flowchart TD
    A["State 0: Startup"] --> B["Load Severity Rules<br/>Insurer Fingerprints<br/>Lessons Learned"]

    B --> C["State 1: RFP Received"]
    C --> D["pdf_rfp<br/>Extract 25 Baseline Clauses"]
    D --> E["Check Internal Contradictions"]

    E --> F["State 2: Quote Received"]
    F --> G["quote_sheet<br/>Dual-Variant Extraction"]
    G --> H["Quote vs RFP Comparison"]
    H --> I["HITL Checkpoint 1<br/>One-Flag-at-a-Time Review"]

    I --> J["State 3: Policy Received"]
    J --> K["three_way_comparison<br/>RFP ↔ Quote ↔ Policy"]
    K --> L["Detect Slip-ins & Coverage Drift"]
    L --> M["HITL Checkpoint 2<br/>Confirm Flags / Disqualify Gaps"]

    M --> N["State 4: Close Case"]
    N --> O["PASS / FAIL / CONDITIONAL"]
    O --> P[("Update Insurer Memory")]
```

---

## Core Pipeline & Risk Engine

### 01. Context Initialization — State 0

Establishes the evaluation context before document processing.

- Loads baseline severity rules.
- Retrieves historical insurer risk fingerprints.
- Loads previously recorded lessons learned.
- Identifies target insurer folders and relevant case context.

### 02. RFP Clause Extraction — State 1

Extracts and structures the organization's baseline insurance requirements.

- `pdf_rfp` – Parses the RFP document.
- Extracts 25 structured compliance clauses.
- Identifies potential internal contradictions within baseline requirements.

### 03. Quote Comparison — State 2

Evaluates insurer quotations against the original RFP requirements.

- `quote_sheet` – Extracts and compares insurer quote information.
- **Variant A (vA):** Conservative extraction.
- **Variant B (vB):** Aggressive extraction.
- Identifies deviations between insurer commitments and baseline requirements.
- Initiates one-flag-at-a-time HITL reviewer sign-off.

### 04. Three-Way Policy Audit — State 3

Performs a comprehensive comparison across all three procurement documents.

`three_way_comparison` evaluates:

- **RFP ↔ Quote:** Identifies deviations from the original requirements.
- **Quote ↔ Policy:** Detects changes between insurer commitments and final policy wording.
- **RFP ↔ Policy:** Verifies final contractual compliance against baseline requirements.

The three-way audit identifies compound coverage drift, undeclared exclusions, and clauses introduced into the final policy without corresponding disclosure in the quotation.

### 05. Deviation Taxonomy & Severity Scoring

Classifies detected compliance deviations into five categories:

| Deviation Category | Description |
|---|---|
| `SUB_LIMIT_WARNING` | Hidden coverage restrictions and sub-limits. |
| `ELIGIBILITY_RESTRICTION` | Changes to employee eligibility conditions. |
| `CONDITION_CHANGE` | Modifications to contractual coverage conditions. |
| `AMBIGUITY` | Unclear or conflicting policy language. |
| `MISSING_CLAUSE` | Required baseline clauses missing from documents. |

**Deterministic Severity Ranking**

Findings are prioritized from **CRITICAL** to **LOW**.

A mandatory prioritization rule ensures that any Sum Insured deviation is ranked as **Flag #1**, regardless of other detected findings.

### 06. Interactive HITL Review & Final Verdict

The `hitl` skill manages controlled reviewer interaction.

- Presents detected deviations one flag at a time.
- Allows reviewers to confirm findings or dismiss false positives.
- Supports immediate disqualification when critical compliance breaches are identified.
- Maintains traceable reviewer decisions.
- Generates the final compliance verdict in State 4.

Final verdict classifications:

- **PASS** – Acceptable compliance alignment.
- **FAIL** – Critical deviations requiring rejection.
- **CONDITIONAL** – Additional clarification or corrective action required.

---

## Persistent Memory Architecture

### Three-Bucket Append-Only Memory

The agent maintains institutional knowledge across procurement cycles through three structured memory layers.

| Memory Layer | Responsibility |
|---|---|
| **Global Memory** | Stores canonical insurance clause definitions, baseline severity rules, and cross-insurer deviation patterns. |
| **Company Memory** | Maintains insurer-specific risk fingerprints and historical compliance track records. |
| **Case Memory** | Preserves complete audit trails, evaluation findings, and reviewer decisions for individual RFP-to-Policy cases. |

This architecture enables the agent to retain historical insurer knowledge, reference previous compliance evaluations, and maintain traceability across procurement cycles.

---

## Sample Evaluation Results

### Dual-Insurer Benchmark Evaluation

A benchmark Group Health Insurance evaluation was conducted for **Veridia Tech Solutions** using synthetic procurement documents.

| Insurer | Compliance Score | Verdict |
|---|---:|---|
| **Reliance General** | 91.3% | PASS / ACCEPT |
| **Star Health** | 57.7% | FAIL / REJECT |

**Key Findings**

**Reliance General — 91.3%**

- Minor policy wording ambiguities identified.
- Core Sum Insured and coverage terms aligned with RFP requirements.
- Low-risk outcome with clarification recommended.

**Star Health — 57.7%**

- Critical deviations in baseline coverage limits.
- Eligibility restrictions identified.
- Undeclared policy slip-ins detected during three-way comparison.
- Critical-risk outcome requiring rejection.

---

## Technology & Capabilities

| Component | Technology / Approach |
|---|---|
| Agent Orchestration | Kogo OS |
| Workflow Management | Event-driven Five-State Machine |
| Document Processing | PDF Extraction |
| Compliance Evaluation | Deterministic Clause Comparison |
| Risk Classification | Deviation Taxonomy & Severity Ranking |
| Persistent Knowledge | Three-Bucket Append-Only Memory |
| Human Verification | One-Flag-at-a-Time HITL |
| Final Decision | PASS / FAIL / CONDITIONAL |

---

## Inputs & Outputs

### Input Documents

| Input | Description |
|---|---|
| `input/rfp.pdf` | Baseline Group Health Insurance RFP containing 25 compliance clauses. |
| `input/quote.pdf` | Insurer commercial and technical quotation. |
| `input/policy.pdf` | Final issued insurance policy wording for three-way verification. |

### Generated Outputs

| Output | Description |
|---|---|
| `outputs/rfp_extraction.md` | Structured 25-clause baseline table extracted from the RFP. |
| `outputs/quote_flags.md` | Quote-versus-RFP deviation report and HITL review log. |
| `outputs/final_flags.md` | Three-way comparison findings highlighting policy slip-ins and coverage drift. |
| `reports/compliance_report.md` | Executive compliance verdict with risk breakdown. |

---

## Project Structure

```text
insurance-policy-scrutiny-agent/
│
├── skills/                       # 10 modular Kogo OS skills
│   ├── pdf_rfp
│   ├── quote_sheet
│   ├── three_way_comparison
│   └── hitl
│
├── memory/                       # Three-bucket append-only memory
│   ├── Global Memory
│   ├── Company Memory
│   └── Case Memory
│
├── input/
│   ├── rfp.pdf
│   ├── quote.pdf
│   └── policy.pdf
│
├── outputs/
│   ├── rfp_extraction.md
│   ├── quote_flags.md
│   └── final_flags.md
│
├── reports/
│   └── compliance_report.md
│
├── data/                         # Severity rules & reference schemas
│
├── screenshots/                  # Kogo OS workflow & HITL captures
│
└── README.md
```

---

## Future Enhancements

### 01. Interactive Reviewer Dashboard

Develop a dedicated web interface for procurement and legal teams to review deviations, manage one-flag-at-a-time HITL checkpoints, and track compliance decisions.

### 02. Automated Multi-Insurer Comparison

Build a side-by-side compliance matrix supporting three or more competing insurers within a single evaluation workflow.

### 03. API & ERP Integration

Expose the state-machine workflow through REST APIs to integrate with enterprise procurement portals and ERP systems.

---

## Disclaimer

All RFPs, insurer quotations, policy wordings, and company names (including Veridia Tech Solutions) use anonymized, synthetic data created strictly for demonstration purposes.

---

**Built with Kogo OS | Agentic AI · Insurance Intelligence · Compliance Automation**
