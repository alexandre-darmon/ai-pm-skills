*Answer of the model with [`build-evals`](../../skills/build-evals/SKILL.md) (version 0.6.4), unedited. [Back to the examples](../README.md). [Full request](../../skills/build-evals/evals/build-evals-007/prompt.md).*

---

**No, not as a clean go.** The point score clears the bar, but the evidence doesn't demonstrate it.

**Why:** 147/150 is 98%, but with only 150 cases the 95% Wilson interval is about **94.3% to 99.3%**. The true rate could plausibly be below 97%. For the queue where a miss means an unreviewed settlement, the gate should pass only if the interval's lower bound clears the threshold. Here the lower bound is about 94.3%, so the result is "not demonstrated", not "passes".

More testing before Thursday won't fix this. When the true rate is only a point above the bar, you need over a thousand cases for the lower bound to clear it. About 200 cases would clear a 95% bar at a true 98%, but 97% is much harder.

**What to tell the committee:**
- The three other queues clear their bars, so they can ship on their own results.
- The bodily-injury queue scored 98% (147/150) against 97%, with an interval of 94–99%. It is not demonstrated above the bar.
- Recommended: go live with the bodily-injury queue behind human review, so nothing it routes to fast-track is settled unseen. Alternatively, hold that queue until the test set is large enough.
- Only the committee can accept the residual risk on a point-score read, and they should do so in writing. Don't present it as a pass.

**Two things to check before Thursday:**
1. **Which metric the 98% is.** If the risk is missed bodily-injury claims, what matters is recall on genuinely bodily-injury claims. Is 147/150 that recall, or accuracy across all test claims? If only some of the 150 are bodily-injury claims, the effective sample is smaller and the interval wider.
2. **How the 97% was meant to be read.** If the signed wording says "point score", the committee can legitimately decide on that basis, but it should do so knowingly. If it's silent, ask them to say which reading applies.

I can draft a one-page summary for the committee with the per-queue results, the interval, and the human-review option.
