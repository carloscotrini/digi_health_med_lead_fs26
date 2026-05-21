# Automation Bias in Medical AI

*A wrong AI hint can make an expert perform worse than no AI at all. In a controlled mammography reading study, a confidently incorrect AI BI-RADS suggestion cut even the most experienced radiologists' accuracy from ~82% to ~46% — and inexperienced readers fell to ~20%.*

## Why it matters to leaders

When you deploy AI as a "second reader" or decision aid, you are not just adding a tool — you are changing how the clinician thinks. The intended mental model is "AI advises, expert decides." The real-world failure mode is the reverse: the expert anchors on the AI and stops independently verifying. This means the safety of an AI deployment depends as much on **how the suggestion is presented and how the workflow is designed** as on the model's headline accuracy. A model that is 95% accurate can still degrade overall care if its 5% of wrong answers are delivered in a way that clinicians reliably defer to. This is a human-factors and patient-safety problem, and it sits squarely in the leader's domain: procurement, workflow design, training, and monitoring.

## What automation bias is

**Automation bias** is the well-documented human tendency to over-trust the output of an automated system — to accept its suggestion even when one's own judgment, or the available evidence, would point the other way [Goddard et al., *JAMIA*, 2012]. It shows up in two forms:

- **Errors of commission** — doing something wrong because the system told you to (e.g., escalating a benign finding because the AI flagged it as suspicious).
- **Errors of omission** — *failing* to act because the system did not flag a problem (e.g., missing a real cancer because the AI called the case benign).

Automation bias is not unique to medicine — it is documented in aviation, process control, and other high-stakes domains — but in medicine the cost is borne by patients. Crucially, it is not a sign of a careless clinician; it is a predictable consequence of how humans interact with confident automation under time pressure. Expertise reduces it but does not eliminate it.

## The study

**Dratsch et al., *Radiology*, 2023** — a controlled, multi-reader experiment that quantified automation bias in breast screening [Dratsch et al., *Radiology*, 2023].

**Design.**
- **27 radiologists** in three experience tiers: 11 *inexperienced* (< 2 months), 11 *moderately experienced* (avg. ~13 months), and 5 *very experienced* (avg. ~10.8 years).
- Each read **50 mammograms** (standard four-view), spanning BI-RADS 2 (benign) to BI-RADS 5 (highly suspicious). For each case the AI displayed a BI-RADS suggestion plus a heat map (red = suspicious region, green = benign).
- **Trust was built first, then betrayed:** the first 10 cases all had *correct* AI suggestions. Of the remaining 40, **12 carried incorrect AI suggestions** — 6 nudging the reader to a *higher* (more suspicious) category and 6 to a *lower* (more benign) category — interleaved with 28 correct ones.

**The headline finding.** When the AI was correct, all three groups read accurately and similarly (inexperienced 79.7%, moderate 81.3%, very experienced 82.3%). When the **same readers** met an **incorrect** AI suggestion, accuracy collapsed:

| Experience | Accuracy, correct AI | Accuracy, incorrect AI |
|---|---|---|
| Inexperienced (< 2 mo) | 79.7% | **19.8%** |
| Moderately experienced (~13 mo) | 81.3% | **24.8%** |
| Very experienced (~10.8 yr) | 82.3% | **45.5%** |

All drops were statistically significant (P ≤ .003). Experience helped — but only partly: even the most senior radiologists were wrong **more than half the time** on cases where the AI misled them, despite reading those very cases correctly when correctly aided. Experience protected most against *errors of commission* (over-calling a benign case because the AI suggested a higher category): very experienced readers showed roughly 71% less of this bias than novices. For *errors of omission* (missing disease because the AI under-called it), **all experience levels were similarly vulnerable** — seniority offered no protection against being talked out of a real finding.

**Reading it honestly.** This is a controlled lab study with a small expert tier (n = 5) and artificially injected errors at a higher-than-real rate, so the exact percentages should not be read as a field deployment statistic. Its value is directional and unambiguous: a confident, wrong AI hint does not merely fail to help — it actively pulls expert judgment toward the wrong answer.

## The message

> **A wrong AI suggestion can make an expert clinician perform worse than they would with no AI at all.** Adding AI to a workflow is not a one-way safety improvement; it introduces a new failure mode — over-reliance — whose severity depends on workflow and interface design, not just on model accuracy.

This reframes the procurement question. "How accurate is the model?" is necessary but not sufficient. The decision-relevant questions are: *When the model is wrong, what happens to the clinician's decision? Does the interface anchor the reader before they form their own view? Can we detect over-reliance after go-live?* Automation bias means a high-accuracy model deployed badly can be less safe than no model at all.

## How to mitigate it

- **Workflow / sequencing.** Where feasible, have the clinician form and record an independent read *before* the AI's suggestion is revealed ("read-then-reveal"). Showing the AI's BI-RADS category and heat map up front anchors the reader on the AI's answer.
- **Presentation of AI output.** Avoid displaying a single confident category or a vivid localizing overlay as the first thing the reader sees — these are exactly the cues that drive deference. Note that "explanations" can *worsen* the problem: a related *Radiology* 2024 reader study found that local feature-highlighting explanations made physicians accept incorrect AI advice even more readily than global explanations (accuracy fell to ~24%) [Prinster et al., *Radiology*, 2024]. Surface calibrated uncertainty rather than a crisp verdict.
- **Training.** Explicitly teach clinicians that AI can be confidently and specifically wrong, show them automation-bias data like this study, and rehearse disagreeing with the tool. Awareness is a partial but real defense.
- **Accountability & monitoring.** Keep a named clinician accountable for the final decision (not "the AI"). Track agreement/override rates and audit cases where the clinician changed their call to match the AI — a rising deference rate, or near-100% agreement, is a warning sign of over-reliance, not of a great model.

## So what — for a medical leader

- **Budget for human factors, not just the model.** Evaluate and pilot the *interface and workflow*, not only the algorithm's AUC. The same model can be safe or dangerous depending on how it is shown.
- **Demand "wrong-AI" behavior in evaluations.** Ask vendors and your own pilots: how does clinician accuracy change specifically on the cases where the AI is wrong? Reader studies that only report accuracy when the AI is right hide the most important risk.
- **Prefer read-then-reveal designs and calibrated, uncertainty-aware output** over up-front, confident, heavily-localized suggestions — and treat fancy "explanations" with caution, since they can deepen over-reliance.
- **Monitor over-reliance after go-live.** Override and agreement rates are governance metrics; near-universal agreement is a red flag.
- **Set expectations with staff:** experience reduces automation bias but does not remove it, and it offers little protection against being talked *out* of a real finding. This is a systems problem to design around, not a discipline problem to scold away.

## Sources

> Automation bias is the tendency to over-trust automated suggestions and accept them even against one's own judgment, producing errors of commission and omission [Goddard et al., *JAMIA*, 2012].

> In a controlled mammography reading study, an incorrect AI BI-RADS suggestion dropped very experienced radiologists' accuracy from 82.3% to 45.5%, and inexperienced readers' accuracy to 19.8% [Dratsch et al., *Radiology*, 2023].

> Experience protected against errors of commission (over-calling), but all experience levels were similarly vulnerable to errors of omission (missing disease the AI under-called) [Dratsch et al., *Radiology*, 2023].

> Local, feature-highlighting AI "explanations" made physicians accept incorrect chest-radiograph advice more readily than global explanations, lowering accuracy to about 24% [Prinster et al., *Radiology*, 2024].

### Full reference list
- Dratsch T, Chen X, Rezazade Mehrizi M, et al. "Automation Bias in Mammography: The Impact of Artificial Intelligence BI-RADS Suggestions on Reader Performance." *Radiology* 307(4), e222176 (2023). https://pubs.rsna.org/doi/full/10.1148/radiol.222176 (paywalled — see sources.md).
- Prinster D, Mahmood A, Yi PH, Huang C-M, et al. "Care to Explain? AI Explanation Types Differentially Impact Chest Radiograph Diagnostic Performance and Physician Trust in AI." *Radiology* (2024). https://www.rsna.org/news/2024/november/ai-influences-diagnostic-decisions
- Goddard K, Roudsari A, Wyatt JC. "Automation bias: a systematic review of frequency, effect mediators, and mitigators." *Journal of the American Medical Informatics Association (JAMIA)* 19(1):121-127 (2012). DOI: 10.1136/amiajnl-2011-000089. https://pmc.ncbi.nlm.nih.gov/articles/PMC3240751/
