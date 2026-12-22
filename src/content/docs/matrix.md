---
title: The Maturity Matrix
description: The full 10x4 maturity matrix for AI/LLM use in detection engineering.
tableOfContents: false
head:
  - tag: style
    content: |
      :root { --sl-content-width: 84rem; }
      .sl-markdown-content table {
        display: table;
        table-layout: fixed;
        width: 100%;
        font-size: 0.8125rem;
      }
      .sl-markdown-content table th:first-child,
      .sl-markdown-content table td:first-child { width: 13%; }
      .sl-markdown-content table td:first-child a {
        font-weight: 600;
        color: var(--sl-color-white);
        text-decoration: none;
      }
      .sl-markdown-content table td:first-child a:hover {
        color: var(--sl-color-text-accent);
        text-decoration: underline;
      }

      /* Level ramp: a rule above each level column that darkens from L0 to L3 */
      .sl-markdown-content table thead th { border-top: 3px solid transparent; }
      .sl-markdown-content table thead th:nth-child(2) { border-top-color: var(--sl-color-hairline); }
      .sl-markdown-content table thead th:nth-child(3) { border-top-color: color-mix(in srgb, var(--sl-color-accent) 40%, transparent); }
      .sl-markdown-content table thead th:nth-child(4) { border-top-color: color-mix(in srgb, var(--sl-color-accent) 70%, transparent); }
      .sl-markdown-content table thead th:nth-child(5) { border-top-color: var(--sl-color-accent); }

      /* Narrow screens: one block per dimension, levels stacked with labels */
      @media (max-width: 768px) {
        .sl-markdown-content table,
        .sl-markdown-content table tbody { display: contents; }
        .sl-markdown-content table thead { display: none; }
        .sl-markdown-content table tr {
          display: block;
          border: 1px solid var(--sl-color-hairline);
          margin: 1rem 0;
        }
        .sl-markdown-content table tbody td,
        .sl-markdown-content table tbody td:first-child {
          display: block;
          width: auto;
          border: none;
          border-bottom: 1px solid var(--sl-color-hairline);
          padding: 0.75rem 1rem;
          font-size: 0.9375rem;
        }
        .sl-markdown-content table tbody td:first-child { font-size: 1rem; }
        .sl-markdown-content table tbody td:last-child { border-bottom: none; }
        .sl-markdown-content table td:not(:first-child)::before {
          display: block;
          font-family: var(--sl-font-mono);
          font-size: 0.75rem;
          color: var(--sl-color-gray-3);
          margin-bottom: 0.25rem;
        }
        .sl-markdown-content table td:nth-child(2)::before { content: "L0: None"; }
        .sl-markdown-content table td:nth-child(3)::before { content: "L1: Experimental"; }
        .sl-markdown-content table td:nth-child(4)::before { content: "L2: Integrated"; }
        .sl-markdown-content table td:nth-child(5)::before { content: "L3: Autonomous"; }
      }
---

Each row is one dimension. Read across a row to see how AI use in that area changes from L0 to L3, or down a column to see what a level asks of the whole program. Score each dimension on its own, using the [Self-Assessment](../self-assessment/) guide.

The matrix is also available as a [CSV file](../assets/matrix.csv).

## Foundations

| Dimension | L0: None | L1: Experimental | L2: Integrated | L3: Autonomous |
|---|---|---|---|---|
| <span id="strategy--governance"></span>[Strategy & Governance](../dimensions/strategy-governance/) | No AI strategy for Detection Engineering. AI is either out of scope or actively prohibited pending policy. | Unofficial acceptance of individual AI use. No written policy, no leadership visibility, no risk acceptance. | Written AI usage policy in force: data-sensitivity tiers, approved models/vendors, escalation paths. Leadership sponsors a defined pilot scope. AI-specific risks (data egress, hallucination impact, model regression) are on the risk register. | AI is a funded line in the Detection Engineering roadmap with reported ROI. Model and vendor reviews are periodic. Governance forum reviews agent autonomy expansions. Policy is enforced by tooling, not just memo. |
| <span id="people--skills"></span>[People & Skills](../dimensions/people-skills/) | No AI literacy expected or developed. No training. AI experience isn't a hiring criterion. | Individual self-teaching. A few engineers are heavy AI users. Most aren't. Skill is unevenly distributed and tribal. | Team-wide AI fluency baseline: prompt design, RAG behavior, oversight discipline. Reviewing AI output is a defined competency. Hiring assesses AI workflow experience. | Engineers design and tune agents, write quality control evals, and audit AI behavior. Oversight discipline is taught and measured. Career ladders include AI-native Detection Engineering roles distinct from "user of AI tools." |
| <span id="tooling--infrastructure"></span>[Tooling & Infrastructure](../dimensions/tooling-infrastructure/) | Conventional Detection Engineering tooling only: SIEM consoles, detection-as-code repo, ticketing. No AI surface of any kind. | Public chatbots accessed in a browser. No IDE integration, no logging, no rate or cost controls, no shared configuration. | Sanctioned AI surface (IDE plugin, internal app, or MCP-enabled tools) with logging, observability, model selection, and cost/rate controls. Self-hosted or contracted SaaS with documented data-use terms. | Mature agentic infrastructure: orchestration, sandboxed tool execution, structured outputs, multi-model routing, cost/latency budgets, deep observability of agent decisions. |
| <span id="data--knowledge-management"></span>[Data & Knowledge Management](../dimensions/data-knowledge/) | No AI-accessible knowledge corpus. Tribal knowledge lives in engineers' heads and scattered wikis. | Engineers paste snippets and reports into chatbots ad-hoc. No indexed corpus, no retrieval, no curation. | Maintained RAG corpora over the detection repo, log/schema docs, runbooks, and at least one Threat Intel feed. Corpora are owned, scheduled for refresh, and version-controlled. | Telemetry-as-context: agents query live data shapes, incident graphs, and threat-intel knowledge graphs. Prompt libraries, eval datasets, and rejected outputs are versioned, first-class assets. |
| <span id="evaluation--qa"></span>[Evaluation & QA](../dimensions/evaluation-qa/) | No AI output to evaluate. | No formal evals. "Looks right to me" review at point of use. Wins and failures are anecdotal. | Golden datasets exist for the main AI use cases (rule authoring, Threat Intel extraction, triage). Regression suites run in CI. Hallucination, FP impact, and drift are tracked. | Continuous evals gate production deploys. Outcome-based metrics (post-deploy FP/TP, MTTD deltas) feed back into evals. Red-team eval suites cover prompt injection, jailbreaks, and policy bypass. |
| <span id="security-privacy--safety"></span>[Security, Privacy & Safety](../dimensions/security-privacy-safety/) | Not applicable. No AI surface to secure. | No prompt-injection or data-egress controls. PII, secrets, customer data, and proprietary detection logic may leave the org via public chatbots. | Data-classification enforced at the AI surface: PII/secret redaction, allowed-source lists, model-routing based on sensitivity. Outputs validated against schema/policy before action. Model and provider SBOM tracked. | Prompt-injection defenses red-teamed on a schedule. Output validators block unsafe tool use and dangerous actions. Model supply chain monitored for regressions and provenance. AI-specific incident-response runbooks exercised. |

## Detection Lifecycle

| Dimension | L0: None | L1: Experimental | L2: Integrated | L3: Autonomous |
|---|---|---|---|---|
| <span id="detection-opportunity-ideation"></span>[Detection Opportunity Ideation](../dimensions/detection-ideation/) | Manual ideation from Threat Intel reports, Incident Response post-mortems, red/purple team findings, and threat modeling exercises. Detection opportunities surface in heads and meetings. | Engineers paste reports, post-mortems, or assessment write-ups into a chatbot for ad-hoc summarization or IOC/TTP extraction. Output is unstructured and unverified. | Sanctioned tooling extracts detection opportunities from multiple input sources (Threat Intel, Incident Response post-mortems, red/purple team reports, threat models) into a normalized format. Opportunities are contextualized against the org's environment, telemetry, and prior coverage. | Agentic pipeline runs continuously: ingest from all sources, enrich, contextualize against org telemetry, propose prioritized detection opportunities based on coverage gaps and observed adversary activity. Opportunities are tied to observable evidence in-org and weighted by source confidence. |
| <span id="detection-authoring"></span>[Detection Authoring](../dimensions/detection-authoring/) | Engineers hand-write all detections from scratch. No AI assistance. | Engineers paste threat reports into ChatGPT for ad-hoc rule drafts. No shared prompts, no eval, no schema awareness. Output quality varies wildly per engineer. | Shared AI assistant with RAG over the org's detection corpus, log schema, and style guide. Generated detections require human review before merge. Prompts and tool definitions are version-controlled and maintained in git. | Agents draft, test, and open PRs for detections from detection opportunity inputs. Humans approve PRs. They don't author them. Cross-platform translation (e.g., Sigma to KQL to SPL) is automated. Quality control gates block low-quality submissions. |
| <span id="detection-testing--validation"></span>[Detection Testing & Validation](../dimensions/detection-testing/) | Manual review if any. Mostly visual inspection of rules before deploy. | Engineers occasionally ask a chatbot for test ideas or sample log lines. No structured generation, no execution. | AI generates atomic-style tests aligned to each new detection. Tests execute in a validation environment as part of CI. FP rate is estimated against a sample of historical telemetry before merge. | Agents predict FP rate against full historical telemetry, generate adversary-emulation scenarios mapped to MITRE techniques, and gate PRs on validation outcomes. Failed validations become new evals automatically. |
| <span id="tuning-coverage--continuous-improvement"></span>[Tuning, Coverage & Continuous Improvement](../dimensions/tuning-coverage/) | Manual tuning, reactive and ticket-driven. MITRE mapping is sparse or absent. | Engineers ask chatbots for tuning ideas case-by-case. No systematic loop, no coverage view. | AI assists with FP root-cause analysis and recommends tuning changes. Coverage maps (MITRE, crown-jewel) are AI-maintained and reviewed. Recommendations require human approval. | Continuous AI-driven tuning, coverage-gap analysis, and prioritization. Post-deploy outcomes feed agent learning. Detection portfolio health (coverage, FP-rate, age, ownership) is reported automatically to leadership. |

