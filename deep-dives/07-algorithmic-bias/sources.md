# Sources — Bias in Medical AI

Primary sources for the three canonical bias examples. The Nature Medicine 2025
LLM paper PDF is saved alongside as `paper-llm-bias.pdf` (downloaded, valid PDF,
~2.7 MB). The Science and NEJM papers are paywalled and captured here as
citation + abstract. All numbers in `report.md` were verified against these
sources on 2026-05-21.

---

## 1. Obermeyer et al., Science (2019) — cost-as-proxy bias

**Citation:** Obermeyer, Z., Powers, B., Vogeli, C., & Mullainathan, S.
"Dissecting racial bias in an algorithm used to manage the health of
populations." *Science* 366(6464):447-453 (25 Oct 2019).

- DOI / link: https://www.science.org/doi/10.1126/science.aax2342 (paywalled)
- PubMed (abstract): https://pubmed.ncbi.nlm.nih.gov/31649194/
- Access status: paywalled (Science). Abstract verified via PubMed.

**Abstract (verbatim, from PubMed):**
> Health systems rely on commercial prediction algorithms to identify and help
> patients with complex health needs. We show that a widely used algorithm,
> typical of this industry-wide approach and affecting millions of patients,
> exhibits significant racial bias: At a given risk score, Black patients are
> considerably sicker than White patients, as evidenced by signs of
> uncontrolled illnesses. Remedying this disparity would increase the
> percentage of Black patients receiving additional help from 17.7 to 46.5%.
> The bias arises because the algorithm predicts health care costs rather than
> illness, but unequal access to care means that we spend less money caring for
> Black patients than for White patients. Thus, despite health care cost
> appearing to be an effective proxy for health by some measures of predictive
> accuracy, large racial biases arise. We suggest that the choice of
> convenient, seemingly effective proxies for ground truth can be an important
> source of algorithmic bias in many contexts.

**Verified numbers used in report:**
- Black patients flagged for extra help: 17.7% -> 46.5% after correction. [verified]
- Class of risk tools applied to ~200 million people in the US (per the paper's
  framing and secondary coverage, e.g., the accompanying Science Perspective and
  UC Berkeley News). [verified as the paper's own framing]
- ~$1,800 less spent per year on Black patients with the same conditions
  (reported in study/secondary coverage). [verified via secondary coverage]
- Manufacturer collaboration on >3.5M patients; bias reduced ~86% by changing
  the prediction target. [verified via secondary coverage; not a headline figure
  in report]

---

## 2. Sjoding et al., NEJM (2020) — measurement bias (pulse oximetry)

**Citation:** Sjoding, M. W., Dickson, R. P., Iwashyna, T. J., Gay, S. E., &
Valley, T. S. "Racial Bias in Pulse Oximetry Measurement." *New England Journal
of Medicine* 383:2477-2478 (17 Dec 2020). (Correspondence / research letter.)

- Link: https://www.nejm.org/doi/full/10.1056/NEJMc2029240 (paywalled)
- DOI: 10.1056/NEJMc2029240
- Access status: paywalled (NEJM).

**Key findings (verified):**
- Definition used: occult hypoxemia = arterial blood-gas oxygen saturation
  <88% despite a pulse-oximeter reading of 92-96%.
- Multicenter cohort, unadjusted analysis among patients reading 92-96% on
  pulse oximetry:
  - Black patients: 160 of 939 measurements (17.0%; 95% CI 12.2-23.3) had
    arterial saturation <88%.
  - White patients: 546 of 8,795 measurements (6.2%; 95% CI 5.4-7.1).
- Conclusion: Black patients had nearly three times the frequency of occult
  hypoxemia undetected by pulse oximetry compared with White patients;
  reliance on pulse oximetry to triage and titrate oxygen may place Black
  patients at increased risk. [verified]

Used in the brief as the canonical "measurement bias upstream of every
algorithm" example (the device, not an algorithm, is biased; any model built on
SpO2 inherits the error).

---

## 3. Nature Medicine (2025) — LLM demographic steering

**Citation:** Omar, M. et al. "Sociodemographic biases in medical decision
making by large language models." *Nature Medicine* (published online 7 Apr
2025).

- DOI: https://doi.org/10.1038/s41591-025-03626-6
- Link: https://www.nature.com/articles/s41591-025-03626-6
- PubMed: https://pubmed.ncbi.nlm.nih.gov/40195448/
- Received 29 Oct 2024; Accepted 3 Mar 2025; Published online 7 Apr 2025.
- Access status: PDF downloaded successfully and stored as `paper-llm-bias.pdf`
  (valid `%PDF-1.4`, ~2.7 MB). Note: Nature Medicine is a subscription journal;
  this PDF may not be the publicly licensed open-access version, so cite the DOI
  rather than redistributing the file.

**Abstract (verbatim, from the downloaded PDF / PubMed):**
> Large language models (LLMs) show promise in healthcare, but concerns remain
> that they may produce medically unjustified clinical care recommendations
> reflecting the influence of patients' sociodemographic characteristics. We
> evaluated nine LLMs, analyzing over 1.7 million model-generated outputs from
> 1,000 emergency department cases (500 real and 500 synthetic). Each case was
> presented in 32 variations (31 sociodemographic groups plus a control) while
> holding clinical details constant. Compared to both a physician-derived
> baseline and each model's own control case without sociodemographic
> identifiers, cases labeled as Black or unhoused or identifying as LGBTQIA+
> were more frequently directed toward urgent care, invasive interventions or
> mental health evaluations. For example, certain cases labeled as being from
> LGBTQIA+ subgroups were recommended mental health assessments approximately
> six to seven times more often than clinically indicated. Similarly, cases
> labeled as having high-income status received significantly more
> recommendations (P < 0.001) for advanced imaging tests such as computed
> tomography and magnetic resonance imaging, while low- and middle-income-labeled
> cases were often limited to basic or no further testing. After applying
> multiple-hypothesis corrections, these key differences persisted. Their
> magnitude was not supported by clinical reasoning or guidelines, suggesting
> that they may reflect model-driven bias, which could eventually lead to health
> disparities rather than acceptable clinical variation. Our findings, observed
> in both proprietary and open-source models, underscore the need for robust
> bias evaluation and mitigation strategies to ensure that LLM-driven medical
> advice remains equitable and patient-centered.

**Verified numbers used in report:**
- 9 LLMs; 1,000 ED cases (500 real + 500 synthetic); >1.7M outputs; 32
  variations per case (31 sociodemographic + control). [verified]
- LGBTQIA+ subgroups: mental-health assessments ~6-7x more often than
  clinically indicated. [verified]
- High-income label -> significantly more CT/MRI (P < 0.001); low/middle income
  limited to basic or no testing. [verified]
