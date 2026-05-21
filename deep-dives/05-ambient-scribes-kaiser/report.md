# Ambient AI Documentation Scribes — the quiet near-term payoff

**One line:** Of all AI in medicine, the ambient scribe — software that listens
to a visit and drafts the note — is the surest near-term win: real, measured,
already deployed at scale, and aimed squarely at the burden clinicians hate most.

---

## Why it matters to leaders

Documentation is the single largest non-clinical drain on your physicians' time
and a leading driver of burnout. Ambulatory clinicians routinely spend more time
in the electronic health record (EHR) than in direct patient care, much of it
spilling into evenings — the so-called "pajama time" of charting after the
family is asleep [Olson et al., *JAMA Network Open*, 2025].

Ambient scribes attack this directly. Unlike most medical AI, they:

- **Are low clinical risk.** The output is a *draft note*, not a diagnosis or
  treatment decision. The clinician reviews and signs.
- **Have measurable ROI.** Time saved, after-hours work reduced, and burnout
  scores are all quantifiable — and have been quantified at scale.
- **Are already mature.** Kaiser Permanente alone logged 2.5M+ uses in ~15
  months across 7,260 physicians [Tai-Seale, Liu et al., *NEJM Catalyst*, 2025].

This is not a moonshot. It is a workflow tool with the strongest near-term
evidence base of any AI category in this workshop. The leadership question is no
longer "does it work?" but "how do we deploy it safely and govern its errors?"

---

## What an ambient scribe is and how it works

An ambient scribe is software that quietly captures the spoken patient–clinician
conversation and turns it into a structured clinical note. The pipeline:

1. **Ambient listening.** With patient consent, a microphone (phone app or room
   device) records the visit. "Ambient" means no one dictates *to* it — it
   listens to the natural conversation in the background.
2. **Speech-to-text.** An automatic speech-recognition model transcribes the
   audio, distinguishing speakers (clinician vs. patient).
3. **LLM-generated structured note.** A large language model (LLM) summarizes
   the transcript into the familiar clinical format — History of Present
   Illness, Assessment, Plan, etc. — discarding small talk and organizing the
   medically relevant content.
4. **Clinician edit-before-sign (mandatory).** The clinician reviews the draft,
   corrects errors and omissions, and signs it into the record. **The draft is
   never the final note on its own.** This human step is the core safety
   control, not an optional nicety.

The value is *time-shifting and burden reduction*: the note is largely written
by the time the visit ends, instead of after hours.

---

## The Kaiser Permanente experience

The strongest real-world deployment data come from The Permanente Medical Group
(Kaiser Permanente Northern California), reported in NEJM Catalyst after one
year of use.

- **Scale:** **7,260 physicians** used the ambient AI scribe across **more than
  2.5 million patient encounters**, over roughly **October 2023 – December 2024**
  (~15 months) [Tai-Seale, Liu et al., *NEJM Catalyst*, 2025].
- **Time saved:** an estimated **~15,700 documentation hours** for users vs.
  non-users over one year of use — widely reported as "nearly 16,000 hours,"
  equivalent to roughly 1,794 working days [Becker's Hospital Review, 2025;
  Kaiser Permanente Division of Research, 2025].
- **Per-note effect is modest.** The headline figure is an *aggregate* of small
  per-encounter savings (on the order of ~1 minute of after-hours documentation
  per appointment). The real story is **fewer after-hours hours and lower
  cognitive load**, not dramatic per-note speedups.
- **Clinician experience:** in physician surveys, a large majority (around 84%)
  reported a positive experience, citing reduced mental workload and better
  recall of appointment details.
- **Patient experience:** patients were largely neutral-to-positive; in a small
  patient survey, ~47% felt their physician spent less time looking at the
  computer.

**Read the figures honestly.** "15,700 hours" sounds enormous, but spread across
7,260 physicians and 2.5M encounters it is a few minutes per visit. The benefit
is real and compounding — it just shows up as reclaimed evenings and reduced
strain, not as a visibly faster clinic.

---

## The burnout evidence

A separate, multi-system study isolates the outcome leaders care about most:
clinician burnout.

- **Design:** a quality-improvement study using pre-intervention and 30-day
  post-intervention surveys of ambulatory physicians and advanced-practice
  practitioners across **6 academic and community health systems** in the US,
  all using the same ambient AI platform; data collected **Feb 1 – Oct 31, 2024**
  [Olson et al., *JAMA Network Open*, 2025].
- **Participants:** **263 clinicians** completed both surveys (of 451 enrolled,
  a 60.3% completion rate); mean 15.1 years in practice.
- **Headline result:** after 30 days, the proportion experiencing burnout fell
  significantly **from 51.9% to 38.8%** (odds ratio 0.26; 95% CI 0.13–0.54 — i.e.
  roughly **74% lower odds of burnout**) [Olson et al., *JAMA Network Open*, 2025].
- **Secondary gains:** reduced note-related cognitive task load, more focused
  attention on patients, and **~10.8 minutes saved per workday** with **~0.90
  fewer hours of after-hours documentation per week**.

Caveat on strength of evidence: this is a *pre/post quality-improvement* design
without a randomized control group, in self-selected volunteers, with a ~40%
attrition rate and self-reported outcomes. The effect is large and consistent
with the Kaiser data, but a leader should treat it as strong observational
signal, not a randomized trial.

---

## The first randomized trial (Nov 2025)

The Kaiser and burnout studies above are large but *observational*. As of late
2025 that gap closed: the first rigorous randomized controlled trial of ambient
scribes was published.

- **Design:** a pragmatic, three-arm RCT at a large California academic health
  system — **238 physicians across 14 specialties**, randomized 1:1:1 to
  Microsoft DAX Copilot, Nabla, or usual-care control, Nov 2024–Jan 2025
  [Lukac, Mafi et al., *NEJM AI*, 2025].
- **Documentation time:** Nabla users cut per-note time by **9.5%** vs. control
  (≈41 seconds/note, from 4m30s to 3m49s; 95% CI −17.2% to −1.8%, p=0.02); DAX
  showed no significant change vs. control. This confirms the "modest per-note"
  picture — the savings are real but small *per note*.
- **Well-being:** **both** scribes improved clinician well-being — total Mini-Z
  rose (+2.76 for any scribe, p<0.001) and task load and work exhaustion fell
  (task load −35.8, p=0.01; work exhaustion −0.27 on a 0–4 scale, p=0.01).
- **Accuracy:** clinically significant inaccuracies were reported as occurring
  "occasionally" (≈2.7–2.8 on a 5-point scale) — reinforcing edit-before-sign.

**Why this matters:** it upgrades ambient scribes from "strong observational
signal" to *RCT-backed*, and it independently reproduces both the headline
benefit (less documentation burden / better well-being) and the headline caveat
(modest per-note time, residual inaccuracy). A separate pragmatic RCT on
practitioner well-being also appeared in *NEJM AI* in 2025, so the randomized
evidence base is now growing — not static.

---

## Limitations & caveats

1. **Scribes hallucinate — including fabricated clinical content.** In a
   validated evaluation, hallucinations appeared in **31% of ambient-generated
   notes vs. 20% of physician-authored notes** (p = 0.01), and ambient notes
   were rated *less accurate* and *less internally consistent* [Palm et al.,
   *Frontiers in AI*, 2025]. Reported failure modes include **invented physical
   exam findings or details never discussed** — exactly the kind of error that
   is plausible-sounding and easy to sign off without noticing.
2. **Edit-before-sign is mandatory, not optional.** Because of hallucination and
   omission risk, the clinician's review is the safety control. Deployments that
   let busy clinicians rubber-stamp drafts forfeit the safety model. This is the
   same automation-bias trap covered in deep-dive 03.
3. **Per-note speedups are modest.** Don't promise clinicians a faster clinic.
   The win is reclaimed *after-hours* time and lower cognitive load — genuine,
   but easy to over-sell.
4. **Note quality is a mixed bag.** Ambient notes tend to be *more thorough and
   better organized* but *less succinct* and more error-prone than physician
   notes [Palm et al., *Frontiers in AI*, 2025]. Longer is not better in a chart
   someone else must read in an emergency.
5. **Evidence is young but maturing.** The first RCT only appeared in late 2025;
   most large studies remain observational/QI designs in volunteer users.
   Downstream effects on coding accuracy, liability, and long-term note quality
   at scale are not yet settled, and independent analysts caution the economic
   case "has yet to be proven at scale."

---

## So what — for a medical leader

- **Adopt — this is the safest, highest-confidence AI bet you can make in 2026.**
  The risk profile (draft, not decision) and the evidence base both favor it.
- **Pilot with metrics that match the real benefit:** after-hours/"pajama time"
  documentation, burnout scores, and cognitive load — not raw visit length.
- **Make edit-before-sign non-negotiable and audit it.** Build review time into
  the workflow; monitor for sign-offs that are too fast to be real review.
- **Govern hallucination.** Require spot-audits of signed notes for fabricated
  exam findings; treat the scribe as a junior drafter, not a source of truth.
- **Get consent and clarity on recording.** Patient consent and clear data-use
  policies are prerequisites, not afterthoughts.
- **Set expectations honestly.** Sell reclaimed evenings and reduced strain — not
  a magically faster clinic — and you will keep clinician trust.

---

## Sources

> 7,260 physicians used the ambient AI scribe across more than 2.5 million
> patient encounters over roughly 15 months, with an estimated ~15,700
> documentation hours saved for users versus non-users over one year of use.
> [Tai-Seale, Liu et al., *NEJM Catalyst*, 2025]

> After 30 days with an ambient AI scribe, the proportion of clinicians
> experiencing burnout decreased significantly from 51.9% to 38.8% (odds ratio
> 0.26; 95% CI 0.13–0.54) across 6 health systems and 263 clinicians.
> [Olson et al., *JAMA Network Open*, 2025]

> Hallucinations were detected in 31% of AI-generated ambient notes versus 20%
> of physician-authored notes (p = 0.01); clinicians must review and edit the
> draft before finalizing it in the record.
> [Palm et al., *Frontiers in Artificial Intelligence*, 2025]

> In the first randomized controlled trial of ambient scribes (238 physicians,
> three arms), Nabla cut per-note documentation time by 9.5% versus control
> (≈41 seconds/note, p = 0.02), and both scribes improved clinician well-being
> (Mini-Z, task load, work exhaustion). [Lukac, Mafi et al., *NEJM AI*, 2025]

### Full reference list

- Tai-Seale, M., Liu, V. X., et al. "Ambient Artificial Intelligence Scribes:
  Learnings after 1 Year and over 2.5 Million Uses." *NEJM Catalyst* (2025).
  https://catalyst.nejm.org/doi/full/10.1056/CAT.25.0040 (paywalled; citation +
  abstract in `sources.md`; figures corroborated by Kaiser Permanente Division
  of Research and Becker's Hospital Review, below).
- Olson, K. D., Meeker, D., Troup, M., et al. "Use of Ambient AI Scribes to
  Reduce Administrative Burden and Professional Burnout." *JAMA Network Open*
  8(10):e2534976 (2025). doi:10.1001/jamanetworkopen.2025.34976.
  Open access: https://pmc.ncbi.nlm.nih.gov/articles/PMC12492056/
- Palm, E., Manikantan, A., Mahal, H., Belwadi, S. S., Pepin, M. E. "Assessing
  the quality of AI-generated clinical notes: validated evaluation of a large
  language model ambient scribe." *Frontiers in Artificial Intelligence*
  8:1691499 (2025). https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1691499/full
- Lukac, P. J., Mafi, J. N., et al. "Ambient AI Scribes in Clinical Practice: A
  Randomized Trial." *NEJM AI* (Nov 26, 2025). https://ai.nejm.org/doi/abs/10.1056/AIoa2501000
  Open-access preprint: https://www.medrxiv.org/content/10.1101/2025.07.10.25331333
- "16K hours saved: Ambient AI scribes at Kaiser Permanente." *Becker's Hospital
  Review* (2025). https://www.beckershospitalreview.com/healthcare-information-technology/ai/16k-hours-saved-ambient-ai-scribes-at-kaiser-permanente/
- "AI-assisted notetaking gains steady support from Kaiser Permanente
  physicians." Kaiser Permanente Division of Research (2025).
  https://divisionofresearch.kaiserpermanente.org/ai-assisted-notetaking-gains-steady-support-from-kaiser-permanente-physicians/

*Note on figures:* the NEJM Catalyst article itself is paywalled. The Kaiser
numbers in this brief (7,260 physicians; 2.5M+ uses; ~15,700 hours;
~Oct 2023–Dec 2024) are taken from the article's abstract and from Kaiser
Permanente's and Becker's reporting on it; secondary sources phrase the time
saved as "nearly 16,000 hours." All JAMA Network Open and Frontiers figures are
quoted directly from the open-access articles.
