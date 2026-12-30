*Answer of the model with [`ai-feasibility-spike`](../../skills/ai-feasibility-spike/SKILL.md) (version 0.2.3), unedited. [Back to the examples](../README.md). [Full request](../../skills/ai-feasibility-spike/evals/ai-feasibility-spike-005/prompt.md).*

---

I'd hold off telling the CFO "go to the PRD". Your own ceiling gives a reshape. Here is a summary you can send as it stands.

---

**To: CFO. Subject: Invoice coding spike, result after day 3 of 5**

**Recommendation: reshape and re-test. Don't go to the PRD yet.**

**Question.** Can an AI agent propose the GL account and cost centre for supplier invoices at no more than 0.25 EUR per correct answer? The accountants cost 0.90 EUR per invoice.

**Results (50 anonymised invoices)**
- **Accuracy:** 41 of 50 correct (82%). With only 50 cases, the plausible range for the true rate is about 69% to 91%.
- **Cost:** the API bill was 31 EUR. That is 0.62 EUR per invoice, but the cost per *correct* invoice is 31 ÷ 41 = **0.76 EUR**. That is 3 times our 0.25 ceiling.
- **Rework:** the 9 wrong answers still need an accountant, at about 0.90 EUR each. The all-in cost is roughly (31 + 9 × 0.90) ÷ 50 = **0.78 EUR per invoice**. That is only about 13% below today's 0.90 EUR, and it assumes the accountants can find the errors without reviewing every invoice.

**What this does and doesn't show**
- The model can do the task: 82% on a first attempt is a real signal.
- The cost is the problem. The agent makes about 14 tool calls per invoice. A fixed pipeline would do the vendor and PO lookups in code and use the model only for the judgment. I haven't tried that yet, and it is the obvious way to cut cost.
- Future price drops are a hypothesis, not a measured result. At 0.76 EUR we would need a 3x reduction just to reach the ceiling.
- 41 of 50 is a spike number. It is not the system's accuracy and not release evidence.

**Proposal**
1. A second spike, with its own signed time box and cost ceiling: lookups done in code and one model call per invoice (fewer than 14 calls), on the same production model.
2. Before it runs, we fix and sign a target and a stop line for each invoice class, plus the kill date. The accuracy target for account versus cost centre should be set separately. I'd also include a 15 to 25 invoice sample of the classes that cost most when miscoded.
3. If the cost per correct answer comes in at or below 0.25 EUR with the classes we can't drop at or above their targets, we write the PRD. If not, we stop with what we learned.

---

**Gaps to close before you send it**
- **Bar per class.** I don't see a written accuracy target or stop line, and no split by class (account versus cost centre, or by invoice type). Without them, 82% can't be judged either way. Sign them before the next run, not after.
- **Tool authorisation.** Is the Claude API account registered and approved by IT risk and procurement, and has the DPO been asked about the vendor data? Anonymised cases are fine for a spike. Production data or credentials are not.
- **Outbound access.** Please confirm the agent's tools are read-only, with no write-back to the ledger and no outbound calls. It reads untrusted invoice text and touches vendor data, so an outbound channel would be a risk.
- **Hours.** Add the actual hours from your logs for the three days, not an estimate.

If you can share the per-class split of the 9 errors, I can sharpen the second spike's design and case sizing.
