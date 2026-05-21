# Sources — Epic Sepsis Model vs. TREWS

## 1. Epic Sepsis Model external validation (PAYWALLED — abstract captured)

**Wong, A., Otles, E., Donnelly, J.P., et al.** "External Validation of a Widely
Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients."
*JAMA Internal Medicine* 181(8):1065–1070 (2021).
Link: https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307
Status: paywalled (full text not downloadable).

**Abstract / key findings (from the published abstract and reporting):**
Retrospective external validation cohort study at Michigan Medicine. 27,697
patients aged >=18, with 38,455 hospitalizations between 6 Dec 2018 and 20 Oct
2019. Sepsis occurred in 2,552 hospitalizations (6.6%). The Epic Sepsis Model
(ESM) is a proprietary model implemented at hundreds of US hospitals.

- AUC: 0.63 (95% CI 0.62–0.64) at the hospitalization level.
- At ESM score >=6: sensitivity 33%, specificity 83%, PPV 12%, NPV 95%.
- The model failed to identify 1,709 of 2,552 patients with sepsis (67%).
- It generated alerts on 6,971 hospitalizations (18% of all patients).
- Epic's own documentation reported an AUC of 0.76–0.83 — substantially higher
  than the externally validated 0.63.
- The authors note substantial alert burden / alert-fatigue potential and that
  the model's training target (sepsis defined by clinician actions / billing)
  raises concerns about what it actually predicts.

**Accompanying editorial (open):** Habib, A.R., Lin, A.L., Grant, R.W. "The Epic
Sepsis Model Falls Short — The Importance of External Validation." *JAMA
Internal Medicine* 181(8):1040–1041 (2021).
https://pubmed.ncbi.nlm.nih.gov/34152360/

**On the training-target / "clinician suspicion" concern:**
- University of Michigan IHPI, "Popular sepsis prediction tool less accurate
  than claimed" (2021):
  https://ihpi.umich.edu/news/popular-sepsis-prediction-tool-less-accurate-claimed
- University of Michigan News, "Widely used AI tool for early sepsis detection
  may be cribbing doctors' suspicions" (2024):
  https://news.umich.edu/widely-used-ai-tool-for-early-sepsis-detection-may-be-cribbing-doctors-suspicions/

## 2. TREWS prospective multi-site study (OPEN ACCESS — PDF saved)

**Adams, R., Henry, K.E., Sridharan, A., et al.** "Prospective, multi-site study
of patient outcomes after implementation of the TREWS machine learning-based
early warning system for sepsis." *Nature Medicine* 28:1455–1460 (2022).
Link: https://www.nature.com/articles/s41591-022-01894-0
DOI: 10.1038/s41591-022-01894-0
Status: open access. Saved locally as `paper-trews.pdf` (verified %PDF, ~5.6 MB).

**Abstract (verbatim from the PDF):**
"Early recognition and treatment of sepsis are linked to improved patient
outcomes. Machine learning-based early warning systems may reduce the time to
recognition, but few systems have undergone clinical evaluation. In this
prospective, multi-site cohort study, we examined the association between
patient outcomes and provider interaction with a deployed sepsis alert system
called the Targeted Real-time Early Warning System (TREWS). During the study,
590,736 patients were monitored by TREWS across five hospitals. We focused our
analysis on 6,877 patients with sepsis who were identified by the alert before
initiation of antibiotic therapy. Adjusting for patient presentation and
severity, patients in this group whose alert was confirmed by a provider within
3 h of the alert had a reduced in-hospital mortality rate (3.3%, confidence
interval (CI) 1.7, 5.1%, adjusted absolute reduction, and 18.7%, CI 9.4, 27.0%,
adjusted relative reduction), organ failure and length of stay compared with
patients whose alert was not confirmed by a provider within 3 h. Improvements in
mortality rate (4.5%, CI 0.8, 8.3%, adjusted absolute reduction) and organ
failure were larger among those patients who were additionally flagged as high
risk. Our findings indicate that early warning systems have the potential to
identify sepsis patients early and improve patient outcomes and that sepsis
patients who would benefit the most from early treatment can be identified and
prioritized at the time of the alert."

## 3. TREWS companion adoption study (open)

**Henry, K.E., Adams, R., Parent, C., et al.** "Factors driving provider
adoption of the TREWS machine learning-based early warning system and its
effects on sepsis treatment timing." *Nature Medicine* 28:1447–1454 (2022).
Link: https://www.nature.com/articles/s41591-022-01895-z

**Key numbers (from reporting):** ~9,805 retrospectively identified sepsis
cases; TREWS identified ~82% of sepsis cases. 89% of all alerts were evaluated
by a physician or advanced-practice provider; 38% of evaluated alerts were
confirmed. Evaluated-and-confirmed alerts were associated with a 1.85-hour
(CI 1.66–2.00) reduction in median time to first antibiotics order.
