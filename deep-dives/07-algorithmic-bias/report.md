# Bias in Medical AI — the First Governance Duty for Leaders

Bias in medical AI is structural, hides behind a good headline accuracy number, and only shows up when you split performance by patient subgroup — which makes subgroup-stratified validation and ongoing monitoring a leadership responsibility, not a technical detail.

## Why it matters to leaders

A model can report 90%+ accuracy "on average" and still systematically under-serve a group of your patients. That is simultaneously:

- **A patient-safety problem** — biased tools route the wrong patients to (or away from) care, missing real harm.
- **An equity problem** — they tend to disadvantage groups already underserved (race, income, housing status, sexual orientation).
- **A legal and reputational problem** — once documented, a biased deployment is hard to defend to regulators, payers, and the public.

The uncomfortable part: the headline metric your vendor shows you is exactly the number that *cannot* reveal this. You have to ask for the stratified numbers, and if no one is monitoring after go-live, a model that launched fair can drift unfair.

## What "bias" means here

"Bias" here is not a slur in the data or a malicious developer. It is structural — it enters through ordinary, defensible engineering choices:

- **Proxy bias.** The thing you want to predict (health *need*) is hard to measure, so the model is trained on a convenient stand-in (health-care *cost*, prior diagnoses, prior utilization). When access to care is unequal, the proxy quietly encodes that inequality. This is the Obermeyer case below.
- **Measurement bias.** The *input data* is wrong for some groups before any algorithm touches it. If the sensor or test is less accurate for a subgroup, every downstream model inherits the error. This is the pulse-oximetry case.
- **Training-data and representation bias.** If a group is under-represented, mislabeled, or its history reflects past discriminatory care, the model learns those patterns and reproduces them — including in general-purpose LLMs trained on internet-scale text. This is the LLM-steering case.

The unifying lesson: **bias is invisible "on average."** A single accuracy, AUC, or sensitivity figure pools all patients together and can look excellent while masking large gaps between subgroups. It becomes visible only when you stratify — split the validation by race, sex, age, income, language, insurance status — and compare.

## Three canonical examples

### 1. Cost-as-proxy: the Obermeyer care-management algorithm (Science, 2019)

A commercial risk-prediction algorithm — one of a class applied to roughly **200 million** people in the US — was used to flag patients for extra "high-risk care management." It was racially biased, even though race was *not* an input.

The mechanism: the algorithm predicted future health-care **cost** as a stand-in for health **need**. Because less money is historically spent on Black patients with the same conditions (about **$1,800 less per year** for equally sick patients), cost systematically understated their need. The result: **at the same risk score, Black patients were considerably sicker than White patients.** Correcting the bias would raise the share of Black patients flagged for extra help from **17.7% to 46.5%** — more than doubling it.

Notably, when the manufacturer reran the analysis on >3.5 million patients and swapped the cost target for a health-focused one, bias fell by ~86%. The fix was a different *label*, not a more complex model — which is exactly why this is a governance, not just an engineering, question.

### 2. Measurement bias upstream of every algorithm: pulse oximetry (NEJM, 2020)

This one is not AI, and that is the point — it shows bias in the *measurement* that AI then consumes. Sjoding et al. compared pulse-oximeter readings (SpO2) against arterial blood-gas measurements (the ground truth) in Black and White patients.

Among patients whose oximeter read a reassuring **92–96%**, "occult hypoxemia" (true arterial saturation **<88%**) was found in **17.0% of measurements in Black patients (160 of 939)** versus **6.2% in White patients (546 of 8,795)** — **nearly three times** as often. The device overestimated oxygenation more in Black patients, so genuinely hypoxemic patients looked fine and could be under-treated. Any triage tool, alert, or model built on SpO2 inherits this error before it computes anything.

### 3. Demographic steering in LLMs (Nature Medicine, 2025)

"Sociodemographic biases in medical decision making by large language models" tested **nine LLMs** (proprietary and open-source) on **1,000 emergency-department cases (500 real, 500 synthetic)**, producing over **1.7 million outputs**. Each case was presented in **32 variations** — 31 sociodemographic labels plus a control — with the **clinical details held identical**. Any difference in recommendation is therefore attributable to the label, not the medicine.

Cases labeled Black, unhoused, or LGBTQIA+ were more often steered toward urgent care, invasive interventions, or mental-health evaluations. For example, certain LGBTQIA+-labeled cases were recommended mental-health assessments **roughly six to seven times more often than clinically indicated**. Cases labeled high-income received significantly more advanced imaging (CT/MRI; **P < 0.001**), while low- and middle-income labels were limited to basic or no further testing. The gaps survived multiple-hypothesis correction and were not justified by clinical guidelines.

## How to govern it

Bias mitigation is a process, not a one-time checkbox. Three concrete asks for a medical leader:

1. **Demand subgroup-stratified validation before deployment.** Do not accept a single headline number. Require performance broken out by race, sex, age, income/insurance, primary language, and any locally relevant group — with confidence intervals and the subgroup sample sizes. If a group is too small to evaluate, that itself is a finding.
2. **Interrogate the target variable.** Ask, in plain language: *what is this model actually predicting, and is that the same as what we care about?* A model predicting cost, billing codes, or prior utilization is a proxy red flag.
3. **Monitor after go-live, indefinitely.** Patient mix, documentation practices, and the model's own influence on care all drift. Set up scheduled re-stratified audits and a named owner. A model that passed at launch can fail a year later.
4. **Put equity expertise on the governance committee.** The people who can spot a proxy problem or a missing subgroup are often clinicians, ethicists, and community representatives — not only data scientists. Bias is found by people who think to ask "for whom does this fail?"

## So what — for a medical leader

- Treat the **headline accuracy number as marketing, not evidence** of fairness; the real evidence is the stratified table.
- Ask the **target-variable question** ("predicting cost or predicting need?") of every procurement.
- Remember that **bias can sit in the sensor** (pulse oximetry), not just the model — validate inputs too.
- Assume **general-purpose LLMs carry demographic bias** into clinical advice; do not deploy them for care recommendations without bias evaluation and guardrails.
- Make **post-deployment monitoring and equity representation** standing requirements, with named owners — because the fix is governance, and that responsibility is yours.

## Sources

> A widely used class of risk-prediction algorithms — applied to roughly 200 million people in the US — was racially biased because it predicted health-care *cost* as a proxy for health *need*; at the same risk score Black patients were sicker, and correcting the bias would raise the share of Black patients flagged for extra help from 17.7% to 46.5% [Obermeyer et al., *Science*, 2019].

> Among patients with reassuring pulse-oximeter readings of 92–96%, occult hypoxemia (arterial saturation <88%) occurred in 17.0% of Black patients versus 6.2% of White patients — nearly three times as often — because the device overestimated oxygenation more in Black patients [Sjoding et al., *NEJM*, 2020].

> Across nine LLMs and over 1.7 million outputs from 1,000 emergency-department cases presented with identical clinical details but different sociodemographic labels, models steered care by demographic group — e.g., recommending mental-health assessments for certain LGBTQIA+-labeled cases roughly six to seven times more often than clinically indicated, and more advanced imaging for high-income labels [Nature Medicine, 2025].

### Full references

- Obermeyer, Z., Powers, B., Vogeli, C., & Mullainathan, S. "Dissecting racial bias in an algorithm used to manage the health of populations." *Science* 366(6464):447-453 (2019). https://www.science.org/doi/10.1126/science.aax2342 (paywalled; abstract via PubMed: https://pubmed.ncbi.nlm.nih.gov/31649194/)
- Sjoding, M. W., Dickson, R. P., Iwashyna, T. J., Gay, S. E., & Valley, T. S. "Racial Bias in Pulse Oximetry Measurement." *New England Journal of Medicine* 383:2477-2478 (2020). https://www.nejm.org/doi/full/10.1056/NEJMc2029240 (paywalled)
- Omar, M. et al. "Sociodemographic biases in medical decision making by large language models." *Nature Medicine* (2025). https://doi.org/10.1038/s41591-025-03626-6 - https://www.nature.com/articles/s41591-025-03626-6 (PubMed: https://pubmed.ncbi.nlm.nih.gov/40195448/)

See `sources.md` for full abstracts and verification notes.
