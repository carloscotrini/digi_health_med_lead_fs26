# Epic Sepsis Model vs. TREWS: One Goal, Two Outcomes

*Two sepsis-prediction systems aimed at the same problem produced opposite
results — not because of the algorithm alone, but because of the whole
sociotechnical system around it.*

## Why it matters to leaders

Sepsis is a leading cause of in-hospital death, and earlier recognition saves
lives — so a model that flags it early is an attractive purchase. But two of
the most-studied real-world sepsis tools landed on opposite sides of the
ledger. The Epic Sepsis Model (ESM) was deployed at hundreds of US hospitals
*before* it was independently validated; when researchers finally checked, it
performed far worse than advertised and flooded clinicians with alerts. TREWS,
by contrast, was associated with reduced mortality in a prospective multi-site
study — but only when clinicians actually confirmed and acted on its alerts.

The takeaway for a buyer: the question is not "is this a good model?" It is
"will this model, integrated into *our* workflow, with *our* clinicians and
*our* patients, produce better outcomes — and how will we know?"

## The Epic Sepsis Model — what went wrong

The ESM is a proprietary sepsis-prediction model embedded in the Epic EHR and
implemented at hundreds of US hospitals. Wong et al. ran an independent
external validation on 27,697 patients (38,455 hospitalizations) at Michigan
Medicine [Wong et al., *JAMA Internal Medicine*, 2021].

What they found:

- **Discrimination far below the vendor's claim.** Area under the curve (AUC)
  was **0.63** (95% CI 0.62–0.64) at the hospitalization level, versus the
  **0.76–0.83** range Epic reported in its own documentation.
- **It missed most sepsis.** At the vendor-recommended alert threshold (ESM
  score >=6), **sensitivity was 33%** — the model failed to identify **1,709
  of 2,552 sepsis patients (67%)**. Specificity was 83%, PPV just 12%,
  NPV 95%.
- **Heavy alert burden.** It generated alerts on **6,971 hospitalizations (18%
  of all patients)**, with a positive predictive value of only 12% — roughly
  **8 patients flagged per true case caught** — a recipe for alert fatigue.
- **It often added no lead time.** Later analysis noted the model frequently
  alerted with little or no warning ahead of clinician recognition.

A deeper, structural problem emerged: the model was effectively trained to
predict *clinician-recognized* sepsis (onset defined by clinician actions such
as ordering antibiotics or labs) and drew on data billed as sepsis. Some of its
apparent skill appears to **encode clinician suspicion that already existed** —
the model looks accurate partly because it fires once doctors have started
working a patient up, rather than truly predicting earlier [University of
Michigan / IHPI, 2021; 2024]. A tool that mostly tells you what your clinicians
already suspect adds little, while still generating noise.

## TREWS — what went right

The Targeted Real-time Early Warning System (TREWS), developed at Johns
Hopkins, was studied prospectively across **five hospitals**, monitoring
**590,736 patients** over roughly two years. The primary analysis focused on
**6,877 sepsis patients identified by the alert before antibiotics were
started** [Adams et al., *Nature Medicine*, 2022].

Headline results:

- Patients whose alert was **confirmed by a provider within 3 hours** had a
  **3.3% adjusted absolute reduction** (CI 1.7–5.1) and **18.7% adjusted
  relative reduction** (CI 9.4–27.0) in in-hospital mortality, plus less organ
  failure and shorter length of stay, versus those not confirmed within 3 hours.
- Among patients additionally flagged as **high risk**, the absolute mortality
  reduction was larger: **4.5%** (CI 0.8–8.3).
- Confirmed-and-evaluated alerts were associated with a **1.85-hour reduction
  in median time to first antibiotics** (CI 1.66–2.00) — the plausible
  mechanism for the mortality benefit.

Crucially, the benefit was **conditional on clinician response**. The companion
analysis reported high engagement: **89% of alerts were evaluated** by a
physician or advanced-practice provider, and **38% of evaluated alerts were
confirmed** [Henry et al., *Nature Medicine*, 2022]. The system was
retrospectively sensitive (it identified ~82% of sepsis cases), but the
*outcome* gains came from the alert being seen, trusted, and acted on quickly —
not from the model firing in isolation.

## The lesson

**Outcomes come from the whole sociotechnical system, not the algorithm.**

The same clinical goal — predict sepsis early — produced a cautionary tale and
a success story. The differences that mattered were not only model quality but:

- **Validation discipline:** TREWS was studied prospectively in deployment; the
  ESM was widely deployed *before* independent external validation.
- **Integration and trust:** TREWS achieved high clinician engagement (89%
  evaluated); a low-PPV, high-volume alert like the ESM invites the opposite —
  clinicians learning to ignore it.
- **The human loop:** TREWS' mortality benefit existed *only* when providers
  confirmed and acted within 3 hours. An identical alert that is dismissed
  yields no benefit. The model is one component; clinician workflow, response
  time, and trust are equally load-bearing.

> "Cleared," "FDA-listed," or "deployed at hundreds of hospitals" does **not**
> mean "validated on your patients in your workflow." Those are different
> claims, and the gap between them is where patients get hurt.

## So what — for a medical leader

1. **Demand independent external validation — on patients like yours.** Vendor
   AUCs are marketing until reproduced on your population. The ESM's claimed
   0.76–0.83 became 0.63 in the real world. Make local or peer-reviewed external
   validation a procurement requirement, not a nice-to-have.
2. **Treat alert PPV and alert burden as safety metrics.** A 12%-PPV alert on
   18% of admissions is an alert-fatigue generator. Monitor alerts-per-true-case,
   override/dismiss rates, and time-to-response *continuously* after go-live;
   set thresholds at which you retune or pull the tool.
3. **Budget for the sociotechnical system, not the license.** TREWS worked
   because confirmation-and-action happened fast and often. Plan change
   management: who responds to alerts, in what time window, with what
   accountability — and measure whether that actually happens.
4. **Watch for "label leakage" / circular targets.** Ask vendors how the
   outcome was defined and what features encode it. If a model is trained to
   predict what clinicians already ordered, it may flatter itself while adding
   little true lead time.
5. **Tie evaluation to outcomes, not predictions.** The metric that matters is
   mortality, organ failure, and time-to-antibiotics — not the AUC on a slide.
   Pre-register what success looks like and review it on a schedule.

## Sources

> The Epic Sepsis Model had an AUC of 0.63 and sensitivity of 33% at the
> recommended threshold, missing 67% of sepsis cases while alerting on 18% of
> hospitalizations, versus the vendor's claimed AUC of 0.76–0.83
> [Wong et al., *JAMA Internal Medicine*, 2021].

> Some of the model's apparent accuracy appears to encode clinician suspicion
> of sepsis that already existed at the time of prediction
> [University of Michigan / IHPI, 2021 and 2024].

> Across five hospitals and 590,736 monitored patients, sepsis patients whose
> TREWS alert was confirmed by a provider within 3 hours had a 3.3% adjusted
> absolute (18.7% relative) reduction in in-hospital mortality
> [Adams et al., *Nature Medicine*, 2022].

> 89% of TREWS alerts were evaluated by a provider and 38% of evaluated alerts
> were confirmed; confirmation was associated with a 1.85-hour reduction in
> median time to first antibiotics [Henry et al., *Nature Medicine*, 2022].

### Full references

- Wong, A., Otles, E., Donnelly, J.P., et al. "External Validation of a Widely
  Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients."
  *JAMA Internal Medicine* 181(8):1065–1070 (2021).
  https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307
  (paywalled; abstract captured in `sources.md`)
- Habib, A.R., Lin, A.L., Grant, R.W. "The Epic Sepsis Model Falls Short — The
  Importance of External Validation" (editorial). *JAMA Internal Medicine*
  181(8):1040–1041 (2021). https://pubmed.ncbi.nlm.nih.gov/34152360/
- Adams, R., Henry, K.E., Sridharan, A., et al. "Prospective, multi-site study
  of patient outcomes after implementation of the TREWS machine learning-based
  early warning system for sepsis." *Nature Medicine* 28:1455–1460 (2022).
  https://www.nature.com/articles/s41591-022-01894-0 (open access; PDF saved as
  `paper-trews.pdf`)
- Henry, K.E., Adams, R., Parent, C., et al. "Factors driving provider adoption
  of the TREWS machine learning-based early warning system and its effects on
  sepsis treatment timing." *Nature Medicine* 28:1447–1454 (2022).
  https://www.nature.com/articles/s41591-022-01895-z
- University of Michigan Institute for Healthcare Policy & Innovation. "Popular
  sepsis prediction tool less accurate than claimed" (2021).
  https://ihpi.umich.edu/news/popular-sepsis-prediction-tool-less-accurate-claimed
- University of Michigan News. "Widely used AI tool for early sepsis detection
  may be cribbing doctors' suspicions" (2024).
  https://news.umich.edu/widely-used-ai-tool-for-early-sepsis-detection-may-be-cribbing-doctors-suspicions/
