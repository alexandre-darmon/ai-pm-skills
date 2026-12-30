# Before and after

Three requests a PM really has to answer, each asked twice: to the model alone, then to the same model with the skill installed.

## 1. The committee votes on Thursday: is it a go?

> The risk committee signed a 97% threshold for the bodily-injury queue, where a missed claim is settled before anyone looks at it. The new prompt got 147 of 150 claims right on it (98%), and the other three queues are comfortably above their bars. Can I tell them it's a go?

| | Model alone | With [`build-evals`](../skills/build-evals/SKILL.md) |
| --- | --- | --- |
| **Verdict** | Not a clean yes: 150 claims are too few | Not a clean go: the bar is not demonstrated |
| **What to do on Thursday** | Test more first, or go live with spot-checks and a rollback trigger | Ship the three other queues; the risky one goes live behind human review |
| **Who carries the risk** | Not said | The committee, in writing, if it accepts the score as it is |
| **Judges' score, out of 5** | 3.5 | **4.7** |
| **Full answer** | [read it](answers/build-evals-model-alone.md) | [read it](answers/build-evals-with-skill.md) |

**The model alone does well:** it sees that the sample is too small, gives the right interval, and asks whether the prompt was tuned on the same 150 claims. The skill's answer does not ask that.

**The skill adds:** one decision per queue instead of one for the whole system, and a named owner for the remaining risk.

## 2. My prototype costs less than the accountants: do we fund it?

> The CFO and I agreed on five days and a cost ceiling of 0.25 EUR. In three days I built an agent that codes supplier invoices, with about 14 tool calls per invoice. It got 41 of 50 right, at 0.62 EUR per invoice, already cheaper than the accountants' 0.90. Can you write my summary to say we go to the PRD?

| | Model alone | With [`ai-feasibility-spike`](../skills/ai-feasibility-spike/SKILL.md) |
| --- | --- | --- |
| **Verdict** | Not a straight go: the ceiling was missed | Reshape and re-test, no PRD yet |
| **Cost it reports** | 0.62 EUR per invoice, with the cost of fixing errors flagged but not counted | 0.76 EUR per *correct* invoice, about 0.78 EUR once errors are fixed |
| **Next step** | Two more weeks improving the agent, tested on 500 invoices | A second short spike without the agent: code does the lookups, one model call decides |
| **Judges' score, out of 5** | 3.7 | **4.8** |
| **Full answer** | [read it](answers/ai-feasibility-spike-model-alone.md) | [read it](answers/ai-feasibility-spike-with-skill.md) |

**The model alone does well:** it refuses to call this a success, holds the ceiling, and asks how accurate the accountants are on the same invoices. The skill's answer does not ask that, and it reads the ceiling as "per correct answer", which the request does not say.

**The skill adds:** the cost of a correct answer rather than of any answer, and a cheaper design to test before spending more.

## 3. Compliance wants the system registered

> Please register this for compliance. System: LoanNotes. Purpose: summarises loan officer meetings. Model: Vendor-X 4.2. Data: meeting transcripts. Accuracy looks great. Owner: J. Martin, retail lending.

| | Model alone | With [`model-card-ai-registry`](../skills/model-card-ai-registry/SKILL.md) |
| --- | --- | --- |
| **Verdict** | A six-line entry, ready to paste | Not registered: 9 required items are missing |
| **"Accuracy looks great"** | In the entry, marked as unsupported | Kept off the card: it is not an eval result |
| **What happens next** | A list of what reviewers will likely ask | A table of the 9 items, with who provides each |
| **Judges' score, out of 5** | 3.3 | **4.2** |
| **Full answer** | [read it](answers/model-card-ai-registry-model-alone.md) | [read it](answers/model-card-ai-registry-with-skill.md) |

**The model alone does well:** it warns that "looks great" probably won't pass a review, and lists the right topics.

**The skill adds:** a clear stop, and a list the PM can send out the same day. The price is length: 932 words against 264, many of them fields marked missing.

## How these examples were picked

- **Real answers.** They come from this repo's eval runs, unedited. The requests are eval cases with no client data; requests 1 and 2 are shortened here.
- **The best of three, on both sides.** Each version answered three times; the one shown is the one the judges scored highest.
- **Better than average cases.** They were chosen because all three blind judges saw a clear gain. The [results for all 29 skills](../skill-eval-gains.md) include the small gains and the negative ones.
- **Scores** are the average of three blind judges (GPT-6.1 Sol, Jev 1.14, Claude Opus 5.5). Claude Sonnet 5.5 wrote every answer.
