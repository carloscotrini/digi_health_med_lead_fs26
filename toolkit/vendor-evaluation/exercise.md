# Exercise — Score the vendor one-pager

*Hands-on session activity. Participants read a (fictional) vendor one-pager,
score it with `scorecard.md`, and decide Adopt / Pilot / Decline. Allow ~25 min
in groups + 15 min debrief. Facilitator answer key is at the end — keep it
hidden until the debrief.*

---

## PART 1 — The vendor one-pager (FICTIONAL)

> **⚠️ FICTIONAL MATERIAL FOR TRAINING.** "SepsisSentinel AI" and "Veridian
> Health AI, Inc." do not exist. The marketing language and red flags are
> invented for this exercise. Any resemblance to a real product is coincidental.

---

### SepsisSentinel AI™ — Catch Sepsis Before It's Too Late
**Veridian Health AI, Inc.** | *"Intelligence that never sleeps."*

**The problem.** Sepsis kills one patient every few minutes. Every hour of delay
raises mortality. Your clinicians are drowning in data.

**The solution.** SepsisSentinel AI™ is a next-generation, **AI-powered** early
warning system that watches the EHR in real time and predicts sepsis hours
before clinical onset — so your team can act first.

**Proven performance.**
- **97% accuracy** in detecting sepsis.
- Validated on **over 1.2 million patient encounters** at a leading academic
  medical center.
- Outperforms standard screening "in our studies."

**Always getting smarter.** Our **continuously learning** model adapts to each
hospital automatically, improving every single day after you go live — no manual
updates required.

**Regulatory.** SepsisSentinel AI™ is **FDA-registered** and developed in a
fully compliant environment. Enterprise-grade and **HIPAA-ready**.

**Seamless & effortless.** Plug-and-play integration. Live in **two weeks**.
Minimal IT lift. Your clinicians will love it.

**Simple pricing.** One flat per-bed annual licence. *(Data-use and service
terms: see Master Services Agreement, Schedule D.)*

> *Master Services Agreement, Schedule D, §7.4 (excerpt):* "Customer grants
> Veridian a perpetual, irrevocable, royalty-free licence to use de-identified
> Customer Data to develop, train, and improve Veridian's products and services."

---

## PART 2 — Participant instructions

Working in your group:

1. **Score it.** Run SepsisSentinel AI™ through every row of the scorecard
   (a–k). Mark Strong / Adequate / Weak / Missing and note *why* in one line.
   Where the one-pager doesn't tell you, score what you can actually verify.
2. **Trigger the red-flag list.** Check the one-pager against the scorecard's
   "automatic red flags." How many fire?
3. **Pick the three questions** you would put to the vendor *first* — the ones
   that would most change your decision.
4. **Make the call.** Adopt, Pilot, or Decline — and state the conditions.

You have what most real buyers get: a glossy one-pager. That is the point.

---

## PART 3 — Facilitator answer key

*Headline: this is a textbook **Decline-as-is / send-back** one-pager. It echoes
the real Epic Sepsis Model cautionary tale (claimed AUC 0.76–0.83; AUC ~0.63 and
~33% sensitivity on independent validation). At least eight automatic red flags
fire.*

### Red flags, walked through

| Scorecard row | What the one-pager says | Why it's a red flag |
|---|---|---|
| (a) Evidence | "97% accuracy," "1.2M encounters at a leading academic medical center," "in our studies" | **Retrospective, single-site, developer-run.** No prospective or external data; "accuracy" has no denominator, no comparator, and for a rare event like sepsis is meaningless (a model predicting "no sepsis" is ~95%+ accurate). **Missing.** |
| (b) Regulatory | "FDA-registered," "HIPAA-ready" | **Vague wording.** "FDA-registered" is not a cleared/authorized intended use. No indication, no pathway, no PCCP disclosed. **Weak/Missing.** |
| (c) Local validation | "Live in two weeks," "plug-and-play" | **No local validation plan.** Speed is sold as a feature; there is no shadow-mode or pre-specified pass/fail bar. **Missing.** |
| (d) Bias / equity | (silent) | **No subgroup data at all.** **Missing** — and a gate. |
| (e) Workflow | "Your clinicians will love it," "minimal IT lift" | No alert volume / PPV, no named decision-maker, no alert-fatigue story. The Epic model drowned clinicians in alerts. **Weak.** |
| (f) Monitoring / lifecycle | "Continuously learning… improving every day, no manual updates" | **The worst flag:** a self-modifying model with **no monitoring, no drift thresholds, no change-control (PCCP), no rollback, no owner.** A model that silently changes itself is ungovernable. **Missing.** |
| (g) Data / privacy / IP | Schedule D §7.4 | **Your data trains their product**, via a perpetual irrevocable licence, buried in the fine print. No opt-out offered. **Missing/Weak.** |
| (h) Liability | (silent) | No warranty, indemnity, or SLA mentioned — risk sits entirely with you. **Missing.** |
| (i) TCO | "One flat per-bed licence" | Ignores integration, training, change management, monitoring staff, and exit costs. **Weak.** |
| (j) Vendor viability | (silent) | No reference sites, funding, install base, or continuity terms. **Weak/Missing.** |
| (k) AI presentation & reliance design | "Your clinicians will love it" | **No human-factors / reader testing.** Nothing on explanation type, confidence, who-goes-first, or how clinicians behave when the model is wrong — "they'll love it" is a vibe, not evidence. **Missing.** |

**Automatic red flags that fire:** retrospective single-site only (a); no subgroup
data (d); no monitoring/drift/rollback (f); continuously-learning model with no
PCCP/monitoring (f); vague regulatory wording (b); our data trains their model
(g); headline accuracy with no denominator (a); and no human-factors testing of
how the AI is presented (k). **Eight.**

### The three questions to ask first

1. **Show me the prospective, external evidence.** "Beyond your internal 1.2M
   encounters — is there a *prospective* study at sites other than yours, with
   *sensitivity, specificity, PPV and subgroup breakdowns* against current
   screening? What's the alert burden per patient-day?" *(Hits a, d, e — the
   gates.)*
2. **How is the 'continuously learning' model governed?** "Exactly what changes,
   how often, who validates it, what are the drift thresholds and rollback
   trigger, and is there an FDA PCCP defining all this? Can we freeze the version
   we validated?" *(Hits b, f.)*
3. **What happens to our patient data, and who's liable when it's wrong?**
   "Can we contractually forbid use of our data to train your models (strike
   Schedule D §7.4)? What warranty, indemnification and SLA do you stand behind?"
   *(Hits g, h.)*

### Recommended call: **DECLINE as presented** → reopen only as a tightly scoped **Pilot**

The three gate dimensions (evidence, equity, monitoring) are all Missing, and
seven automatic red flags fire — so this cannot be adopted as-is. It is not
necessarily a bad underlying model, but the one-pager gives no basis to trust it
on our patients. A defensible path forward is a **send-back**: require prospective/
external + subgroup evidence, a frozen validatable version with a real
monitoring/PCCP plan, removal of the data-training clause, and meaningful liability
terms. If — and only if — those are met, proceed to a **shadow-mode pilot** with a
pre-specified pass/fail bar before any clinical go-live.

**Teaching point.** Every claim here is *plausible marketing*. The skill is not
spotting an obviously bad product — it's noticing what a confident one-pager
leaves out. Absence of evidence (subgroup data, monitoring, liability) is itself
the finding.
