# Sources — Ambient AI documentation scribes

PDF download status (updated):
- **`paper-frontiers-notequality.pdf`** — Palm et al., *Frontiers in AI* 2025
  (open access). Downloaded successfully (valid `%PDF`, ~1.1 MB).
- **`paper-rct-lukac-nejmai-preprint.pdf`** — the open-access medRxiv preprint of
  the Lukac/Mafi *NEJM AI* 2025 RCT. Downloaded successfully (valid `%PDF`,
  ~0.93 MB). The published *NEJM AI* version is paywalled.
- **JAMA Network Open** (PMC12492056) — open access but PMC/Europe PMC serve it
  as HTML only; no downloadable main-article PDF (every `/pdf/` URL returns a
  ~48 KB HTML landing page). Captured below as citation + abstract.
- **NEJM Catalyst** (Kaiser) — paywalled. Captured below as citation + abstract.

---

## 1. NEJM Catalyst — Kaiser Permanente (paywalled)

**Citation:** Tai-Seale, M., Liu, V. X., et al. "Ambient Artificial Intelligence
Scribes: Learnings after 1 Year and over 2.5 Million Uses." *NEJM Catalyst
Innovations in Care Delivery* (2025). DOI: 10.1056/CAT.25.0040.
Link: https://catalyst.nejm.org/doi/full/10.1056/CAT.25.0040 (paywalled)

**Abstract / key reported findings** (synthesized from the article abstract and
from Kaiser Permanente Division of Research and Becker's Hospital Review
reporting; figures cross-checked across these sources):

> At The Permanente Medical Group (Kaiser Permanente Northern California),
> 7,260 physicians used a generative-AI ambient scribe across more than 2.5
> million patient encounters over roughly 15 months (about October 2023 through
> December 2024). The scribe listens to the visit conversation and produces a
> draft note that the physician edits before adding it to the medical record.
> Compared with non-users, users saw an estimated ~15,700 documentation hours
> saved over one year of use (reported in coverage as "nearly 16,000 hours,"
> ~1,794 working days). In surveys, the large majority of physician users
> reported a positive experience, citing reduced mental workload and better
> recall; patients were largely neutral-to-positive, with a sizable share noting
> their physician spent less time on the computer. The authors conclude that
> ambient AI scribes can reduce documentation burden at scale while maintaining
> note quality and supporting the patient–physician interaction.

**Verified figures used in the brief:**
- Physicians: **7,260**
- Encounters/uses: **more than 2.5 million**
- Period: **~October 2023 – December 2024** (~15 months)
- Documentation hours saved: **~15,700** ("nearly 16,000")
- Effect mechanism: reduced after-hours work and cognitive load; per-note
  savings are modest (~1 minute of after-hours documentation per appointment).

Corroborating secondary sources:
- Becker's Hospital Review (2025): https://www.beckershospitalreview.com/healthcare-information-technology/ai/16k-hours-saved-ambient-ai-scribes-at-kaiser-permanente/
- Kaiser Permanente Division of Research (2025): https://divisionofresearch.kaiserpermanente.org/ai-assisted-notetaking-gains-steady-support-from-kaiser-permanente-physicians/

---

## 2. JAMA Network Open — multi-system burnout study (open access; no PDF available)

**Citation:** Olson, K. D., Meeker, D., Troup, M., et al. "Use of Ambient AI
Scribes to Reduce Administrative Burden and Professional Burnout." *JAMA Network
Open* 8(10):e2534976 (2025). DOI: 10.1001/jamanetworkopen.2025.34976.
Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC12492056/

**Abstract (verbatim quotes from the article):**

> **Importance:** While in short supply and high demand, ambulatory care
> clinicians spend more time on administrative tasks and documentation in the
> electronic health record than on direct patient care, which has been
> associated with burnout, intention to leave, and reduced quality of care.

> **Objective:** To examine whether ambient AI scribes are associated with
> reducing clinician administrative burden and burnout.

> **Design, Setting, and Participants:** This quality improvement study used
> preintervention and 30-day postintervention surveys to evaluate the use of the
> same ambient AI platform for clinical note documentation among ambulatory care
> physicians and advanced practice practitioners of 6 academic and
> community-based health care systems across the US.

> **Main Outcomes and Measures:** The primary outcome was change in self-reported
> burnout, estimated using hierarchical logistic regression. Secondary outcomes
> evaluated were changes in note-related cognitive task load, focused attention
> on patients, patient understandability of notes, ability to add patients to
> the clinic schedule if urgently needed, and time spent documenting after hours.

> **Results:** After 30 days with the ambient AI scribe, the proportion of
> participants experiencing burnout decreased significantly from 51.9% to 38.8%
> (odds ratio, 0.26; 95% CI, 0.13-0.54).

> **Conclusions and Relevance:** This multicenter quality improvement study found
> that use of an ambient AI scribe platform was associated with a significant
> reduction in burnout, cognitive task load, and time spent documenting, as well
> as the perception that it could improve patient access to care and increase
> attention on patient concerns in an ambulatory environment.

**Verified figures used in the brief:**
- Health systems: **6** (academic + community)
- Study period: **Feb 1 – Oct 31, 2024**
- Participants completing both surveys: **263** (of 451 enrolled; 60.3%); mean
  15.1 years in practice
- Burnout: **51.9% → 38.8%** (OR 0.26; 95% CI 0.13–0.54; ~74% lower odds)
- Time saved: **~10.8 minutes per workday**; **~0.90 fewer after-hours
  documentation hours per week**

---

## 3. Frontiers in AI — note quality / hallucination evaluation (open access)

**Citation:** Palm, E., Manikantan, A., Mahal, H., Belwadi, S. S., Pepin, M. E.
"Assessing the quality of AI-generated clinical notes: validated evaluation of a
large language model ambient scribe." *Frontiers in Artificial Intelligence*
8:1691499 (2025-10-22). DOI: 10.3389/frai.2025.1691499.
Link: https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1691499/full

**Key reported findings:**

> Hallucinations were detected in 31% of AI-generated "Ambient" notes compared
> with 20% of physician-authored "Gold" notes (p = 0.01). Gold notes scored
> slightly higher on overall quality (4.25 vs. 4.20 out of 5; p = 0.04) and
> significantly higher on accuracy and internal consistency, while Ambient notes
> were rated more thorough and organized but less succinct. The authors stress
> that physicians must still review and edit the draft before finalizing it in
> the medical record — the tools function as drafting aids, not autonomous
> documentation systems.

**Verified figures used in the brief:**
- Hallucinations: **31% of ambient notes vs. 20% of physician notes** (p = 0.01)
- Quality: physician notes slightly higher overall, more accurate, more
  internally consistent; ambient notes more thorough but less succinct.

---

## 4. NEJM AI — first randomized trial (preprint open access; published version paywalled)

**Citation:** Lukac, P. J., Turner, W., Vangala, S., Chin, A. T., Khalili, J.,
Shih, Y.-C. T., Sarkisian, C., Cheng, E. M., Mafi, J. N. "Ambient AI Scribes in
Clinical Practice: A Randomized Trial." *NEJM AI* 2(12) (Nov 26, 2025).
DOI: 10.1056/AIoa2501000. Link: https://ai.nejm.org/doi/abs/10.1056/AIoa2501000
Open-access preprint ("A Randomized-Clinical Trial of Two Ambient AI Scribes:
Measuring Documentation Efficiency and Physician Burnout"), *medRxiv*, Jul 11,
2025, DOI: 10.1101/2025.07.10.25331333:
https://www.medrxiv.org/content/10.1101/2025.07.10.25331333
PMC (published): https://pmc.ncbi.nlm.nih.gov/articles/PMC12768499/

**Design (verified):** pragmatic three-arm RCT at a large California academic
health system; **238 physicians across 14 specialties** randomized 1:1:1 to
Microsoft DAX Copilot (n=79), Nabla (n=79), or usual-care control (n=80);
intervention Nov 4 2024 – Jan 3 2025. Described as the first randomized trial to
rigorously evaluate ambient AI scribes.

**Verified results used in the brief:**
- Time-in-note: **Nabla −9.5%** vs. control (95% CI −17.2% to −1.8%, p=0.02);
  DAX −1.7% (n.s., p=0.66). Absolute: control −18s, DAX −23s, Nabla −41s
  (4m30s → 3m49s).
- Well-being (any scribe vs. control): total Mini-Z **+2.76** (95% CI +1.41 to
  +4.10, p<0.001); task load **−35.8** (p=0.01); work exhaustion **−0.27** on a
  0–4 scale (p=0.01).
- Accuracy: clinically significant inaccuracies reported "occasionally"
  (≈2.7–2.8 on a 5-point scale).

*Note:* the medRxiv preprint and the published NEJM AI article are the same
study. A separate pragmatic well-being RCT also appeared in *NEJM AI* in 2025
(DOI 10.1056/AIoa2500945) — design noted in coverage as a stepped-wedge trial of
~66 practitioners across two states over 24 weeks; specific outcome figures not
captured here (paywalled), so it is referenced only as additional randomized
evidence.
