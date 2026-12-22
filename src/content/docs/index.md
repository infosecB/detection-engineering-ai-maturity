---
title: Detection Engineering AI Maturity Framework
description: A community framework for assessing how organizations apply AI and large language models across a detection engineering program.
head:
  - tag: title
    content: Detection Engineering AI Maturity Framework
---

A community framework for assessing how organizations apply AI and large language models across a detection engineering program, from the involved people, processes, and technology to detection ideation, authoring, testing, tuning, and continuous improvement.

Four maturity levels across ten dimensions (six Foundations plus four Detection Lifecycle). The full level-by-level criteria are in [The Matrix](./matrix/).

## Levels

| | Name | Defining trait |
|---|---|---|
| **L0** | None | No AI/LLM use in detection engineering. |
| **L1** | Experimental | Ad-hoc individual use of public chatbots. No governance, no shared tooling, no evaluation. |
| **L2** | Integrated | AI is embedded in team workflows with shared tooling, org-context RAG, policy, and human-in-the-loop review. |
| **L3** | Autonomous | Agentic systems propose, test, and ship detections under guardrails with measurable ROI and continuous quality control. |

See [Maturity Levels](./levels/) for full definitions and characteristic signals.

## Dimensions

<div class="dimension-groups">
<div>
<p class="group-label">Foundations</p>
<dl>
<dt><a href="./dimensions/strategy-governance/">Strategy &amp; Governance</a></dt>
<dd>Leadership sponsorship, AI usage policy, model/vendor selection, risk acceptance, and ethics.</dd>
<dt><a href="./dimensions/people-skills/">People &amp; Skills</a></dt>
<dd>AI literacy of the Detection Engineering team, prompt design, oversight discipline, hiring criteria, and career paths.</dd>
<dt><a href="./dimensions/tooling-infrastructure/">Tooling &amp; Infrastructure</a></dt>
<dd>Models, IDE integrations, MCP servers, agent frameworks, observability, and sandboxing.</dd>
<dt><a href="./dimensions/data-knowledge/">Data &amp; Knowledge</a></dt>
<dd>RAG corpora, telemetry-as-context, prompt libraries, eval datasets, and rejected outputs.</dd>
<dt><a href="./dimensions/evaluation-qa/">Evaluation &amp; QA</a></dt>
<dd>Golden datasets, regression suites, hallucination tracking, drift monitoring, and red-team evals.</dd>
<dt><a href="./dimensions/security-privacy-safety/">Security, Privacy &amp; Safety</a></dt>
<dd>Prompt-injection defenses, data-egress controls, PII/secret redaction, output validation, and supply-chain risk.</dd>
</dl>
</div>
<div>
<p class="group-label">Detection Lifecycle</p>
<dl>
<dt><a href="./dimensions/detection-ideation/">Detection Opportunity Ideation</a></dt>
<dd>AI-assisted sourcing and prioritization of detection ideas from threat intel, Incident Response post-mortems, red/purple team work, threat modeling, and attack-path analysis.</dd>
<dt><a href="./dimensions/detection-authoring/">Detection Authoring</a></dt>
<dd>AI-assisted detection drafting, refactoring, translation, and metadata authoring.</dd>
<dt><a href="./dimensions/detection-testing/">Detection Testing &amp; Validation</a></dt>
<dd>AI-assisted test generation, FP prediction, adversary emulation, and validation gating.</dd>
<dt><a href="./dimensions/tuning-coverage/">Tuning, Coverage &amp; Continuous Improvement</a></dt>
<dd>AI-driven tuning, coverage-gap analysis, and feedback loops from post-deploy outcomes.</dd>
</dl>
</div>
</div>

## Using this framework

1. Read [The Matrix](./matrix/) and the [Maturity Levels](./levels/).
2. Score your organization against each dimension using the [Self-Assessment](./self-assessment/) guide.
3. Identify gaps and prioritize the lowest-scoring dimensions that materially affect program safety.

:::caution[Balance your maturity levels]
A team at L3 in Detection Authoring with L0 in Evaluation & QA ships unsafe detections faster than a team at L1 across the board. Foundations gate Lifecycle.
:::

## Start with your detection program

This framework is inspired by and complementary to two frameworks that assess the maturity of the overall detection program:

- [Detection Engineering Maturity Matrix](https://detectionengineering.io) by Kyle Bailey
- [Threat Detection Maturity Framework](https://github.com/haidermdost/Threat-Detection-Maturity-Framework) by Haider Dost

I highly recommend that all teams use them to help drive the foundational components of their detection engineering programs. This framework focuses specifically on the AI/LLM dimension of that program.

## Why this framework exists

In recent years (possibly even months), AI in detection engineering has moved from curiosity and experimentation to operational reality. Many teams are somewhere on the journey from "individuals quietly use ChatGPT" to "agentic systems author and tune detections." There isn't a shared vocabulary for where any given team is on that journey, what the next step looks like, or prerequisites for moving forward.

This framework is my attempt at that vocabulary. It's opinionated, vendor-neutral, and open-source so the community can correct, sharpen, and extend it.

## License

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
