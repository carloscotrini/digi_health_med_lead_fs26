# Sources — Designing AI interfaces for human–machine teamwork

**PDF download status.** Seven open-access PDFs were retrieved and verified
(first 4 bytes `%PDF`, size > 50 KB):

| File | Source | Status |
|---|---|---|
| `paper-prinster-radiology-2024.pdf` | Europe PMC render (PMC11605106) | OK (~1.6 MB) — anchor study; same paper also held in deep-dive 03 |
| `paper-bansal-chi-2021.pdf` | arXiv 2006.14779 | OK (~3.4 MB) |
| `paper-fogliato-facct-2022.pdf` | arXiv 2205.09696 | OK (~1.8 MB) |
| `paper-bucinca-cscw-2021.pdf` | arXiv 2102.09692 | OK (~1.9 MB) |
| `paper-amershi-chi-2019.pdf` | Microsoft Research camera-ready | OK (~1.4 MB) |
| `paper-gaube-npjdigmed-2021.pdf` | nature.com article PDF | OK (~1.5 MB) |
| `paper-jabbour-jama-2023.pdf` | Europe PMC render (PMC10731487) | OK (~0.7 MB) |

Three items are **paywalled / not retrievable as open-access PDFs**; their
verified citations and abstracts are captured below.

---

## Paywalled — citation + abstract only

### Tschandl P, et al. (2020)
"Human–computer collaboration for skin cancer recognition."
*Nature Medicine* 26:1229–1234 (2020). DOI: 10.1038/s41591-020-0942-0.
Link: https://www.nature.com/articles/s41591-020-0942-0

**Status: paywalled — abstract only.**

**Verified key findings.** A systematic evaluation of human–computer
collaboration for dermatoscopic skin-cancer diagnosis found that good-quality
AI-based support improved clinicians' diagnostic accuracy over either AI alone
or physicians alone, with the least-experienced clinicians gaining the most.
However, the study also showed that *poor* AI predictions could mislead
clinicians and degrade their decisions — i.e., collaboration helps only when the
AI is good. Different representations of AI output were compared (multiclass
probabilities outperformed content-based image retrieval), with utility shown in
simulated second-opinion and telemedicine-triage settings.

### Dvijotham K, et al. (2023) — CoDoC
"Enhancing the reliability and accuracy of AI-enabled diagnosis via
complementarity-driven deferral to clinicians."
*Nature Medicine* 29:1814–1820 (2023). DOI: 10.1038/s41591-023-02437-x.
Link: https://www.nature.com/articles/s41591-023-02437-x
PubMed: https://pubmed.ncbi.nlm.nih.gov/37460754/
(Code: https://github.com/google-deepmind/codoc)

**Status: paywalled — abstract only.**

**Verified key findings.** CoDoC (Complementarity-driven Deferral to Clinical
workflow) learns when to rely on a predictive AI model versus the clinical
workflow, using the AI's own confidence scores, so that the AI handles cases it
is reliably good at and defers the rest to clinicians. In retrospective
evaluation: for breast-cancer screening, compared with a UK double-reading-with-
arbitration program, CoDoC reduced false positives by ~25% at the same
false-negative rate while cutting clinician (second-reader) workload by ~66%;
for tuberculosis triage, it reduced false positives by 5–15% at the same
false-negative rate versus standalone AI or the clinical workflow alone.
*Caveat:* a retrospective demonstration on existing datasets, dependent on
well-calibrated AI confidence — not a prospective deployment trial.

### DECIDE-AI Steering Group (2022)
"Reporting guideline for the early-stage clinical evaluation of decision support
systems driven by artificial intelligence: DECIDE-AI."
*Nature Medicine* 28(5):924–933 (2022). DOI: 10.1038/s41591-022-01772-9.
Link: https://www.nature.com/articles/s41591-022-01772-9

**Status: paywalled — abstract only.**

**Verified key details.** A multi-stakeholder, consensus-based reporting
guideline (developed via a two-round modified Delphi process) for the
*early-stage / developmental and exploratory* clinical evaluation of AI-driven
decision-support systems. It provides an actionable checklist of minimum
reporting items and explicitly covers **human-factors assessment, safety
evaluation, and reporting of errors and malfunctions** — the stage at which an
AI system's real clinical performance, safety, and the human factors of its use
are assessed at small scale before large-scale trials.

---

## Open-access — verified, saved locally

- **Prinster D, Mahmood A, Saria S, Jeudy J, Lin CT, Yi PH, Huang C-M.** "Care to
  Explain? AI Explanation Types Differentially Impact Chest Radiograph Diagnostic
  Performance and Physician Trust in AI." *Radiology* 313(2):e233261 (2024).
  DOI: 10.1148/radiol.233261. https://pmc.ncbi.nlm.nih.gov/articles/PMC11605106/
  — 220 physicians, 8 chest-radiograph cases. Local (saliency) vs global
  (prototype) explanations. Correct AI: local 92.8% vs global 85.3% accuracy;
  incorrect AI: ~23.6% vs ~26.1% (no meaningful difference). Greater rapid
  ("simple") trust in local explanations regardless of correctness, including on
  incorrect advice. **Saved as `paper-prinster-radiology-2024.pdf`.**

- **Jabbour S, Fouhey D, Shepard S, et al.** "Measuring the Impact of AI in the
  Diagnosis of Hospitalized Patients: A Randomized Clinical Vignette Survey
  Study." *JAMA* 330(23):2275–2284 (2023). DOI: 10.1001/jama.2023.22295.
  https://pmc.ncbi.nlm.nih.gov/articles/PMC10731487/
  — Randomized vignette survey of 457 hospitalist physicians/NPs/PAs across 13
  US states diagnosing acute respiratory failure. Accurate AI improved accuracy;
  systematically biased AI reduced it; commonly used image-based (saliency-map)
  explanations did **not** mitigate the harm of the biased model.
  **Saved as `paper-jabbour-jama-2023.pdf`.**

- **Gaube S, Suresh H, Raue M, et al.** "Do as AI say: susceptibility in
  deployment of clinical decision-aids." *npj Digital Medicine* 4:31 (2021).
  DOI: 10.1038/s41746-021-00385-9. https://pmc.ncbi.nlm.nih.gov/articles/PMC7896064/
  — Chest-X-ray advice (all human-generated) labeled as "AI" or "human expert."
  Inaccurate advice degraded accuracy regardless of labeled source; radiologists
  rated AI-labeled advice lower, less-expert physicians did not; lower-expertise
  physicians were markedly more susceptible to inaccurate advice.
  **Saved as `paper-gaube-npjdigmed-2021.pdf`.**

- **Bansal G, Wu T, Zhou J, et al.** "Does the Whole Exceed its Parts? The Effect
  of AI Explanations on Complementary Team Performance." *CHI* (2021).
  DOI: 10.1145/3411764.3445717. arXiv: https://arxiv.org/abs/2006.14779
  — Explanations increased the chance humans accepted the AI recommendation
  regardless of correctness; teams often failed to reach complementary
  performance. **Saved as `paper-bansal-chi-2021.pdf`.**

- **Fogliato R, Chappidi S, Lungren M, et al.** "Who Goes First? Influences of
  Human-AI Workflow on Decision Making in Clinical Imaging." *ACM FAccT* (2022).
  DOI: 10.1145/3531146.3533193. arXiv: https://arxiv.org/abs/2205.09696
  — One-step (AI shown with image) vs two-step (clinician reads first, then AI)
  workflows; measured anchoring, agreement, time, confidence. Experimental basis
  for "read-then-reveal." **Saved as `paper-fogliato-facct-2022.pdf`.**

- **Buçinca Z, Malaya MB, Gajos KZ.** "To Trust or to Think: Cognitive Forcing
  Functions Can Reduce Overreliance on AI in AI-assisted Decision-making."
  *Proc. ACM HCI* 5, CSCW1 (2021). DOI: 10.1145/3449287.
  arXiv: https://arxiv.org/abs/2102.09692
  — Cognitive forcing functions reduced over-reliance on incorrect AI vs simply
  showing explanations, but were more effortful and less liked and helped
  high-need-for-cognition users most. **Saved as `paper-bucinca-cscw-2021.pdf`.**

- **Amershi S, Weld D, Vorvoreanu M, et al.** "Guidelines for Human-AI
  Interaction." *CHI* (2019). DOI: 10.1145/3290605.3300233.
  https://www.microsoft.com/en-us/research/wp-content/uploads/2019/01/Guidelines-for-Human-AI-Interaction-camera-ready.pdf
  — 18 design guidelines for how AI should behave initially, during use, when
  wrong, and over time; validated with 49 practitioners against 20 AI products.
  **Saved as `paper-amershi-chi-2019.pdf`.**

- **U.S. Food and Drug Administration.** "Applying Human Factors and Usability
  Engineering to Medical Devices." Guidance for Industry and FDA Staff (2016).
  https://www.fda.gov/regulatory-information/search-fda-guidance-documents/applying-human-factors-and-usability-engineering-medical-devices
  — Establishes human-factors/usability engineering expectations to minimize
  use-error and harm; the regulatory hook for requiring human-factors validation
  of an AI device's interface. (Web page, not saved as PDF.)
