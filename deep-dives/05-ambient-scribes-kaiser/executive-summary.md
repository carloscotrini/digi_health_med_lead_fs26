# Executive Summary — Ambient AI Documentation Scribes

*Workshop handout, "AI for Medical Leaders" (FS26). One page. For clinicians and
healthcare executives.*

---

**Bottom line:** The ambient scribe — software that listens to a visit and drafts
the clinical note for the clinician to edit and sign — is the safest,
highest-confidence AI investment a health system can make in 2026. It targets the
biggest non-clinical drain on physician time, it is already deployed at the scale
of millions of visits, and as of late 2025 it is backed by the first randomized
trial. It is a workflow tool, not a moonshot — and the leadership question has
moved from *"does it work?"* to *"how do we deploy it safely and govern its
errors?"*

## Why it matters

Documentation is the largest non-clinical burden on ambulatory clinicians and a
leading driver of burnout, much of it spilling into after-hours "pajama time"
charting. Ambient scribes attack this directly, and — unlike most medical AI —
they are **low clinical risk**: the output is a *draft note*, not a diagnosis or
treatment decision. The clinician remains the author of record.

## What the evidence now shows

- **Deployed at scale.** At Kaiser Permanente Northern California, **7,260
  physicians** used an ambient scribe across **2.5M+ encounters** in ~15 months,
  with an estimated **~15,700 documentation hours saved** [Tai-Seale, Liu et al.,
  *NEJM Catalyst*, 2025].
- **Less burnout (observational).** A 6-system quality-improvement study found
  clinician burnout fell **51.9% → 38.8%** after 30 days (OR 0.26) [Olson et al.,
  *JAMA Network Open*, 2025].
- **Now randomized-trial evidence (new).** The first rigorous RCT — 238
  physicians across 14 specialties, three arms — found one scribe (Nabla) cut
  per-note documentation time by **9.5%** (≈41 sec/note vs. control), and **both**
  scribes improved burnout, work exhaustion, and task-load scores [Lukac, Mafi
  et al., *NEJM AI*, Nov 2025].

## The catch (govern these)

- **Scribes hallucinate.** Fabricated content appeared in **31% of ambient notes
  vs. 20% of physician notes**, including invented exam findings [Palm et al.,
  *Frontiers in AI*, 2025]; the RCT likewise flagged "occasional" clinically
  significant inaccuracies. **Edit-before-sign is the safety control — and must be
  audited, not assumed.**
- **Per-note speedups are modest.** The real, honest benefit is reclaimed
  *after-hours* time and lower cognitive load — not a visibly faster clinic.
  Over-promising speed erodes clinician trust.
- **Consent and data use** for recording the visit are prerequisites, not
  afterthoughts.

## Recommendation for leaders

1. **Adopt** — this is the strongest evidence-to-risk ratio of any AI category in
   this workshop.
2. **Pilot against the right metrics:** after-hours documentation time, burnout,
   and cognitive load — not raw visit length.
3. **Make edit-before-sign non-negotiable and audit it;** spot-check signed notes
   for fabricated findings. Treat the scribe as a junior drafter, not a source of
   truth.
4. **Set expectations honestly:** sell reclaimed evenings and reduced strain.

## A note on the evidence (and why it looks "recent, not deep")

This is a young evidence base *by necessity*, not by neglect. Ambient scribes
only scaled in 2023–2024; rigorous clinical evidence takes 1–3 years to design,
run, and publish. So 2025 is precisely when the good evidence began to land — and
the field has moved from pilots (2023) → million-use deployments (2024) → the
first RCT (late 2025). Expect the evidence to keep maturing, and note the
structural caveat that applies to all medical AI: by the time a trial publishes,
the product has already been updated many times, so you will rarely have
drug-style evidence on the *exact* version you deploy. Govern the lifecycle, not
a one-time approval.

---

### Sources
- Tai-Seale, Liu et al. "Ambient AI Scribes: Learnings after 1 Year and over 2.5
  Million Uses." *NEJM Catalyst* (2025). https://catalyst.nejm.org/doi/full/10.1056/CAT.25.0040
- Olson et al. "Use of Ambient AI Scribes to Reduce Administrative Burden and
  Professional Burnout." *JAMA Network Open* 8(10):e2534976 (2025).
  https://pmc.ncbi.nlm.nih.gov/articles/PMC12492056/
- Lukac, Mafi et al. "Ambient AI Scribes in Clinical Practice: A Randomized
  Trial." *NEJM AI* (Nov 26, 2025). https://ai.nejm.org/doi/abs/10.1056/AIoa2501000
  (preprint: https://www.medrxiv.org/content/10.1101/2025.07.10.25331333)
- Palm et al. "Assessing the quality of AI-generated clinical notes." *Frontiers
  in Artificial Intelligence* 8:1691499 (2025). https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1691499/full
