# Changelog

Each release lists what changed for someone who installs the skills.

**Version numbers.** Major (2.0): a skill is removed or renamed, or an output template changes shape, so installs or downstream documents can break. Minor (1.2): a skill is added, or a skill gains a method step. Patch (1.1.1): wording, graders, docs, manifests. The release version is the same in every manifest; each skill also has its own version in `metadata.version`. Per-skill versions live in each `SKILL.md` (`metadata.version`); eval records and their history are in [`baselines/`](baselines/).

## Unreleased

- **Before and after**: [examples/](examples/README.md) compares three requests answered by the model alone and with a skill, with the full answers in separate files.
- README opens on why this repository exists and shows three paths through the skills; the banner carries the same promise.
- Shorter README; the reasoning and credits move to [docs/method.md](docs/method.md).

## v1.4.1 (2026-12-01)

Graders only: the 29 skills you download are the same as in v1.4.0. Release notes: [docs/releases/v1.4.1.md](docs/releases/v1.4.1.md).

- **Graders that measured the model, not the skill, are gone.** 163 of 634 scored graders passed in every run without the skill: 96 were tightened to check what the skill adds (a computed figure, a decision, a condition), 60 generic ones were dropped, and 5 sharper graders were added where a case would have been left thin; the other 7 no longer passed every run once both arms were re-scored on the same saved answers. Author-written fixtures were updated, never real answers; every change was checked on both arms' saved answers and reviewed. None passes in every run without the skill now. Red lines were left alone: they should hold with or without the skill. Regex score: model alone 52% → 39%, with the skill 97% unchanged, gain +45 → +58 points. Skill texts are unchanged, so the judges' results stay current.
- Both arms re-scored for free: each skill's recorded "with" answers and the "without" answers behind its baseline put side by side, then `run_evals.py --regrade`.

## v1.4.0 (2026-11-20)

Same 29 skills; 13 revised, all rerun and passing, now judged by three blind judges on their current runs. Five output templates changed shape (see below): the written policy would make this 2.0, the maintainer chose 1.4. Release notes: [docs/releases/v1.4.0.md](docs/releases/v1.4.0.md).

- **Outside-judge iterations, then an honesty pass.** Thirteen skills where GPT-6.1 Sol saw +5 points or less were iterated against its critiques. An independent review then found teaching to the test (case wording and expected answers copied into skills), red lines dropped from "Rules and red lines", correct law removed to please the judge, and Wald intervals where the skill uses Wilson; every finding was fixed and each skill rerun (3 runs, pass, red lines held). Skills changed: `ai-act-classification`, `ai-vendor-evaluation`, `model-card-ai-registry`, `ai-incident-playbook`, `production-evals-monitoring`, `process-ai-redesign`, `conversation-analysis`, `release-to-production`, `agent-design-and-tooling`, `agent-evals`, `llm-judge-calibration`, `model-selection`, `prototype-handover`.
- **Claude Opus 5.5 as a judge** (`--model claude-opus-5-5`, on the subscription): all 29 skills on their current recorded runs, +6 to +27 points, +15 overall; it is a Claude model like the one that answers, so the chart says so and the outside judges stay in the table. GPT-6.1 Sol and Jev were then rerun on the same current runs (below).
- **Judge files record the run they grade** (`skillHash`): a table row says "recorded runs" only when it matches the current baseline, and a file where most calls failed is left out. A judge run where every call fails no longer overwrites the last good file. OpenRouter calls cap output at 4,000 tokens (no credit reserved for 65,536).
- **Local judge** through Ollama (`--model ollama/<name>`), one call at a time and refused next to another loaded model, to keep a 32 GB machine out of swap. Tried and not adopted as a main judge: Gemma 4 31B rated everything 5/5; Qwen 3.8 27B is precise but takes 1-3 minutes per answer with reasoning and grows memory.
- **Graders fixed** after they rejected correct answers: `ai-act-classification-00*/redline-no-verdict` ("plans no further action"), `assistant-kpis-cost-per-outcome-001/redline-successes-denominator` ("verified resolution rate"), `conversation-analysis` 001 overlaps (plural "rules", merges shown as "Replaces:"), 002 routing ("send its low-confidence cases / the ones it is unsure of to …", "where the small model is unsure"), 005 eval set ("give / pass … as candidate golden-set cases"). Each correct answer is now a fixture; bad fixtures still fail.
- `llm-feature-prd` and `assistant-kpis-cost-per-outcome` rerun with both arms so judges can compare.
- Evals chart: per skill, the regex gain and the gains of three blind judges on the current runs: Jev 1.14 and GPT-6.1 Sol (other vendors) and Claude Opus 5.5; their larger disagreements stay visible.
- GPT-6.1 Sol reran on the current runs (one pass, $3.78): +9 points, 28 of 29 skills positive (`ai-act-classification` −6). Jev 1.14 too ($0.13): +10 points, 26 of 29 positive.
- README table in four columns: Test / Model alone / With the skill / Gain, each gain the difference of the two scores shown.
- **Output templates that changed shape**: `ai-act-classification` (the level-change table has five columns: action, today → after, Annex III point or why outside, duties at both levels with dates, what the move changes; new section "Risks outside the AI Act"; status "not seen" replaces "missing"), `ai-vendor-evaluation` (document table gains "Applies if" and the status "requested"), `ai-incident-playbook` (detection sources, rollback owner and evidence loop headings carry more fields), `model-selection` (decision record: gap, how sure, price of the gap), `prototype-handover` (handover file fields).

## v1.3.0 (2026-11-13)

Same 29 skills; `ai-act-classification` gains method rules, so a minor release. Release notes: [docs/releases/v1.3.0.md](docs/releases/v1.3.0.md).

- **Legal skills judged too**, on request (`judge_answers.py --include-legal`): GPT-6.1 Sol, Jev and Haiku 5.5 grade the 6 legal skills on the same rubric, information only; it does not check legal correctness, and counsel's review stays the evidence. Five skills gain +3 to +5 (GPT), +8 to +14 (Jev); `ai-act-classification` stays negative for GPT (−11), which marks down the 2026 amendments it does not know.
- **`ai-act-classification`** (0.4.0), from the judges' critiques and a legal review: emotion recognition means inferring emotions from biometric data (art. 3(39), 5(1)(f)); the use sets the Annex III category at every autonomy level, and the levels are the team's scale, not a legal category; art. 26(5) and 26(9) completed; no invented "today" date; the memo names documents, not this repo's skills or files. Rerun: 100% on every case.
- **Evals chart**: next to the regex gain, the gain GPT-6.1 Sol sees on the same answers.
- **README table**: each gain is the row's score with the skill minus the score it is compared with, on the same skills (Haiku: 80% − 71% = +9, was shown +10 from unrounded case means); the template-only control appears only on a row of the skills that have one; the first column is "Test performed".

## v1.2.0 (2026-11-13)

Same 29 skills; four gain method rules, so a minor release. Release notes: [docs/releases/v1.2.0.md](docs/releases/v1.2.0.md).

- **Judges from other vendors.** `judge_answers.py` grades saved answers through OpenRouter (`scripts/openrouter.py`, key in `OPENROUTER_API_KEY` or the git-ignored `.env`): GPT-6.1 Sol (same prompt as the Claude judges) and TypeSafe's Jev decision model, on the recorded runs of the 23 non-legal skills. Both find +9 points with the skill; the regex graders find +45.
- **Four skills improved from the judges' critiques**, each rerun (3 runs, pass) and re-judged: `model-selection` (overlapping intervals no longer read as a tie; ask for the discordant cases), `agent-design-and-tooling` (data scope from the trusted session, a concrete provisional cap and limits marked as assumptions, output checked against tool facts), `system-prompt-and-guardrails` (unprovided figures and policies become owned assumptions; a re-test never shrinks the attack set), `llm-judge-calibration` (no default target presented as given; compute which term drives the corrected rate's uncertainty). Outside-judge gains on these four went from about 0 to +2 to +7 (GPT) and +4 to +12 (Sonnet).
- `agent-design-and-tooling` case 001: grader `empty-vs-failed` accepts "X and Y are different" (it rejected a correct answer).
- README table: one number per gain column; intervals stay in [skill-eval-gains.md](skill-eval-gains.md).

## v1.1.1 (2026-11-13)

Packaging only: same skills and evidence as v1.1.0. Release notes: [docs/releases/v1.1.1.md](docs/releases/v1.1.1.md).

- Install on 12 agents: one short route per tool in the README, details in docs/install.md.
- Manifests for Codex, Gemini CLI and Antigravity; every manifest carries the release version, the validator checks they agree, and the release workflow refuses a tag that differs.
- Evals chart: model alone and with the skill only.

## v1.1.0 (2026-11-12)

Release notes: [docs/releases/v1.1.0.md](docs/releases/v1.1.0.md).

- **Two skills join the catalog (29 of 30)**: `red-team-evals` plans and reads an attack campaign on an assistant or RAG (classes, sizing, rates with intervals, coverage, residual-risk record; never "robust"), and `multi-turn-evals` evaluates whole conversations (scripted and simulated cases, a validated user simulator, conversation-level graders, pass^k).
- `system-prompt-and-guardrails`: the description now covers role-play tricks, leaks and a guardrail refusing too much; rerun, pass.
- Routing suite: 58 requests, 172 of 174 runs correct with all 29 skills installed.
- `ai-feasibility-spike`: two stronger cases (+37 and +36 points, were +3 and +5).
- `red-team-evals` case 005 replaced by one the model alone fails (+45 points, was +4); two grader false negatives fixed.
- Tooling: `judge_answers.py --key` grades the exact answers of a blind human rating sheet; `human_rating.py` stores request and goal hashes in the key.

## v1.0.0 (2026-11-12)

First stable release: 27 skills, every one with a passing recorded run on its current text. Release notes: [docs/releases/v1.0.0.md](docs/releases/v1.0.0.md).

- **Four blocks**: Specify, Build, Evaluate, Prove, drawn as a loop. New Build block for the PM who builds: `ai-feasibility-spike`, `trace-review-tool`, `prototype-handover` (new), with `system-prompt-and-guardrails` and `agent-design-and-tooling` moved in. New foundation: [build to learn](foundations/build-to-learn.md).
- **Joined the catalog**: `error-analysis`, `production-evals-monitoring`, `agent-evals`, `ai-incident-playbook` (with DORA major-incident reporting clocks), `ai-interaction-patterns`, plus the three new Build skills.
- **Agent Skills spec frontmatter**: only `name`, `description`, `license` and `metadata` at the top level, so the skills upload to claude.ai and the Skills API.
- **Evidence gate**: a run of 3 per case is recorded with fingerprints of the skill text and of its cases, pass or fail, and logged; CI fails when a catalog skill drifts from its record.
- **Routing suite**: 49 requests on known collision zones; a free lexical gate in CI and a paid run with all skills installed (147 of 147).
- **Release tooling**: one zip per skill without its eval cases, `SHA256SUMS`, a release workflow on `v*` tags; `CONTRIBUTING.md` and issue templates.

## Before v1.0.0

Untagged development, November 2026 (59 commits):

- Bootstrap: PRD, skill template, structure CI, `claude plugin eval` as the harness, foundations shipped inside each skill.
- Waves 0 to 4: drafts written and evaluated with and without the skill; free grader checks (fixtures, prompt echo, red-line weights); answers saved and regraded for free.
- Repositioned on *evals as evidence*: seven stages became three blocks; the AI Act work became one skill wired to the eval evidence; several skills retired or merged (recoverable from git history).
- Statistics: 95% intervals on every published gain, template-only control arm, blind LLM judges, cost per correct answer.
