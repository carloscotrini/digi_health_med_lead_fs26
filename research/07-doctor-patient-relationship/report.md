# AI and the Doctor–Patient Relationship

*How AI and LLMs are reshaping empathy, trust, communication, and the human relationship at the center of medicine — what's demonstrated, what's an early signal, and what's still opinion.*

**Evidence tiers used throughout:** **[Evidence]** = controlled study or strong empirical work; **[Early signal]** = surveys, single-site pilots, or preliminary/contested findings; **[Perspective]** = expert opinion or framing, not a measured result.

---

## Why it matters to leaders

The relationship between a clinician and a patient is the product your organization actually delivers — trust, reassurance, adherence, and the willingness to come back. AI now touches that relationship from three directions at once: it drafts the messages patients read, it sits in the exam room transcribing the visit, and it answers patients' health questions before (and after) they ever see you. The early data contain a genuine surprise — patients often rate AI-written replies as *more* empathetic than physicians' — alongside a genuine tension: patients say they are uncomfortable with AI in their *own* care, and trust can drop when AI use is disclosed. Leaders will not decide *whether* AI enters the relationship; they will decide *how* — what to disclose, where to keep a human, and how to avoid quietly commoditizing the one thing patients value most.

---

## Empathy & communication

**The anchor finding.** In a cross-sectional study, a licensed-clinician panel compared ChatGPT (GPT-3.5) and verified physician answers to 195 real patient questions from Reddit's r/AskDocs. Evaluators preferred the chatbot's response in **78.6%** of 585 evaluations (95% CI 75.0–81.8). Chatbot answers were rated "good or very good" quality **3.6× more often** than physicians', and **"empathetic or very empathetic" 9.8× more often** (chatbot 45.1% vs. physician 4.4%). Chatbot replies were also far longer (mean 211 vs. 52 words). **[Evidence]** — but with heavy caveats below. [Ayers et al., *JAMA Internal Medicine*, 2023]

**What the study does and does not show.** This is a real, peer-reviewed, controlled comparison — its core result is robust *for what it measured*. But it measured **text replies on a public forum**, rated by **proxy raters (clinicians), not the patients themselves**, with **no longitudinal physician relationship**, and physicians answering volunteer forum questions are not paid, not in their own clinic, and tend to write tersely. Length confounds the empathy rating: longer, more hedged text reads as warmer. So the honest reading is "AI can generate text that *reads* as more empathetic," not "AI is more empathetic than your doctor." **[Perspective]**

**Replication and the broader picture.**
- A 2025 systematic review and meta-analysis (15 studies, all 2023–2024; 13 pooled) found AI chatbots scored higher on **perceived empathy** than human practitioners in **text-based** interactions, standardized mean difference **0.87** (95% CI 0.54–1.20), roughly a 2-point gain on a 10-point scale and a ~73% chance AI is rated more empathic head-to-head. The GPT-4 subgroup drove the effect (SMD 1.03); GPT-3.5 alone was not significant. The authors stress every study was **text only** — excluding the nonverbal cues (eye contact, tone, leaning in) that carry clinical empathy. **[Evidence]**, narrow scope. [Howcroft et al., *British Medical Bulletin*, 2025]
- Crucially for medicine, a 2025 study had **actual cancer patients** (n=45), not just clinicians, rate physician vs. chatbot answers to cancer questions — and patients still rated the chatbot responses as **more empathetic**. Notably, the physician raters scored empathy differently than patients did, exposing a perception gap between who delivers care and who receives it. **[Early signal]** (single-center, template-style questions). [Chen et al., *npj Digital Medicine*, 2025]

**Takeaway for the relationship.** AI is genuinely good at producing warm, thorough, well-organized written communication — a real asset for patient messaging and after-visit summaries. It is *not* established that AI replaces the relational empathy of an in-person encounter, which depends on presence and nonverbal signals no current study has tested.

---

## Trust & disclosure

**Patients are wary of AI in their own care.** In a nationally representative Pew Research survey (11,004 U.S. adults, Dec 2022; published Feb 2023), **60% said they would be uncomfortable** if their own provider relied on AI to diagnose disease or recommend treatment; only 39% would be comfortable. **57%** thought AI would make their *relationship* with their provider **worse**, and only 38% expected better health outcomes. Discomfort was higher among women (66%) than men (54%). **[Evidence]** (survey — attitudes, not behavior). [Pew Research Center, 2023]

**The disclosure paradox.** Patients like AI-drafted communication — *until they're told it's AI.*
- In a Duke Health survey experiment (>1,400 patients, three clinical scenarios), patients rated AI-drafted clinical messages **0.30 points higher** (5-point scale) than physician-written ones; the preference shrank but did not disappear once they were told AI was involved, and overall satisfaction stayed high either way. **[Evidence]** (survey experiment) [Cavalier et al., *JAMA Network Open*, 2025]
- More broadly, a large multi-experiment program (13 studies) found that **disclosing AI use reduces trust** in the discloser, an effect attributed to lower perceived legitimacy — and the erosion held regardless of how the disclosure was framed, whether it was voluntary or mandatory. This is general (not healthcare-specific), but it's the most rigorous evidence that "just be transparent" has a real cost. **[Evidence]** [Schilke & Reimann, *Org. Behavior and Human Decision Processes*, 2025]

**Where disclosure is heading.** Disclosure is shifting from etiquette to law. By 2025, 20+ U.S. state bills addressed clinical AI, several **requiring providers to disclose AI use** in diagnosis, treatment, or patient communication; Texas HB 149 (effective Jan 1, 2026) mandates explicit patient disclosure. Many bills also bar AI from *independently* diagnosing or making treatment decisions without a licensed human. **[Early signal]** (fast-moving, jurisdiction-specific). [Cohen, *J. Law Med. Ethics*, 2024; state legislation tracking, 2025]

**Leader's tension:** patients deserve and increasingly will be legally owed disclosure, yet disclosure can dent trust. The resolution is *how* you disclose — pairing it with a clear statement that a clinician reviews and remains responsible — rather than whether you do.

---

## The "third party in the room"

**The upside: ambient scribes and the "gift of time."** Ambient AI scribes record the visit and draft the note, freeing the clinician from the keyboard. Eric Topol's long-running thesis is that AI's most humane payoff is **giving clinicians back time and attention** for the patient — the "gift of time." **[Perspective]** [Topol, *Deep Medicine*, 2019, and subsequent writing]

The early operational evidence is encouraging:
- A multi-site quality-improvement study (263 clinicians, 6 health systems) found ambulatory **burnout fell from 51.9% to 38.8%** after 30 days with an ambient scribe, with improvements in cognitive load and after-hours documentation. **[Early signal]** (uncontrolled QI, self-report). [Olson et al., *JAMA Network Open*, 2025]
- Clinicians and patients report **more eye contact and more present conversation** when the clinician isn't typing. **[Early signal / Perspective]**

**The downside: surveillance, consent, and "who else is listening."** An always-on microphone in the exam room is also a recording device.
- A **November 2025 class action against Sharp HealthCare** alleges 100,000+ patients were recorded without all-party consent (California wiretap law), and that the system **auto-inserted false consent statements** into records. **[Early signal]** (litigation, unproven allegations — but a clear governance warning). [Sharp HealthCare class action, 2025]
- In a pre-implementation patient survey, **39% had concerns about documentation accuracy** and **15% about privacy** — manageable, but real, and education plus consent materially improved acceptance. **[Early signal]** [Patient ambient-voice survey, academic medical center, 2025]

**Net:** ambient scribes are among the most promising relationship-positive uses of AI — *if* consent is genuine, recordings are governed (retention, access, deletion), and the clinician verifies the note. Done badly, the "third party" becomes a surveillance device patients didn't agree to.

---

## Patient-facing AI ("Dr. ChatGPT")

**Patients are already using it.** A Pew Research Center survey (conducted October 2025) found about **22% of U.S. adults** at least sometimes turn to AI chatbots for health information, rising to **32% of adults ages 18–29** (vs. 16% of those 50–64 and 10% of those 65+). The "front door" to care is increasingly a chatbot, not a clinician. **[Evidence]** (survey) [Pew Research Center, 2025]

**How good is the self-triage?** Mixed and scenario-dependent — which is exactly the danger.
- A 2025 systematic review found LLM self-triage accuracy in the **57.8–76.0%** range — moderate. Some studies found ChatGPT correctly identified the urgency of true emergencies only ~**56–60%** of the time, i.e. **missing roughly 4 in 10 emergencies**. **[Evidence]** (benchmark studies). [npj Digital Medicine, 2025]
- A small 2025 head-to-head of newer models (GPT-5, Gemini 2.5 Flash) vs. NHS 111 on 10 scenarios reported **90% agreement** with the gold standard — newer models look better, but n is tiny and not generalizable. **[Early signal]** [Cureus, 2025]

**Effect on the relationship.** Patient-facing AI cuts both ways: it can inform and empower patients (better questions, more engagement) or arrive with confident, wrong self-diagnoses that the clinician must then unwind — and it can delay care when it under-triages an emergency. The relationship shifts from "patient brings a symptom" to "patient brings an AI opinion."

---

## Risks to the relationship

- **Commoditizing the relationship.** If AI handles the warm, thorough written communication and the human is reserved for throughput, patients may experience care as a transaction. The Ayers-style findings are a warning as much as a win: if a chatbot "out-empathizes" the doctor in writing, the differentiator left for humans is *presence* — which must be protected, not squeezed. **[Perspective]**
- **Over-reliance (both sides).** Clinicians may defer to AI drafts and ambient notes without verifying (automation bias); patients may trust "Dr. ChatGPT" over their care team. Both erode the judgment the relationship is supposed to provide. **[Perspective / Early signal]**
- **Equity — who gets a human.** The likeliest two-tier outcome: well-resourced or insured patients get the human clinician while underserved patients get the "AI front door." AI front doors *can* extend access (language tools, low-bandwidth triage, after-hours availability) **[Early signal]**, but if the front door is also where they *stay*, AI widens rather than closes the gap. Self-triage errors also fall hardest on patients with low health/digital literacy. **[Perspective]**
- **Disclosure-trust bind.** As above: patients are owed transparency, yet disclosure can reduce trust — a structural tension, not a bug to be messaged away. **[Evidence]**
- **Consent & surveillance.** Ambient recording without genuine all-party consent is both a trust breach and a legal exposure. **[Early signal]**

---

## So what — for a medical leader

1. **Use AI where it's strongest — written communication — but keep a human accountable.** AI-drafted patient messages and after-visit summaries are a defensible, evidence-supported win. Require clinician review, and frame disclosure as "drafted with AI assistance, reviewed by your care team."
2. **Treat disclosure as a design problem, not a checkbox.** Disclosure is increasingly mandatory and can dent trust; pair every disclosure with a clear human-accountability statement to blunt the legitimacy hit.
3. **Adopt ambient scribes deliberately, with consent and governance up front.** The burnout/eye-contact upside is real, but get genuine, documented consent, set recording retention/deletion/access rules, never auto-insert consent language, and audit note accuracy. The Sharp litigation is the cautionary template.
4. **Plan for "Dr. ChatGPT," don't pretend it away.** Patients arrive pre-informed (and sometimes misinformed). Train staff to engage AI-derived beliefs respectfully, and be wary of self-triage tools that miss emergencies — vet any patient-facing triage tool against your own urgent-case scenarios.
5. **Guard against a two-tier relationship.** Decide explicitly where a human clinician is non-negotiable, and make sure the "AI front door" routes underserved patients *to* care, not away from it.
6. **Measure the relationship, not just throughput.** If you deploy these tools, track patient trust, satisfaction, and continuity — the quiet costs of commoditization won't show up in efficiency metrics.

---

## Sources

> A clinician panel preferred ChatGPT's answers to real patient questions in 78.6% of evaluations, rating them empathetic or very empathetic 9.8× more often than physicians' answers (45.1% vs. 4.4%).
> [Ayers et al., *JAMA Internal Medicine*, 2023]

> AI chatbots scored higher on perceived empathy than human practitioners in text-based interactions (pooled SMD 0.87), an effect driven by GPT-4 and limited to text-only assessment.
> [Howcroft et al., *British Medical Bulletin*, 2025]

> Actual cancer patients rated AI chatbot responses to their questions as more empathetic than physician responses.
> [Chen et al., *npj Digital Medicine*, 2025]

> 60% of U.S. adults would be uncomfortable with their own provider relying on AI for diagnosis or treatment, and 57% expected AI to worsen the patient–provider relationship.
> [Pew Research Center, 2023]

> Disclosing AI use reduces trust in the discloser, an effect explained by lower perceived legitimacy and robust across framings.
> [Schilke & Reimann, *Organizational Behavior and Human Decision Processes*, 2025]

> Ambulatory clinician burnout fell from 51.9% to 38.8% after 30 days with an ambient AI scribe.
> [Olson et al., *JAMA Network Open*, 2025]

> A class action alleges a health system recorded 100,000+ patients via ambient AI without all-party consent and auto-inserted false consent statements into records.
> [Sharp HealthCare class action, 2025]

> LLM self-triage accuracy is moderate (57.8–76.0%), with some studies showing ChatGPT misses the urgency of roughly 4 in 10 true emergencies.
> [npj Digital Medicine, 2025]

### Full reference list

- Ayers, J.W., et al. "Comparing Physician and Artificial Intelligence Chatbot Responses to Patient Questions Posted to a Public Social Media Forum." *JAMA Internal Medicine* 183(6):589–596 (2023). https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2804309 — open-access PDF saved as `paper-ayers-2023.pdf`.
- Howcroft, A., Bennett-Weston, A., Khan, A., Griffiths, J., Gay, S., & Howick, J. "AI chatbots versus human healthcare professionals: a systematic review and meta-analysis of empathy in patient care." *British Medical Bulletin* 156(1):ldaf017 (2025). https://academic.oup.com/bmb/article/156/1/ldaf017/8293249 — paywalled; abstract in `sources.md`. (Preprint: https://www.medrxiv.org/content/10.1101/2025.06.09.25329258v1)
- Chen, D., Chauhan, K., Parsa, R., et al. "Patient perceptions of empathy in physician and artificial intelligence chatbot responses to patient questions about cancer." *npj Digital Medicine* (2025). doi:10.1038/s41746-025-01671-6. https://www.nature.com/articles/s41746-025-01671-6 — abstract in `sources.md`. (Chatbot was Claude-based, incl. a chain-of-thought variant.)
- Pew Research Center. "60% of Americans Would Be Uncomfortable With Provider Relying on AI in Their Own Health Care." (Feb 22, 2023). https://www.pewresearch.org/science/2023/02/22/60-of-americans-would-be-uncomfortable-with-provider-relying-on-ai-in-their-own-health-care/
- Pew Research Center. "Users of social media and AI chatbots for health information are more likely to say they are convenient than accurate." (survey conducted October 2025; published 2026). https://www.pewresearch.org/science/2026/04/07/users-of-social-media-and-ai-chatbots-for-health-information-are-more-likely-to-say-they-are-convenient-than-accurate/ — ~22% of U.S. adults use AI chatbots for health info at least sometimes; 32% of adults 18–29.
- Schilke, O., & Reimann, M. "The transparency dilemma: How AI disclosure erodes trust." *Organizational Behavior and Human Decision Processes* 188 (2025). https://www.sciencedirect.com/science/article/pii/S0749597825000172 — open-access author PDF saved as `paper-transparency-dilemma-2025.pdf`.
- Cavalier, J.S., Chowdhury, A., et al. "Ethics in Patient Preferences for Artificial Intelligence–Drafted Responses to Electronic Messages." *JAMA Network Open* (Mar 11, 2025). PMID 40067301. https://pmc.ncbi.nlm.nih.gov/articles/PMC11897835/ — >1,400 Duke patients; AI-drafted messages preferred by 0.30 points (5-pt scale); preference diminished but not erased on disclosure.
- Olson, K.D., Meeker, D., Troup, M., et al. "Use of Ambient AI Scribes to Reduce Administrative Burden and Professional Burnout." *JAMA Network Open* 8(10):e2534976 (2025). https://pmc.ncbi.nlm.nih.gov/articles/PMC12492056/ — the same multi-system QI study cited in deep-dive 05.
- Cohen, I.G. "Patient Consent and The Right to Notice and Explanation of AI Systems Used in Health Care." *Journal of Law, Medicine & Ethics* (2024). https://pmc.ncbi.nlm.nih.gov/articles/PMC12143229/
- Self-triage accuracy: "Accuracy of online symptom assessment applications, large language models, and laypeople for self-triage decisions." *npj Digital Medicine* (2025). https://www.nature.com/articles/s41746-025-01566-6 — open-access PDF saved as `paper-selftriage-npjdm-2025.pdf`.
- Self-triage (newer models): "Evaluation of Artificial Intelligence for Patient Self-Triage: Comparison of General-Purpose AI Platforms With the NHS 111 Online Symptom Checker." *Cureus* (2025). https://pmc.ncbi.nlm.nih.gov/articles/PMC12741861/
- Patient attitudes to ambient voice technology (pre-implementation survey, academic medical center, 2025). https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12699246/
- Sharp HealthCare ambient-AI recording class action coverage (2025). https://www.fisherphillips.com/en/news-insights/new-class-action-targets-healthcare-ai-recordings.html
- Topol, E. *Deep Medicine: How Artificial Intelligence Can Make Healthcare Human Again.* Basic Books (2019) — origin of the "gift of time" framing.

*Note on verification (updated 2026-05-21):* All bylines were confirmed against the primary articles — the empathy meta-analysis is **Howcroft et al.** (*BMB* 2025), the cancer-empathy study is **Chen et al.** (*npj Digital Medicine* 2025, Claude-based), and the ambient-scribe burnout study is **Olson et al.** (*JAMA Network Open* 2025, e2534976) — the same study cited in deep-dive 05 (an earlier draft mis-attributed these). The Duke disclosure experiment is now cited to its peer-reviewed publication (**Cavalier et al.**, *JAMA Network Open* 2025), and the Pew chatbot-usage figures to the primary Pew survey (conducted Oct 2025: 22% of adults, 32% of those 18–29). The Sharp HealthCare class action (filed Nov 26 2025; plaintiff Jose Saucedo; vendor Abridge) remains *unproven allegations*, cited only as a governance cautionary example.
