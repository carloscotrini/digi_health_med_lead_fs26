# AI Product Evaluation Scorecard

*One-page, printable tool for the workshop. Rate each dimension **Strong /
Adequate / Weak / Missing**. The "What good looks like" column is the bar to
clear — if you cannot answer the prompt from the vendor's own materials, the
honest score is usually **Missing**. Use the decision flow at the bottom.*

**Product:** ____________________  **Vendor:** ____________________  **Reviewer / date:** ____________________

| # | Dimension | Ask the vendor | Rating | What "good" looks like |
|---|---|---|---|---|
| a | **Clinical-evidence tier** | Was it validated *prospectively* and *externally* — on patients like ours? Show the evidence, not just an AUC. | ☐ S ☐ A ☐ W ☐ M | Prospective and/or randomized study at sites other than the developer's, on a population matching ours; outcomes (not just accuracy). Retrospective single-site only = Weak. |
| b | **Intended use & regulatory status** | What is the *exact* cleared/CE-marked intended use? Is there an FDA **PCCP** (a pre-approved plan that lets the model change after we buy it)? | ☐ S ☐ A ☐ W ☐ M | Precise cleared indication that matches our use; clearance pathway named; if a PCCP exists, the allowed changes and re-validation triggers are disclosed. "FDA registered" or vague "AI-powered" = Weak. |
| c | **Local validation plan** | How will we test this on *our* data and *our* workflow before go-live? | ☐ S ☐ A ☐ W ☐ M | A concrete silent/shadow-mode plan with pre-specified metrics, sample, and a pass/fail bar — agreed before purchase. |
| d | **Bias / equity** | Show performance broken out by race, sex, age, and language. How is bias monitored over time? | ☐ S ☐ A ☐ W ☐ M | Subgroup-stratified performance is published and acceptable across groups; ongoing equity monitoring is committed in writing. Refusal to share subgroup data = Missing. |
| e | **Workflow & integration fit** | Where does it sit in the clinician's day? EHR/PACS integration, alert load, who acts on output? | ☐ S ☐ A ☐ W ☐ M | Fits an existing workflow with named integration (e.g., FHIR), realistic alert volume/PPV, and a clear human decision-maker. |
| f | **Monitoring, drift detection & lifecycle ownership** | What is the post-deployment monitoring plan — owner, metrics, drift thresholds, rollback trigger? | ☐ S ☐ A ☐ W ☐ M | Named owner on both sides, defined metrics + thresholds, drift detection, version tracking, and a documented rollback/kill switch. |
| g | **Data, privacy & IP** | Is *our* patient data used to train your models? Can we contractually forbid it? Where is data stored/processed? | ☐ S ☐ A ☐ W ☐ M | Default no-training-on-our-data, contractually enforceable opt-out, clear data residency, de-identification, and breach terms. |
| h | **Liability & contract terms** | Who is liable when the model is wrong? Indemnification, warranty, performance SLAs? | ☐ S ☐ A ☐ W ☐ M | Vendor accepts meaningful warranty/indemnity; SLAs with remedies; no clause making us solely liable for the model's errors. |
| i | **Total cost of ownership** | Beyond licence: integration, training, change management, monitoring staff, exit costs? | ☐ S ☐ A ☐ W ☐ M | A full 3–5 yr TCO including integration, clinician training, governance/monitoring effort, and data-export/exit terms. |
| j | **Vendor viability** | Funding, install base, reference customers like us, support, roadmap, what happens if you're acquired? | ☐ S ☐ A ☐ W ☐ M | Stable funding, comparable reference sites we can call, support model, and continuity/source-escrow terms. |
| k | **AI presentation & reliance design** | How is the output shown — explanation type, confidence/uncertainty, and *when* in the workflow? Was it human-factors / reader-tested, including on cases where the AI is **wrong**? | ☐ S ☐ A ☐ W ☐ M | Presentation validated with clinicians (reader / human-factors study); shows calibrated confidence and defers or flags low-confidence cases; placed to avoid anchoring (e.g., after the clinician's read, or on demand); evidence that clinicians don't follow the AI when it's wrong. Saliency "highlights" with no human-factors testing = Weak. (See deep-dive 08.) |

> Reading the scorecard: clinical evidence (a), local validation (c), and equity
> (d) are **gates** — a *Missing* here should block adoption regardless of the
> total. The rest shape Pilot conditions and contract terms.

---

## Decision flow — Adopt / Pilot / Decline

1. **Any automatic red flag below? →** **Decline** (or send back for answers).
2. **Is the cleared intended use a match (b) AND is there prospective/external evidence on patients like ours (a)?**
   - **No →** **Decline** for now (evidence too thin), or **Pilot** *only* as a tightly scoped, monitored evaluation with pre-set stop rules.
3. **Yes, and a local validation plan (c), monitoring/ownership (f), acceptable data/IP (g) and liability (h) terms are in place?**
   - **Yes → Adopt** (go-live gated on passing local validation).
   - **Partially → Pilot:** proceed in shadow/limited mode, fix the gaps, re-score before scale-up.
4. **No clear human decision-maker, no rollback path, or no human-factors testing of how the AI is presented (e, f, k)? →** stay at **Pilot** until fixed.

## Automatic red flags (any one → do not adopt as-is)

- Evidence is **retrospective and single-site only** — no prospective or external data.
- Vendor **refuses to share subgroup / equity data**, or has none.
- Vendor **accepts no liability** and pushes all error risk onto you.
- **No post-deployment monitoring / drift / rollback** plan or owner.
- A **"continuously learning" model with no change-control (PCCP) and no monitoring** story.
- **Vague regulatory wording** ("FDA registered", "AI-validated") instead of a precise cleared intended use — or a cleared use that *doesn't match* how you'd deploy it.
- **Our data is used to train their model** with no enforceable opt-out, or data-use terms buried in fine print.
- Headline accuracy (e.g., **"97% accurate"**) with no denominator, population, or comparator.
- **No human-factors / reader testing of how the AI is presented** — especially no evidence of how clinicians behave when the AI is *wrong*; "explanations" are saliency highlights only.
