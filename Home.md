# Agent Development Factory Wiki

Welcome to the official documentation and architectural portal for the **Agent Development Factory**.

The Agent Development Factory is a meta-product that transforms business-workflow briefs into inspectable, portable, and verifiable **Agent Build Packs**. It establishes a disciplined development lifecycle:

```math
\text{Brief} \longrightarrow \text{Structured Requirements} \longrightarrow \text{Inspectable Specification \& Manifest} \longrightarrow \text{Append-Only Evidence Ledger} \longrightarrow \text{Immutable Revisions}
```

---

## 🏛️ Foundational Invariants

1. **Explicit Triaged Requirements Ledger:**
   - **`CONFIRMED`:** Requires an explicit supplied human confirmation assertion (`assertionType: "SUPPLIED_HUMAN_ASSERTION"`, `authenticated: false`). The CLI records supplied assertions for provenance; it does not authenticate human identity or assert unverified executive approvals.
   - **`PROPOSED`:** Inferred defaults or template-suggested rules, explicitly tagged with inference rationale and kept awaiting human sign-off.
   - **`UNRESOLVED`:** Explicit open ambiguities and candidate choices. The Factory strictly refuses to silently invent business rules or fill gaps with hidden defaults.

2. **Immutable Revisions by Policy:**
   - Snapshots are created exclusively and immutably (`exclusive` filesystem directory creation).
   - Revisions link to parent revisions via SHA-256 dependency chains.
   - A subsequent revision (`rev-002`) cannot mutate or overwrite any artifact in a prior revision (`rev-001`).

3. **Append-Only Evidence Ledger & Divergence Detection:**
   - `check_events.jsonl` serves as the authoritative append-only log of check executions.
   - `evidence.json` serves as the materialized ledger recording check definitions, initial statuses (`NOT RUN` / `BLOCKED`), execution counts, and run histories.
   - `verifyEvidenceConsistency()` performs line-by-line parity auditing between the event log and ledger, detecting and reporting discrepancies without silent repair or truncation.

4. **Checker Implementation Dependencies & Invalidation:**
   - Check definitions record the SHA-256 hash of the checker engine rules and version.
   - If either artifact inputs or the checker implementation change, active applicability is automatically invalidated to `STALE` while preserving immutable historical execution logs.

5. **Real Filesystem Containment:**
   - `assertRealFsContainment()` resolves native filesystem paths (`realpath`) and walks ancestor directories to trap and reject symbolic link, directory junction, or path traversal escapes.

---

## ⚡ The Tri-Tier Execution & Hermes Workforce Architecture

```mermaid
flowchart TD
    subgraph Tier0["Tier 0: Sub-Second Local Inner Loop (0 Tokens / <1.5s)"]
        Dev["Author / Antigravity"] --> Code["Author src/ & test/"]
        Code --> CI["npm run ci (Dual-Run Repeatable Test + Contract Lint)"]
    end

    subgraph Tier1["Tier 1: Deterministic Packet Bundlers (0 Tokens / ZipAI Protocol)"]
        CI --> Packets["npm run packets"]
        Packets --> PKT1[".hermes/packets/critic_packet.json (~470 tokens)"]
        Packets --> PKT2[".hermes/packets/verifier_packet.json (~115 tokens)"]
        Packets --> PKT3[".hermes/packets/doc_packet.json (~1830 tokens)"]
    end

    subgraph Tier2["Tier 2: Asynchronous Hermes Parallel Fleet"]
        PKT1 --> HC["Hermes Critic<br/>(Security, Ponytail Minimalism, Spec Alignment)"]
        PKT2 --> HV["Hermes Verifier<br/>(Execution Hash Audit, Claim Verification)"]
        PKT3 --> HDoc["Hermes Communicator<br/>(API & Contract Documentation Updates)"]
    end

    HC --> Gate["Fast Merge Gate"]
    HV --> Gate
    HDoc --> DocPR["Documentation Commit / PR"]
```

### Measured Token Savings

| Pipeline Stage | Naive LLM Approach | Factory Tri-Tier Pipeline | Measured Savings |
| :--- | :--- | :--- | :--- |
| **Pre-Commit Syntax & Unit Tests** | 15,000 tokens (LLM review) | **0 tokens** (`npm run ci` in 1.2s) | **100% ($0)** |
| **Code & Security Review** | 45,000 tokens (Full repo context) | **~470 tokens** (`critic_packet.json`) | **99.0%** |
| **Evidence & Manifest Audit** | 20,000 tokens (Raw log ingestion) | **~115 tokens** (`verifier_packet.json`) | **99.4%** |
| **API Docs & Release Notes Sync** | 30,000 tokens (Full repo scan) | **~1,830 tokens** (`doc_packet.json`) | **93.9%** |
| **Total Dev Cycle Cost** | ~110,000 tokens per iteration | **< 2,500 tokens per iteration** | **~97.7% reduction** |

---

## 📖 Wiki Documentation Index

> **New to AI agents or non-technical?** Start with the **[Non-Technical User Guide](Non-Technical-User-Guide)** for a plain-English walkthrough with zero coding jargon.

1. **[Non-Technical User Guide](Non-Technical-User-Guide):**  
   Plain-English guide for business owners, product managers, operations teams, and reviewers covering **🌟 Simple Guide** mode, 1-click pre-flight verification, industry blueprints, and personal sign-off.

2. **[Role-Based Architecture & Diagrams](Role-Based-Architecture-and-Diagrams):**  
   Visual Mermaid diagrams and architectural workflows targeting **Developers**, **AI Engineers**, **End Users**, **Architects**, and **System Administrators / DevSecOps**.

3. **[End-User Operating Manual (Technical)](End-User-Manual):**  
   Technical step-by-step operating guide for architects and operators covering CLI startup, S1/S2 complexity triage, T0–T3 risk tiers, NeMo/NIST guardrails, and 9 release gates.

3. **[Product Contract](Product-Contract):**  
   The core planning contract reconciled with confirmed v1 supervised evaluation scope. Details capability contracts, multi-dimensional evidence states, and hard disqualification invariants.

4. **[Capability and Acceptance Map](Capability-and-Acceptance-Map):**  
   Detailed map of the 6 load-bearing Factory capabilities, required inputs, produced artifacts, user decision points, and observable acceptance criteria.

5. **[Paper Interaction Walkthrough](Paper-Interaction-Walkthrough):**  
   Concrete dialogue walkthrough tracing a fictional partner triage agent through intake, clarification, spec sign-off, Branch A (untested export), Branch B (supervised evaluation scenarios 1–5), and revision lifecycle.

6. **[Development Pipeline Playbook](Development-Pipeline-and-Hermes-Playbook):**  
   Production engineering guide to the Tri-Tier architecture, Hermes fleet, ZipAI token protocol, LangSmith evaluation harness, and MkDocs GitHub Pages automation.

7. **[Persona Opportunity Map](Persona-Opportunity-Map):**  
   Analysis of business owners, technical planners, automation practitioners, devs, and agencies. Evaluates Builderpack competitive characteristics and progressive depth disclosure models.

8. **[CLI and API Reference](CLI-and-API-Reference):**  
   Complete command-line interface usage, flags, options, and JavaScript core API exports.

---

## 🌐 External Portals

* **[Evergreen MkDocs Site](https://rjmad1.github.io/AgentDevelopmentFactory/)**: Published via GitHub Pages on every commit.
* **[GitHub Actions CI/CD](https://github.com/rjmad1/AgentDevelopmentFactory/actions)**: Live matrix test runs, linting, CycloneDX SBOM generation (`npm run sbom`), `npm audit`, and doc deployments.
* **Repository Governance & AI Maps**: See `REPO_MAP.md`, `SECURITY.md`, `CONTRIBUTING.md`, `catalog-info.yaml`, and `.github/CODEOWNERS` in the root repository.
