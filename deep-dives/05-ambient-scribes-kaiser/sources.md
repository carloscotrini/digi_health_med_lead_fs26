# Sources — Ambient AI documentation scribes

PDF download status: **no PDF saved.** The JAMA Network Open article is
open access, but PMC (PMC12492056) renders it as HTML only and serves no
downloadable main-article PDF — every `/pdf/` and supplement-`bin/` URL returned
an HTML landing page (~48 KB, no `%PDF` signature) rather than a PDF, including
via Europe PMC mirrors. The NEJM Catalyst article is paywalled. Per the
fallback in the task brief, both are captured here with citation and abstract.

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
