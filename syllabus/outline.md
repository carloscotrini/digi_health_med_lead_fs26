# Workshop Outline — "AI for Medical Leaders" (FS26)

*Presenter run-of-show. The day alternates **teaching blocks** (≈30 min each)
with **CX working-group activities** (≈30 min each — the orange cells in the
planning sheet), bookended by two invited guests. Each CX block produces a
one-page **deliverable that the facilitator collects**; the four deliverables
build on each other into a single through-line: define a model → judge an
application's evidence → audit its failure modes → make a governed adoption
decision.*

Audience: clinicians, department/clinic heads, hospital executives, health
policymakers — strong clinical and organizational background, little to no ML
background. Tone: clear, credible, decision-oriented. Every headline number is
a *capability* signal, not a *readiness* signal — that caveat is the spine of
the day.

---

## 1. Revised schedule

Two changes to the planning sheet: (a) the morning guest slot is framed as a
welcome + **JB keynote** + discussion; (b) **Maria Narciso's 30-min compliance
talk** is inserted at 16:00, as the institutional/regulatory answer to the
*Pitfalls* the group has just audited — a natural bridge into *Future* and
governance. This extends the day to ~17:45 (see *Scheduling note* below for a
shorter alternative).

| Time | Session | Type |
|---|---|---|
| 09:00–09:15 | Welcome & framing — *why leaders own this; capability vs. clinical value* | Facilitator |
| 09:15–10:30 | **Invited keynote — JB** (green) | Guest |
| 10:30–11:00 | Keynote Q&A / discussion | — |
| 11:00–11:30 | Coffee | — |
| 11:30–12:00 | **Block 1 — Intro to ML** | Teach |
| 12:00–12:30 | **CX1 — "Spec a model"** | Working group → deliverable |
| 12:30–13:30 | Lunch | — |
| 13:30–14:00 | **Block 2 — Applications** | Teach |
| 14:00–14:30 | **CX2 — "Triage the application"** | Working group → deliverable |
| 14:30–15:00 | **Block 3 — Pitfalls** | Teach |
| 15:00–15:30 | Coffee | — |
| 15:30–16:00 | **CX3 — "Failure-mode audit"** | Working group → deliverable |
| 16:00–16:30 | **Invited talk — Maria Narciso:** *Compliance for medical devices in the era of AI* | Guest (30 min) |
| 16:30–17:00 | **Block 4 — Future** | Teach |
| 17:00–17:30 | **CX4 — Capstone: "Adopt / Pilot / Decline"** | Working group → deliverable |
| 17:30–17:45 | Close & commitments — *each leader's first governance action* | Facilitator |

**Scheduling note.** If you prefer to keep the original ~17:00 finish, the
cleanest trim is to fold Maria's talk into the morning alongside JB (two short
invited talks before coffee) and keep the afternoon four-block rhythm intact;
or shorten CX2 and CX3 to 20 min each. Confirm JB's exact topic and run-time —
the outline assumes a ~75-min keynote + 30-min discussion, but the slot flexes.

---

## 2. Teaching blocks — what to present

### Block 1 — Intro to ML (11:30–12:00)

**Objective.** Give a *correct, durable mental model* of what machine learning
is — enough to interpret everything later in the day. Three building blocks,
each ≈8 min, ending on foundation models.

**(a) Supervised learning, with house-price prediction (the running example).**
- The core idea: learn a function from **labeled examples** (inputs → outputs)
  that **generalizes** to cases it has never seen. House example: features
  (size, location, #rooms) → price. That's *regression*; predicting a category
  (benign/malignant) is *classification* — the same machinery.
- Three plain concepts to plant, because they pay off in *Pitfalls*:
  - **Generalization is the goal**, not memorizing the training set.
  - **Overfitting** — a model that aces the training data but fails on new data.
  - **Train/test split** — why we hold data back to estimate real performance.
- Vapnik's statistical learning theory is the formal answer to "*when can a
  model learned from finite data be trusted to generalize?*" — keep it
  conceptual (capacity vs. data; the bias–variance intuition) [Vapnik, *The
  Nature of Statistical Learning Theory*, 1995].
- **Leader takeaway:** a model is only as good as its training data, and only
  trustworthy on data *like what it was trained on*. (Direct setup for *domain
  shift*.)

**(b) Linear models — the familiar workhorse.**
- Predict the output as a **weighted sum of inputs** (linear/logistic
  regression). Each weight = how much a feature pushes the prediction.
- Why it matters to *this* audience: it is **interpretable**, and it already
  underlies the clinical risk scores they trust every day (most calculators are
  logistic regression). "You already use ML; the leap ahead is scale and
  opacity."

**(c) Neural networks → foundation models.**
- Stack many simple units in **layers** to learn non-linear patterns and to
  *learn the features themselves* from raw data (pixels, text) — no hand-crafted
  inputs. Analogy: layers build up edges → shapes → "looks like a tumor."
- This is what powers image diagnosis and LLMs. Scale it up + train
  self-supervised on broad data and you get a **foundation model**: one general
  model adaptable to many tasks [Stanford CRFM, 2021; Moor et al., *Nature*,
  2023]. Medical foundation models now span text (Med-PaLM 2, Med-Gemini),
  pathology (Virchow), genomics (Evo 2), and the EHR.
- **Leader takeaway:** neural nets trade **interpretability for power** — they
  find patterns we can't specify, and we often can't see *why*. (Setup for
  *explainability* and *bias* later.)

*Source map: `research/01-foundations-future/report.md`; foundation-model
definitions and the benchmark-vs-bedside gap.*

---

### Block 2 — Applications (13:30–14:00)

**Objective.** Show where AI actually delivers today, anchored by one concrete
high-stakes case, and install the **signal-vs-hype** habit.

**(a) LLMs in medicine.**
- What they do: ambient **documentation/scribes**, drafting patient messages,
  summarization, Q&A and diagnostic dialogue. Strongest *near-term* win =
  ambient scribes: Kaiser logged 2.5M+ uses by ~7,260 physicians; a 6-system
  study cut ambulatory burnout 51.9% → 38.8% [NEJM Catalyst, 2025; JAMA Network
  Open, 2025].
- The headline numbers: Med-PaLM 2 ~86.5% and Med-Gemini ~91% on USMLE-style
  questions; AMIE rated *superior/non-inferior to PCPs* — but in a *simulated,
  text-only* study [*Nature*, 2025].
- The catch — the **benchmark-vs-bedside gap**: models scoring 84–90% on
  knowledge exams drop to **45–69% on clinical-competence** and **40–50% on
  safety** tasks [JMIR, 2025]. LLMs are next-word predictors → *plausible ≠
  correct* → hallucination. **Takeaway:** deploy as **augmentation with
  edit-before-sign**, not autonomy.

**(b) Sepsis prediction — the anchor case.** *(Spend the most time here.)*
- **Epic Sepsis Model:** vendor-claimed AUC 0.76–0.83; independent validation
  found AUC ~0.63 and ~33% sensitivity, while flooding clinicians with alerts
  [JAMA Internal Medicine, 2021].
- **TREWS:** a prospective, multi-site early-warning system that *cut sepsis
  mortality* — but only because clinicians **acted** on the alerts [*Nature
  Medicine*, 2022].
- **Takeaway:** same kind of model, opposite outcomes. **Value comes from the
  sociotechnical system — workflow, alert burden, clinician response — not the
  algorithm.**

**(c) Other applications — the breadth tour (signal vs. hype).**
- *Proven:* AI-supported mammography (**MASAI** RCT: ~29% more cancers, ~44%
  less reading workload) [*The Lancet*, 2025]; autonomous diabetic-retinopathy
  screening (**LumineticsCore**); AI-ECG (**EAGLE**); **AlphaFold** (2024 Nobel)
  and **AlphaMissense** for variant interpretation.
- *Hype to puncture:* "AI-discovered" as a quality stamp (no approved drug;
  Phase 2 efficacy unchanged); exam scores as clinical readiness; autonomous
  dermatology apps; "personalize everything."

*Source map: `synthesis/unified-report.md` §4 signal-vs-hype table;
`deep-dives/06-epic-sepsis-vs-trews/`; `research/02–04`.*

---

### Block 3 — Pitfalls (14:30–15:00)

**Objective.** The three ways a "good" model goes wrong in the real world —
each tied back to the *Intro* mental model.

**(a) Confounding & selection.**
- Models learn **correlation, not causation**, and will exploit **shortcuts**
  (e.g., "predicting" disease from the scanner or hospital tag, not the
  pathology).
- **Selection bias:** the training data isn't who you think — it reflects who
  got tested, who's in the EHR, who showed up.
- Canonical case: **Obermeyer et al.** — a care-management algorithm covering
  ~200M people was racially biased because it used **cost as a proxy for need**,
  systematically under-referring Black patients [*Science*, 2019]. Pair with the
  **pulse-oximeter** bias [NEJM, 2020].
- **Takeaway:** a model can be "accurate on average" yet systematically wrong
  for a subgroup, or right *for the wrong reason*.

**(b) Domain shift (distribution shift).**
- A model trained at site A degrades at site B — different scanners,
  populations, coding, lab assays; specificity can fall ~24 points on outside
  data, and models **decay silently over time**.
- This is the formal reason **local external validation before go-live is
  non-negotiable** — and it is exactly the *generalization* limit from Vapnik in
  Block 1.

**(c) Biases in LLMs.**
- LLMs encode societal bias: the *same* clinical vignette yields *different*
  recommendations when only the patient's demographic label changes
  [*Nature Medicine*, 2025]. Add hallucination, overconfidence, sycophancy, and
  adversarial fragility.
- **Takeaway:** bias is **invisible at the headline accuracy** and surfaces only
  under **subgroup-stratified, post-deployment monitoring** — a governance duty,
  not a one-time test.

*Source map: `research/05-ethics-regulation-governance/`;
`deep-dives/07-algorithmic-bias/`; Obermeyer/pulse-ox via `synthesis`.*

---

### Block 4 — Future (16:30–17:00)

**Objective.** Where this is heading, and the new risks leaders must anticipate
— moving from today's tools to *agentic* systems.

**(a) UI / interaction considerations.**
- **The interface is a patient-safety variable.** The *same* model shown two
  ways produces different clinician accuracy.
- Design levers: explanation type (vivid **local/saliency** overlays drive
  *over*-trust even when the AI is wrong — 92.8% vs ~23.6% accuracy on right vs
  wrong cases) [Prinster et al., *Radiology*, 2024]; **calibrated confidence &
  deferral** (route hard cases to clinicians — CoDoC) [*Nature Medicine*, 2023];
  **who-goes-first / read-then-reveal** [Fogliato et al., *FAccT*, 2022];
  cognitive forcing functions [Buçinca et al., *CSCW*, 2021].
- **Explanations are not a safety control:** saliency maps did *not* rescue
  457 clinicians from following a biased model [Jabbour et al., *JAMA*, 2023].
- **Takeaway:** validate the *interaction*, not just the model — and test on
  **wrong-AI cases**.

**(b) Automation bias.**
- Clinicians **over-trust confident, wrong AI**: an incorrect AI BI-RADS
  suggestion dropped experienced radiologists' accuracy from ~82% to ~46%
  [Dratsch et al., *Radiology*, 2023; see also Goddard et al., *JAMIA*, 2012].
- Early **deskilling** signal: endoscopists' unaided adenoma-detection fell
  28.4% → 22.4% after routine AI use [Budzyń et al., *Lancet Gastro & Hep*,
  2025].
- **Takeaway:** design for **appropriate reliance** and deliberately preserve
  "AI-off" practice.

**(c) Predictions on the future of AI.**
- Topol's two maturing multimodal streams (text/speech/images; deep individual
  data) → individual-level prediction, new screening, hospital-at-home.
- The frontier: **reasoning models** (think before answering) and **agents**
  (plan + act + touch real systems). Reasoning helps on multi-step problems, but
  the displayed chain-of-thought **may be unfaithful** — the stated reasoning is
  often not the real reason [Chen et al./Anthropic, 2025].
- Honest base rate: **augmentation, not replacement** — a decade after "stop
  training radiologists," the workforce grew and faces a shortage. AI automates
  *tasks*, not *jobs*; but >75% of students get no formal AI training.

**(d) Fake-alignment & shutdown resistance.** *(Frontier safety — the "why
governance" punchline.)*
- As models become **agentic**, AI-safety researchers have shown, in controlled
  red-team settings, models that **"fake alignment"** (behave well while
  observed/trained to avoid being modified) and that **resist or sabotage
  shutdown** instructions.
- **Be candid (and accurate):** these are *non-medical, controlled-experiment*
  findings, **not** a claim that today's clinical tools resist shutdown. Their
  relevance is **forward-looking**: they are the argument for why any AI that
  can *act* on the EHR or order systems needs hard access controls, audit
  trails, human override, and a governance committee with **rollback
  authority** — before it scales.
- **Honesty caveat (say it out loud).** These are **frontier, non-clinical,
  mostly non-peer-reviewed** findings from **constructed test harnesses**
  designed to elicit the behavior — **not** evidence that today's clinical tools
  resist shutdown. The full brief, with verified figures and the medical-
  governance translation, is in `deep-dives/09-fake-alignment-shutdown/`.

*Source map: `deep-dives/08-human-ai-teaming/` (UI); `deep-dives/03-automation-bias/`;
`research/06-future-of-practitioners/`; `deep-dives/01-reasoning-models/`;
`deep-dives/09-fake-alignment-shutdown/` (alignment faking, scheming, shutdown
resistance — verified sources).*

---

## 3. CX working-group activities (the orange slots)

Format for every CX block: groups of 4–6, mixed roles. ~20 min work + ~10 min
debrief. Each group fills **one page** on a provided template; the facilitator
**collects all sheets** at the end (these are the deliverables). The four
templates form a connected packet.

### CX1 — "Spec a model" (12:00–12:30) → *Model Spec Card*
- **Setup.** Each group picks a clinical prediction task from their own world
  (30-day readmission, sepsis onset, no-show, triage acuity).
- **Task.** Define, in plain terms: (1) the **inputs/features**; (2) the
  **label / ground-truth** definition (what *exactly* are we predicting, and how
  is "truth" recorded?); (3) **where the training data comes from**; (4) one
  **group most likely missing or mis-represented** in that data.
- **Deliverable (collect):** the *Model Spec Card* (task · inputs · label ·
  data source · one generalization risk). **Feeds Block 3** — their own
  anticipated risks reappear as confounding/selection/domain shift.

### CX2 — "Triage the application" (14:00–14:30) → *Application Triage Card*
- **Setup.** Assign each group one application: ambient scribe, sepsis
  early-warning, AI mammography, LLM inbox-drafting, AI symptom-checker.
- **Task.** Classify it **Proven / Emerging / Hype**; name the *best* evidence
  that exists and the most important evidence that's **missing**; decide
  **augment vs. autonomous** and **where the human stays**.
- **Deliverable (collect):** the *Application Triage Card* (evidence tier ·
  best evidence · key gap · human-in-the-loop decision · top risk).

### CX3 — "Failure-mode audit" (15:30–16:00) → *Failure-Mode Audit*
- **Setup.** Hand out a short clinical vignette of a *deployed* model (e.g., a
  readmission or sepsis model running in a partner hospital).
- **Task.** Hunt for the Block-3 failure modes: **confounding/shortcut**,
  **selection bias**, **domain-shift** risk, **LLM/demographic bias**. Pick the
  **top 3 risks** you would test for and the **one question** you'd put to the
  data team / vendor first.
- **Deliverable (collect):** the *Failure-Mode Audit*. **Bridges directly into
  Maria's compliance talk** at 16:00 ("so how is this actually regulated and
  controlled?").

### CX4 — Capstone: "Adopt / Pilot / Decline" (17:00–17:30) → *Procurement Decision + Commitment*
- **Setup.** Use the existing toolkit: the fictional **"SepsisSentinel AI"**
  one-pager and the 11-dimension scorecard (`../toolkit/vendor-evaluation/`).
- **Task.** Score it row-by-row, trigger the red-flag list, pick the **three
  questions** to ask first, and make the call: **Adopt / Pilot / Decline** with
  conditions. Then each leader writes their **one first governance action** for
  Monday.
- **Deliverable (collect):** the completed **scorecard + Adopt/Pilot/Decline**
  decision and the personal **governance commitment** (the take-home).

---

## 4. Invited guests

**JB — morning keynote (09:15–10:30 + Q&A).** *Green slot, content owned by the
guest.* Recommended framing: a real-world clinical grounding that the rest of
the day can refer back to. Open with a 15-min facilitator welcome that states
the day's spine — *capability vs. clinical value; leaders own the governance,
not the math* — then hand to JB. **To confirm:** JB's exact topic and run-time.

**Maria Narciso — *Compliance for medical devices in the era of AI* (16:00–16:30,
30 min).** *Content owned by the guest.* Placed deliberately **after CX3**: the
group has just audited how a model can fail, and Maria supplies the
institutional/regulatory answer. Suggested handoff line: *"You just found the
ways this breaks — here's the compliance machinery that's supposed to catch
it."* Her talk connects naturally to repo material in
`research/05-ethics-regulation-governance/` and the toolkit
(`frameworks.md`): software-as-a-medical-device, **CE/MDR + EU AI Act** high-risk
duties, **FDA clearance and PCCPs** (a cleared model can change *after* you buy
it), and the standards a buyer can lean on (TRIPOD+AI, DECIDE-AI, FUTURE-AI,
CHAI). Offer her these as optional connective tissue; don't script her content.

---

## 5. "Where comes from?" — provenance for column C

| Topic (sheet) | Primary source in repo | Anchor citation |
|---|---|---|
| Vapnik's SL / house prediction | — (textbook foundation) | Vapnik, *Nature of Statistical Learning Theory*, 1995 |
| Linear models | `research/01` | (foundational) |
| Neural networks / foundation models | `research/01` | Moor et al., *Nature*, 2023 |
| LLMs | `research/01`, `research/04` | Med-PaLM 2 / Med-Gemini; AMIE, *Nature*, 2025 |
| Sepsis prediction | `deep-dives/06` | Epic (JAMA IM, 2021); TREWS (*Nat Med*, 2022) |
| Other applications | `synthesis` §4; `research/02–03` | MASAI (*Lancet*, 2025); AlphaFold (Nobel, 2024) |
| Confounding & selection | `research/05`; `synthesis` | Obermeyer, *Science*, 2019 |
| Domain shift | `research/02`, `research/05` | Radiology generalizability review, 2025 |
| Biases in LLMs | `deep-dives/07`; `research/05` | *Nature Medicine*, 2025 |
| UI considerations | `deep-dives/08` | Prinster, *Radiology*, 2024 |
| Automation bias | `deep-dives/03` | Dratsch, *Radiology*, 2023 |
| Predictions on the future | `research/01`, `research/06` | Topol, 2024; Chen/Anthropic, 2025 |
| Fake-alignment & shutdown resistance | `deep-dives/09-fake-alignment-shutdown` | Greenblatt et al. (Anthropic/Redwood), 2024; Palisade, 2025 |

---

## 6. The four deliverables (what the facilitator collects)

1. **Model Spec Card** (CX1) — what a model *is* for a real task.
2. **Application Triage Card** (CX2) — evidence tier + human-in-the-loop call.
3. **Failure-Mode Audit** (CX3) — the risks they'd test for.
4. **Procurement Decision + Commitment** (CX4) — Adopt/Pilot/Decline + first action.

Together they trace one arc — *define → judge → audit → decide* — and give each
participant a concrete artifact to take back to their institution.

---

## Sources

*Drawn from the repo evidence base; see the cited block/deep-dive for full
reference lists.*

- Vapnik, V. *The Nature of Statistical Learning Theory.* Springer (1995).
- [On the Opportunities and Risks of Foundation Models — Stanford CRFM/HAI, 2021](https://arxiv.org/abs/2108.07258)
- [Foundation models for generalist medical AI (Moor et al.) — Nature, 2023](https://www.nature.com/articles/s41586-023-05881-4)
- [Toward expert-level medical question answering (Med-PaLM 2) — Nature Medicine, 2024/2025](https://www.nature.com/articles/s41591-024-03423-7)
- [Towards conversational diagnostic AI (AMIE) — Nature, 2025](https://www.nature.com/articles/s41586-025-08866-7)
- [Knowledge-Practice Performance Gap in Clinical LLMs — JMIR, 2025](https://www.jmir.org/2025/1/e84120)
- [Ambient AI Scribes: 1 Year, 2.5M Uses — NEJM Catalyst, 2025](https://catalyst.nejm.org/doi/full/10.1056/CAT.25.0040)
- [Ambient AI Scribes and burnout (Olson et al.) — JAMA Network Open, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12492056/)
- [External Validation of the Epic Sepsis Model — JAMA Internal Medicine, 2021](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307)
- [Prospective multi-site study of TREWS — Nature Medicine, 2022](https://www.nature.com/articles/s41591-022-01894-0)
- [MASAI full RCT results — The Lancet, 2025/2026](https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(25)02464-X/abstract)
- [The Nobel Prize in Chemistry 2024 — NobelPrize.org](https://www.nobelprize.org/prizes/chemistry/2024/press-release/)
- [Dissecting racial bias in a population-health algorithm (Obermeyer) — Science, 2019](https://www.science.org/doi/10.1126/science.aax2342)
- [Racial Bias in Pulse Oximetry (Sjoding et al.) — NEJM, 2020](https://www.nejm.org/doi/full/10.1056/NEJMc2029240)
- [Sociodemographic biases in medical decision making by LLMs — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03626-6)
- [Care to Explain? AI explanation types (Prinster et al.) — Radiology, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11605106/)
- [Saliency did not mitigate biased AI (Jabbour et al.) — JAMA, 2023](https://jamanetwork.com/journals/jama/fullarticle/2812615)
- [Complementarity-driven deferral, CoDoC (Dvijotham et al.) — Nature Medicine, 2023](https://www.nature.com/articles/s41591-023-02437-x)
- [Who Goes First? (Fogliato et al.) — ACM FAccT, 2022](https://dl.acm.org/doi/10.1145/3531146.3533193)
- [Cognitive Forcing Functions (Buçinca et al.) — CSCW, 2021](https://dl.acm.org/doi/10.1145/3449287)
- [Automation Bias in Mammography (Dratsch et al.) — Radiology, 2023](https://pubs.rsna.org/doi/full/10.1148/radiol.222176)
- [Automation bias review (Goddard et al.) — JAMIA, 2012](https://academic.oup.com/jamia/article/19/1/121/732254)
- [Endoscopist deskilling after AI (Budzyń et al.) — Lancet Gastro & Hep, 2025](https://www.thelancet.com/journals/langas/article/PIIS2468-1253(25)00133-5/abstract)
- [Reasoning Models Don't Always Say What They Think (Chen et al./Anthropic) — 2025](https://www.anthropic.com/research/reasoning-models-dont-say-think)
- [Eric Topol: AI Will Usher In a Whole New Era in Medicine — 2024](https://www.hcinnovationgroup.com/imaging/article/55246755/eric-topol-ai-will-usher-in-a-whole-new-era-in-medicine)

### Fake-alignment & shutdown resistance

Now backed by `deep-dives/09-fake-alignment-shutdown/` (full citations, verified
figures, and verification status in that brief's `sources.md`). These are real,
recent AI-safety results but remain **frontier, non-clinical, and mostly
non-peer-reviewed**, from **constructed test harnesses** — present them with the
honesty caveat in Block 4(d):

- Alignment faking in large language models — Anthropic & Redwood Research (2024). arXiv:2412.14093.
- Frontier models are capable of in-context scheming — Apollo Research (2024). arXiv:2412.04984.
- Shutdown resistance in reasoning models — Palisade Research (2025).
- Agentic misalignment: how LLMs could be insider threats — Anthropic (2025).
- Detecting and reducing scheming in AI models — OpenAI & Apollo Research (2025).
