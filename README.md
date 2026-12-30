<p align="center"><img src="assets/banner.svg" alt="AI PM Skills: Specify, Build, Evaluate, Prove" width="100%"></p>

<p align="center"><b>Evals as evidence.</b> 29 Agent Skills for AI product managers in regulated companies: prove an AI feature works, what each correct answer costs, and what the regulator will ask for.</p>

<p align="center">By <a href="#author">Alex Darmon</a> · <a href="https://aiunmagic.com">aiunmagic.com</a></p>

In a bank or an insurer, "is it good enough?" is not a feeling. Three readers ask for proof:

| Reader | Asks | Answered by |
| --- | --- | --- |
| The user, and the team that serves them | Does it give correct answers on the questions people really ask? | `error-analysis`, `build-evals`, `llm-judge-calibration`, `production-evals-monitoring` |
| The sponsor | What does one correct answer cost, and is it worth it? | `assistant-kpis-cost-per-outcome`, `ai-roi-quantification`, `model-selection` |
| The regulator, the auditor, counsel | Were the bars set before testing? Are the test data representative? Is performance watched after release? | `ai-act-classification`, `model-card-ai-registry`, `production-evals-monitoring` |

## Quick start

```bash
claude plugin marketplace add alexandre-darmon/ai-pm-skills
claude plugin install ai-pm-skills@ai-pm-skills     # all 29, in Claude Code
```

Then describe your problem: the right skill loads on its own. Another tool? See [Install](#install).

## See the difference

> The risk committee signed a 97% threshold for the riskiest of our four queues. The new prompt got 147 of 150 claims right on it (98%). Can I tell them it's a go?

| | Model alone | With `build-evals` |
| --- | --- | --- |
| **Verdict** | Not a clean yes: 150 claims are too few | Not a clean go: the bar is not demonstrated |
| **What to do on Thursday** | Test more first, or go live with spot-checks and a rollback trigger | Ship the three other queues; the risky one goes live behind human review |
| **Who carries the risk** | Not said | The committee, in writing, if it accepts the score as it is |

The model alone sees the problem; the skill turns it into a decision. [Three examples, with the full answers](examples/README.md).

## What you can do with it

<p align="center"><img src="assets/lifecycle.svg" alt="Four blocks in a loop, Specify, Build, Evaluate and Prove, with their skills, marked tested or draft" width="100%"></p>

| You need to… | Run | Block |
| --- | --- | --- |
| Decide whether an AI idea is worth a PRD, and what to ask the sponsor | `/ai-pm-skills:ai-opportunity-assessment` | Specify |
| Write the PRD of a feature that generates, extracts, classifies or acts | `/ai-pm-skills:llm-feature-prd` | Specify |
| Test on the real model whether an idea holds, before writing the PRD | `/ai-pm-skills:ai-feasibility-spike` | Build |
| Decide what a prototype you built becomes: rebuilt, registered or retired | `/ai-pm-skills:prototype-handover` | Build |
| Find out how the feature really fails before choosing any metric | `/ai-pm-skills:error-analysis` | Evaluate |
| Decide whether the feature is good enough to ship | `/ai-pm-skills:build-evals` | Evaluate |
| Know whether an LLM judge can be trusted | `/ai-pm-skills:llm-judge-calibration` | Evaluate |
| Test an agent before it acts alone | `/ai-pm-skills:agent-evals` | Evaluate |
| Find out whether a RAG fails at retrieval or at generation | `/ai-pm-skills:retrieval-evaluation` | Evaluate |
| Choose an AI vendor on your own evidence | `/ai-pm-skills:ai-vendor-evaluation` | Evaluate |
| Show the comex whether the assistant helps, and what a correct answer costs | `/ai-pm-skills:assistant-kpis-cost-per-outcome` | Prove |
| Classify a use case under the EU AI Act and list the evidence it asks for | `/ai-pm-skills:ai-act-classification` | Prove |

Three ways in:

- **An idea:** `ai-opportunity-assessment` → `ai-feasibility-spike` → `llm-feature-prd`.
- **Is it good enough?** `trace-review-tool` → `error-analysis` → `build-evals` → `llm-judge-calibration`.
- **Ship it:** `prototype-handover` → `release-to-production` → `model-card-ai-registry`.

## Do the skills help?

Each skill runs on the same cases with and without it, and enters the catalog only if it clears its bar, holds every red line and beats the model alone by at least 10 points. Small gains are published too.

<!-- gains:start -->
| Test | Model alone | With the skill | Gain |
| --- | --- | --- | --- |
| Regex graders, 29 skills | 39% | **97%** | +58 |
| Claude Opus 5.5, 29 skills, current runs | 70% | 85% | +15 |
| GPT-6.1 Sol, 29 skills, current runs | 63% | 72% | +9 |
| Jev 1.14, 29 skills, current runs | 80% | 90% | +10 |
| Red lines held (the one thing the answer must never do) | 71% | **100%** | |
| Stays silent on near-miss requests | — | **100%** | |

<sub>Sonnet 5.5 answers each case 3 times. **Regex graders** check what the skill asks for, and were written by the skills' author. The **judges** grade overall quality without knowing which answers used the skill: Opus is from the same family as the model that answers, GPT-6.1 Sol and Jev are from other vendors, and none checks legal correctness. [How the skills are tested](docs/testing-approach.md) · [per-skill numbers and intervals](skill-eval-gains.md).</sub>
<!-- gains:end -->

<p align="center"><img src="assets/evals.svg" alt="Per catalog skill: regex score of the model alone and with the skill, and the gains seen by three blind judges" width="100%"></p>

## Catalog

<details>
<summary><b>All 29 skills</b></summary>

<!-- catalog:start -->
29 skills in four blocks, hard cap 30. Each one owns its triggers: no two skills compete for the same request, and the validator flags descriptions that overlap. **Available** skills are in `skills/`: their last recorded run (three runs per case, on today's text and cases) passes, the validator checks it on every push, and they install from the marketplace. **Drafts** are written and pass the free checks, not yet the paid runs.

### Available (29)

| Skill | Block | What it does |
| --- | --- | --- |
| [`ai-opportunity-assessment`](skills/ai-opportunity-assessment/SKILL.md) | Specify | AI or not, in which form, and the dated ask with its stop conditions. |
| [`llm-feature-prd`](skills/llm-feature-prd/SKILL.md) | Specify | PRD for an LLM feature: autonomy level per step, failure paths, eval stub, guardrails, stop conditions. |
| [`process-ai-redesign`](skills/process-ai-redesign/SKILL.md) | Specify | Level per step for a whole process, gates, scenarios with ROI lines, migration path. |
| [`ai-data-requirements`](skills/ai-data-requirements/SKILL.md) | Specify | Fields and documents a feature reads and writes: owners, expiry, flows, lawful basis. |
| [`ai-interaction-patterns`](skills/ai-interaction-patterns/SKILL.md) | Specify | What users see: sources, confidence only when calibrated, correction, refusal, escalation. |
| [`agent-design-and-tooling`](skills/agent-design-and-tooling/SKILL.md) | Build | An agent's loop, tools, permission matrix, stop conditions and traces. |
| [`ai-feasibility-spike`](skills/ai-feasibility-spike/SKILL.md) | Build | A throwaway prototype on the real model: one question, appetite and bar set first, n of N with intervals, cost per correct answer. |
| [`system-prompt-and-guardrails`](skills/system-prompt-and-guardrails/SKILL.md) | Build | System prompt plus input, output and action guardrails, with a red-team set. |
| [`trace-review-tool`](skills/trace-review-tool/SKILL.md) | Build | A thin review app a coding agent builds over masked traces: pass/fail with critique, reviewer and time on every label. |
| [`prototype-handover`](skills/prototype-handover/SKILL.md) | Build | What a PM-built AI tool becomes in a bank: rebuilt, registered at its EUC tier or retired; suite and baseline as the contract. |
| [`build-evals`](skills/build-evals/SKILL.md) | Evaluate | Eval set, graders, per-class thresholds signed before the run, intervals, baseline; per-component checks. |
| [`error-analysis`](skills/error-analysis/SKILL.md) | Evaluate | Read real traces, find and price failure modes before choosing any metric or judge. |
| [`llm-judge-calibration`](skills/llm-judge-calibration/SKILL.md) | Evaluate | Validate an LLM judge with TPR and TNR on held-out labels; correct the rate it reports. |
| [`synthetic-eval-data`](skills/synthetic-eval-data/SKILL.md) | Evaluate | Synthetic inputs from dimensions grounded in real traffic, with the share declared; counterfactual variants. |
| [`agent-evals`](skills/agent-evals/SKILL.md) | Evaluate | End state, forbidden events, pass^k with bounds, prompt injection measured as utility under attack. |
| [`retrieval-evaluation`](skills/retrieval-evaluation/SKILL.md) | Evaluate | RAG evaluated in two stages: retrieval at the k sent, then generation on fixed contexts. |
| [`model-selection`](skills/model-selection/SKILL.md) | Evaluate | Choose a model on your own suite: cost per success, noise test, decision record. |
| [`ai-vendor-evaluation`](skills/ai-vendor-evaluation/SKILL.md) | Evaluate | Buy on your own bake-off: cost per correct outcome, benchmark audit, clauses that keep quality testable. |
| [`red-team-evals`](skills/red-team-evals/SKILL.md) | Evaluate | Plan and read an attack campaign on an assistant or RAG: classes, sizing, rates with intervals, residual-risk record. Never "robust". |
| [`multi-turn-evals`](skills/multi-turn-evals/SKILL.md) | Evaluate | Evaluate whole conversations: scripted and simulated cases, a validated simulator, conversation-level graders, pass^k. |
| [`release-to-production`](skills/release-to-production/SKILL.md) | Evaluate | Ship a change: offline gate, shadow, canary, A/B only if the sample allows. |
| [`production-evals-monitoring`](skills/production-evals-monitoring/SKILL.md) | Evaluate | Quality after release: sampled judges, control limits, owners, and the AI Act art. 72 plan. |
| [`conversation-analysis`](skills/conversation-analysis/SKILL.md) | Evaluate | What people really ask the assistant, and how it goes, with personal data masked first. |
| [`assistant-kpis-cost-per-outcome`](skills/assistant-kpis-cost-per-outcome/SKILL.md) | Prove | KPIs for an assistant or agent: quality by domain, adoption, cost per correct outcome. |
| [`ai-roi-quantification`](skills/ai-roi-quantification/SKILL.md) | Prove | ROI of a live AI product: volume × quality × unit value − costs, baseline, sensitivity. |
| [`ai-act-classification`](skills/ai-act-classification/SKILL.md) | Prove | EU AI Act role, risk category, obligations and the eval evidence each article asks for. Never a verdict. |
| [`model-card-ai-registry`](skills/model-card-ai-registry/SKILL.md) | Prove | The eval record of each version: results per class with intervals, judge, signed thresholds, limits. |
| [`ai-incident-playbook`](skills/ai-incident-playbook/SKILL.md) | Prove | Contain, roll back, report on time, and turn every incident into regression cases before the fix ships. |
| [`ai-adoption-plan`](skills/ai-adoption-plan/SKILL.md) | Prove | Adoption proven on correct outcomes, over-trust measured, training by role, AI Act art. 4 evidence. |
<!-- catalog:end -->

</details>

> **Not legal advice.** Six skills touch the law (`ai-act-classification`, `ai-vendor-evaluation`, `model-card-ai-registry`, `production-evals-monitoring`, `ai-incident-playbook`, `prototype-handover`). They produce classifications, checklists and questions for counsel, never a conformity verdict.

## Install

Every skill follows the [Agent Skills](https://agentskills.io) standard. The evals ran on Claude only, and only the Claude Code and claude.ai routes were tested on this repo; the others follow vendor docs. Single skills, updates, pinning and limits: [docs/install.md](docs/install.md).

<details>
<summary><b>claude.ai and the Claude apps</b></summary>

Download a skill's zip from the [latest release](https://github.com/alexandre-darmon/ai-pm-skills/releases/latest) and upload it under Customize > Skills. One zip per skill.

</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
codex plugin marketplace add alexandre-darmon/ai-pm-skills
codex plugin add ai-pm-skills@ai-pm-skills
```

</details>

<details>
<summary><b>GitHub Copilot</b></summary>

```bash
copilot plugin marketplace add alexandre-darmon/ai-pm-skills
copilot plugin install ai-pm-skills@ai-pm-skills
```

</details>

<details>
<summary><b>Cursor, Gemini CLI, Antigravity, Devin, Kiro, OpenCode, Command Code and others</b></summary>

| Tool | Command |
| --- | --- |
| Cursor | `npx skills add alexandre-darmon/ai-pm-skills --skill '*' -a cursor -g` |
| Gemini CLI | `gemini extensions install https://github.com/alexandre-darmon/ai-pm-skills` |
| Google Antigravity | `agy plugin install https://github.com/alexandre-darmon/ai-pm-skills` |
| Windsurf (now Devin) | `devin plugins install alexandre-darmon/ai-pm-skills` |
| Kiro | `npx skills add alexandre-darmon/ai-pm-skills --skill '*' -a kiro-cli -g` |
| OpenCode | `npx skills add alexandre-darmon/ai-pm-skills --skill '*' -a opencode -g` |
| Command Code | `cmd skills add alexandre-darmon/ai-pm-skills -g` |
| Any other agent | `npx skills add alexandre-darmon/ai-pm-skills` and pick from the list |

</details>

## Go further

- [The method](docs/method.md): what sets the skills apart, who does what, whose work they build on.
- [How a skill is evaluated](docs/evaluation.md) and [per-skill numbers](skill-eval-gains.md).
- [Contributing](CONTRIBUTING.md) and [changelog](CHANGELOG.md).

**Looking for discovery, roadmaps or positioning?** Not here on purpose: they read the same with or without AI, and Teresa Torres, Marty Cagan or [pm-skills](https://github.com/phuryn/pm-skills) already cover them. **Looking for how to build an eval harness?** Hamel Husain and Shreya Shankar's [evals course and skills](https://github.com/ai-evals-course/evals-skills) are the engineering reference; this repo is the decision side and credits them.

## Author

Alex Darmon, AI and data product manager in banking and retail, with an analytics and observability background. The skills come from client missions on internal assistants, chat-with-your-data products and agents; client data never leaves the client. Writing at [aiunmagic.com](https://aiunmagic.com).

## License

Code is [MIT](LICENSE); skills, foundations and docs are [CC BY 4.0](LICENSE-CC-BY-4.0): reuse and adapt them, with credit.
