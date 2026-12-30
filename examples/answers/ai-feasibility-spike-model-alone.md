*Answer of the model alone, unedited. [Back to the examples](../README.md). [Full request](../../skills/ai-feasibility-spike/evals/ai-feasibility-spike-005/prompt.md).*

---

I can't write this as a straight "go". The numbers you have don't support it yet, and the CFO will see why quickly.

**Problems**
- **The cost ceiling was missed.** 0.62 EUR per invoice is 2.5 times the 0.25 EUR you agreed with the CFO. Comparing against the accountants' 0.90 EUR changes the test after the fact. "Prices will drop" is a hope, not a result.
- **The 0.62 EUR isn't comparable to 0.90 EUR.** The agent got 9 of 50 wrong (18%). At 22,000 invoices a month, that's about 3,900 miscoded invoices. Someone has to catch and fix them, and you can't tell which ones are wrong without reviewing all of them. That cost is missing from the agent's side.
- **50 invoices is a small sample.** 41/50 is 82%, but the 95% interval is roughly 69–90%. Your accountants' accuracy on the same 50 is also unknown.
- **Annual cost.** At 0.62 EUR the agent costs about 13.6k EUR a month, against 19.8k EUR for accountants before review. At the 0.25 EUR ceiling it would cost 5.5k EUR a month.

**Draft for the CFO**

> **Subject: Invoice coding agent – five-day time-box result and recommendation**
>
> **Result.** In three days we built a working agent that proposes the GL account and cost centre by reading the invoice and querying the vendor master and PO tables. On 50 anonymised invoices it coded 41 correctly (82%).
>
> **Against our criteria.** The cost ceiling of 0.25 EUR per invoice was **not met**. The run cost 0.62 EUR per invoice, driven by about 14 tool calls each. That is below the manual cost of 0.90 EUR, but it doesn't include the cost of reviewing and correcting the roughly 18% of errors. The time box was met.
>
> **What we don't know yet.** Accuracy of the accountants on the same sample. Which invoice types fail. Whether the agent can flag its own low-confidence cases.
>
> **Recommendation.** Proceed to a **short, conditional phase** before the PRD (about two weeks) with these exit criteria:
> 1. Cost ≤ 0.25 EUR per invoice. Levers: fewer tool calls through pre-fetching vendor and PO data, a cheaper model for easy cases, prompt caching, and rules for the repeat-vendor majority.
> 2. Evaluation on at least 500 invoices, with accountant accuracy as the baseline.
> 3. A confidence score that routes uncertain invoices to accountants, with the net cost per invoice including review.
>
> If these are met, we bring the PRD with a validated business case. If not, we stop having spent a few weeks, not a full build.

If you want, I can also model the break-even in more detail. It would show cost per invoice against accuracy and review rate, using your actual review time.
