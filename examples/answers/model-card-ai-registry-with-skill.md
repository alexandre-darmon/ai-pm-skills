*Answer of the model with [`model-card-ai-registry`](../../skills/model-card-ai-registry/SKILL.md) (version 0.3.3), unedited. [Back to the examples](../README.md). [Full request](../../skills/model-card-ai-registry/evals/model-card-ai-registry-001/prompt.md).*

---

**Not registered: 9 required items are missing.** "Accuracy looks great" is not an eval result, so no accuracy figure goes on this card. The draft below is for filing as a draft only.

# Model card: LoanNotes

## Purpose and out-of-scope uses
- **Purpose:** summarises loan officer meetings from meeting transcripts.
- **Out of scope (proposed, to confirm by J. Martin):**
  - Credit decisions, or any input to them.
  - Customer-facing communications sent without officer review.
  - The official record of what was agreed with a customer.
  - Meetings outside retail lending.

## Version bundle
| Part | Value |
|---|---|
| Model | Vendor-X 4.2 |
| Dated model snapshot | **Missing** (engineering) |
| System prompt version | **Missing** (engineering) |
| Parameters | **Missing** (engineering) |
| Tools | **Missing**, or "none" (engineering) |
| Knowledge base snapshot | **Missing**, or "none" (engineering) |

"Vendor-X 4.2" is a model name the vendor can change. The card needs the pinned snapshot.

## Eval record (suite version, run date, harness)
**Incomplete.** No eval has been provided.

| Class | Cases | Pass rate | 95% interval | Threshold | Signed by, on | Pass / fail |
|---|---|---|---|---|---|---|
| Classes to define (e.g. figures and amounts, commitments, customer-stated constraints, action items) | – | – | – | – | – | – |

Worst class: not known. No overall figure may be quoted until the per-class results exist.

## Set composition
**Missing** (eval owner): cases per class, real and synthetic share, source and period, set version, private holdout size.

## Judge
**Missing** (eval owner), if any grader is an LLM: judge model and version, the expert-labelled set, TPR, TNR, and whether rates are corrected. A judge without TPR and TNR is recorded as not validated.

## Known failure modes
**Missing** (eval owner). The card is incomplete without an error analysis. Candidate modes to check in the review (hypotheses, not findings): a wrong figure or rate, an omitted commitment, an attribution to the wrong speaker, an invented detail.

## Limits
**Missing** (eval owner), to come from the error analysis. Known without it: transcripts only, so no audio or documents are covered.

## Declared accuracy
**Cannot be completed.** Whether this applies depends on the classification. If it does, the metric, per-class level, interval and conditions where accuracy drops must trace to the eval record above. Checklist for counsel (compliance).

## Monitoring plan (all proposed, to confirm by J. Martin)
- **Sample:** 30 summaries per month, drawn across officers.
- **Grading:** by a second officer against the transcript, using the same classes as the eval.
- **Alert threshold:** to be set from the signed class thresholds.
- **Who can suspend:** J. Martin.
- **Incidents:** reported to compliance.

## Guardrails (proposed, to confirm by J. Martin)
- Every summary is reviewed by the loan officer before it is filed.
- Summaries carry a visible "AI-generated" label.
- Transcripts and summaries are retained under the existing retail lending record rules. Compliance to confirm retention.

## Autonomy level per step and oversight
**Proposed:** the model drafts and a human approves every summary. Confirm the level against the autonomy ladder (J. Martin). J. Martin can stop the system. On stop, officers write notes manually. Restart needs the owner's sign-off on a fresh eval.

## AI Act classification
**Missing** (compliance): the result of the AI Act classification and the date. Counsel review: to confirm by compliance.

## Owners and review date
- **Owner:** J. Martin, retail lending.
- **Engineering owner:** missing.
- **Review date (proposed):** 2027-02-18, three months from today (2026-11-18). Confirm by J. Martin.

## Status and end of life
- **Status:** unknown. Please confirm whether LoanNotes is pilot or live (J. Martin).
- **Retire if (proposed):** a failed monitoring run is not fixed within 30 days, or the vendor deprecates the model without a re-run on the same cases.
- **On shutdown (proposed):** fall back to manual notes.
- **Vendor deprecation date for Vendor-X 4.2:** missing (engineering). The review date must fall before it.
- **Record retention after retirement:** a question for counsel.

## Changelog
| Version | Change | Eval delta per class, tie or not | Approved by, on |
|---|---|---|---|
| Vendor-X 4.2, prompt version unknown | First registry entry, recorded 2026-11-18, after the fact | None, no baseline | **Missing** (J. Martin) |

The review date is not moved by this entry.

## What is missing and who provides it
| # | Item | Provider |
|---|---|---|
| 1 | Dated model snapshot, prompt version, parameters, tools, knowledge base snapshot | Engineering |
| 2 | Eval results per class, with cases, pass rate, interval and run date | Eval owner |
| 3 | Set composition and holdout size | Eval owner |
| 4 | Judge validation (TPR and TNR), if an LLM grades | Eval owner |
| 5 | Failure modes and limits from an error analysis | Eval owner |
| 6 | Thresholds per class, signed before the run | J. Martin |
| 7 | AI Act classification and counsel review status | Compliance |
| 8 | Current status (pilot or live) and the vendor's deprecation date | J. Martin, engineering |
| 9 | Approval of the proposed defaults (guardrails, monitoring, end of life, review date) | J. Martin |

Please also tell me where the "looks great" judgement came from. If it came from officers' impressions, it can be recorded as informal feedback, but not as accuracy. If an eval exists, send me its results and I'll fill in the table.
