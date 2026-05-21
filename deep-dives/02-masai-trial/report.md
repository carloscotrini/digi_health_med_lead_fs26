# The MASAI Trial — AI-Supported Mammography Screening

*Sweden's MASAI is the first — and to date largest — randomized controlled trial
of AI in cancer screening: AI-supported reading detected more cancers, cut
radiologist screen-reading workload by ~44%, and met its primary endpoint of a
non-inferior (in fact lower) interval-cancer rate, with fewer aggressive tumors.*

## Why it matters to leaders

Most "AI beats radiologists" headlines rest on retrospective datasets. MASAI is
different: a **prospective, randomized, population-based trial** with real
patients, real screening workflow, and **clinical endpoints** — including the
endpoint that actually matters for screening, the **interval cancer** (a cancer
that surfaces *between* screening rounds after a "normal" mammogram; these are
more often aggressive and carry worse prognosis). It is the highest tier of
evidence available for imaging AI, and it is the reference point against which
any vendor pitch for screening AI should be judged. It also models the right
question for a leader: not "is the AI accurate?" but "does adding AI to *our*
screening program detect more cancers, miss fewer, avoid more false alarms, and
free up scarce radiologist time — without harming patients?"

## What the trial did

- **Design.** Randomized, controlled, **single-blinded**, non-inferiority,
  population-based screening-accuracy trial. Women were randomized 1:1; they were
  blinded to their group (single-blinded), embedded inside Sweden's routine
  national screening program in the Skane region (southwest Sweden)
  [Lang et al., *Lancet Oncology*, 2023].
- **Population.** **105,934 women** (median age ~53–54) attending routine
  screening were randomized between 12 April 2021 and 7 December 2022;
  after exclusions, **53,043 in the intervention arm and 52,872 in the control
  arm** were analyzed. Registered as ClinicalTrials.gov **NCT04838756**
  [Lang et al., *The Lancet*, 2026].
- **Comparison.**
  - **Control:** standard **double reading** — every mammogram read
    independently by **two radiologists** (the European standard of care), with
    **no AI**.
  - **Intervention:** **AI-supported reading.** The AI (**Transpara, ScreenPoint
    Medical**; v1.7.0 in the safety analysis) scored each exam 1–10 for
    malignancy risk and **triaged** it: low/medium-risk exams (score 1–9) went to
    **single** radiologist reading; the highest-risk exams (score 10) went to
    **double** reading. The AI also provided CAD-style detection marks to assist
    the reader.
- **What's being tested.** Whether AI-supported (mostly single) reading is at
  least as safe as standard double reading while reducing how many reads
  radiologists must perform. The **primary endpoint of the full trial was the
  interval-cancer rate** (pre-specified **20% non-inferiority margin**).

## What it found

The three publications report progressively longer follow-up — keep them
distinct:

**Stage 1 — 2023 *Lancet Oncology* (clinical safety analysis, ~80,000 women):**
- 80,033 women randomized (39,996 intervention / 40,024 control)
  [Lang et al., *Lancet Oncology*, 2023].
- **Cancer detection rate 6.1 per 1,000** (intervention) vs **5.1 per 1,000**
  (control) — i.e. **244 vs 203** screen-detected cancers, **~20% more** with AI,
  judged a safe result above the pre-set safety floor.
- **No meaningful rise in false alarms:** recall rate 2.2% (intervention) vs
  2.0% (control); false-positive rate **1.5% in both** arms.
- **~44% reduction in screen-reading workload:** 46,345 reads (intervention) vs
  83,231 (control) — about **36,886 fewer reads**, freeing radiologist time.
- Conclusion: AI-supported single reading is **safe** to continue the trial.

**Stage 2 — 2024 *Lancet Digital Health* (screening performance, full cohort):**
- Across the full ~106,000-woman cohort, AI-supported reading detected
  **338 cancers vs 262** — a **~29% increase** in cancer detection — at
  **6.4 vs ~5.0 per 1,000**, **without an increase in false positives**
  [Hovda/Lang et al., *Lancet Digital Health*, 2024].
- The added detections were not just harmless findings: **~24% more invasive
  cancers** (270 vs 217) and more in-situ lesions (68 vs 45) were found.
- Workload reduction (~44%) sustained.

**Stage 3 — 2026 *The Lancet* (full results; primary interval-cancer endpoint):**
- **Primary endpoint met.** Interval-cancer rate **1.55 per 1,000**
  (intervention) vs **1.76 per 1,000** (control); **rate/proportion ratio 0.88
  (95% CI 0.65–1.18; p=0.41)** — **non-inferior**, and a **~12% lower** rate
  (numerically fewer interval cancers, not a statistically significant reduction)
  [Lang et al., *The Lancet*, 2026].
- **Higher sensitivity at identical specificity:** sensitivity **80.5%**
  (intervention) vs **73.8%** (control), p=0.031; **specificity 98.5% in both**
  (p=0.88) — i.e. catch more, without more false alarms.
- **Fewer unfavorable cancers in the AI arm:** **16% fewer invasive** interval
  cancers (75 vs 89), **~19–21% fewer large (T2+)** tumors (38 vs 48), and
  **27% fewer aggressive non-luminal-A subtype** cancers (43 vs 59).
- Follow-up: 2 years after each woman's final scheduled screening.

## Limitations & caveats

- **One country, one program, one vendor.** All evidence is from southwest
  Sweden using **Transpara (ScreenPoint)**. Results may not transfer to other
  populations, mammography hardware, prevalence, or AI products — generalization
  is not established. Treat MASAI as proof that *a* well-validated AI helped *one*
  program, not as a blanket endorsement of "screening AI."
- **Comparator is double reading.** The control arm is the **European
  two-radiologist standard**. In the U.S. and many systems where screening is
  **single reading**, the workload math and the comparison are different — do not
  read MASAI's "44% workload cut" as transferable to a single-reading system.
- **Workload != outcomes; not a mortality trial.** MASAI measures detection,
  recall, and interval cancers — strong **surrogate** endpoints — but **not
  breast-cancer mortality**, the ultimate test of screening benefit. Whether
  catching more/earlier cancers translates into fewer deaths (vs. overdiagnosis
  of indolent disease) is not answered here.
- **Interval-cancer result is non-inferiority, not proven superiority.** The 12%
  reduction was numerically favorable but its CI crosses 1.0 (p=0.41); the win is
  "as safe as, plus higher sensitivity and fewer aggressive cancers," not "proven
  to reduce interval cancers."
- **AI as triage + assistant, with radiologists in the loop** — not autonomous.
  The benefit is a human–AI workflow, and depends on reader behavior, AI
  thresholds, and quality assurance that must be reproduced to expect similar
  results.
- **Industry-adjacent attention.** The vendor publicizes the results; the trial
  itself was investigator-led and funded by Swedish public/charity sources, but
  leaders should still seek **independent, local validation.**

## So what — for a medical leader

- **Believe the evidence tier, scope the claim.** MASAI is the best clinical
  evidence that adding a validated AI to a double-reading screening program can
  raise sensitivity and roughly halve reading workload **without** more false
  positives or more interval cancers. That is genuinely strong — and specific to
  this setting and product.
- **If you run double reading, this is a credible case to pilot** AI-assisted
  triage to single reading — primarily as a **workforce/capacity** lever
  (radiologist shortage relief) with a detection upside, governed by local
  validation and monitoring. **If you run single reading, the value proposition
  differs** and MASAI does not directly support it.
- **Demand MASAI-grade evidence from vendors:** prospective, randomized or at
  least prospective real-workflow data on *your-like* population, reporting
  detection, recall/false positives, AND interval cancers — not just AUC.
- **Pilot before scale:** validate the specific product on your scanners and
  patients, define the triage threshold, keep radiologists accountable, and
  monitor for drift and automation bias post-deployment.
- **Set expectations honestly:** the proven wins are workload and screening
  accuracy; **mortality benefit is not yet demonstrated.** Communicate that to
  boards and the public rather than overselling "AI saves lives."

## Sources

> MASAI was a randomized, single-blinded, population-based non-inferiority trial;
> AI-supported single reading matched standard double reading on detection while
> cutting screen-reading workload ~44% [Lang et al., *Lancet Oncology*, 2023].

> AI-supported reading detected ~29% more cancers (338 vs 262) without increasing
> false positives [Hovda/Lang et al., *Lancet Digital Health*, 2024].

> The interval-cancer rate was non-inferior (1.55 vs 1.76 per 1,000; ratio 0.88,
> 95% CI 0.65–1.18), with higher sensitivity (80.5% vs 73.8%) at identical
> specificity (98.5%) and fewer aggressive cancers [Lang et al., *The Lancet*, 2026].

Full references:

- Lang, K. et al. "Artificial intelligence-supported screen reading versus
  standard double reading in the Mammography Screening with Artificial
  Intelligence trial (MASAI): a clinical safety analysis of a randomised,
  controlled, non-inferiority, single-blinded, screening accuracy study."
  *The Lancet Oncology* 24(8):936-944 (2023).
  https://www.thelancet.com/journals/lanonc/article/PIIS1470-2045(23)00298-X/abstract
  (PubMed: https://pubmed.ncbi.nlm.nih.gov/37541274/)
- Lang, K. et al. "Screening performance and characteristics of breast cancer
  detected in the Mammography Screening with Artificial Intelligence trial
  (MASAI): a randomised, controlled, parallel-group, non-inferiority,
  single-blinded, screening accuracy study." *The Lancet Digital Health* (2024).
  https://www.thelancet.com/journals/landig/article/PIIS2589-7500(24)00267-X/fulltext
- Lang, K. et al. "Interval cancer, sensitivity, and specificity comparing
  AI-supported mammography screening with standard double reading without AI in
  the MASAI study: a randomised, controlled, non-inferiority, single-blinded,
  population-based, screening-accuracy trial." *The Lancet* 407(10527):505-514
  (2026). https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(25)02464-X/abstract
  (PubMed: https://pubmed.ncbi.nlm.nih.gov/41620232/)
- Lund University news release, "AI support in breast cancer screening: Fewer
  missed cancer cases" (2026).
  https://www.lunduniversity.lu.se/article/ai-support-breast-cancer-screening-fewer-missed-cancer-cases
- EurekAlert! / The Lancet press release (full results, 2026).
  https://www.eurekalert.org/news-releases/1114399
- EurekAlert! / The Lancet Oncology press release (safety analysis, 2023).
  https://www.eurekalert.org/news-releases/997332
- The ASCO Post, "Interval Cancer Rate With AI-Supported Mammography Screening"
  (Feb 2026).
  https://ascopost.com/news/february-2026/interval-cancer-rate-with-ai-supported-mammography-screening/
- ScreenPoint Medical, "MASAI RCT: 12% reduction in interval cancer rate using
  Transpara" (2026). https://screenpoint-medical.com/insights/final-results-masai-trial

*Note: the three primary Lancet papers are paywalled. Numbers above were verified
against the open-access press releases, PubMed abstracts, and the ASCO Post; the
captured abstracts are in `sources.md`.*
