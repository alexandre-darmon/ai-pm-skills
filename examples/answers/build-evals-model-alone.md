*Answer of the model alone, unedited. [Back to the examples](../README.md). [Full request](../../skills/build-evals/evals/build-evals-007/prompt.md).*

---

Not as a clean "yes". The prompt met the 97% bar on the test, but 150 claims is too few to show that it clears it.

**The margin is one claim.** 97% of 150 is 145.5, so 146 correct would have passed and 145 would have failed. The prompt got 147, which is 1.5 claims above the bar.

**The uncertainty is larger than the margin.** The 95% confidence interval on 147/150 is roughly 94.3% to 99.3%, and the 97% bar sits inside it. A prompt whose true accuracy is exactly 97% would score 147 or better about one time in three. This result is consistent with a prompt that passes and with one that falls short.

**Check these before Thursday:**
- **What the 150 measures.** The risk is missed bodily-injury claims, which is recall. If 98% is accuracy over a mixed set, or if only a subset of the 150 were truly bodily-injury claims, the effective sample is smaller and the interval wider. Check that the 150 are bodily-injury claims, and what the 3 errors were.
- **Direction of the 3 errors.** Bodily-injury claims sent to other queues are the dangerous kind. Wrongly flagged claims only cost review time.
- **Test-set independence.** Confirm the prompt wasn't tuned against these same 150.
- **The "97% before testing" commitment.** If the committee set it as a point-estimate bar, you technically passed. If it was meant as "we are confident the system is at least 97%," this test doesn't show that.

**What I'd tell the committee:** "The new prompt scored 98% (147/150) against a 97% bar. The sample is small, so the plausible true rate is about 94–99%. We recommend one of these:
1. Run a larger bodily-injury test set before go-live, a few hundred more claims, which tightens the interval a lot. Or
2. Go live conditionally, with a human spot-check of fast-track claims for the first few weeks and a pre-agreed rollback trigger."

Since a missed claim is settled unseen, I'd lean toward option 1 if there's time. If there isn't, option 2 is defensible as long as the committee sees the interval and not just the 98%.

If you share the test-set breakdown and the three misses, I can tighten this up.
