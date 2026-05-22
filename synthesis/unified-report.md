# AI in Medicine: A Synthesis for Medical Leaders

*Workshop evidence base — "AI for Medical Leaders" (FS26). This document integrates five research blocks (foundations, diagnostics & imaging, drug discovery/genomics/precision, clinical workflow & operations, ethics/regulation/governance) into one decision-oriented narrative for clinicians, department heads, and executives who are not AI specialists.*

---

## 1. Executive Summary

AI in medicine in 2026 is real, uneven, and frequently oversold — all at once. The honest one-line summary for a medical leader is this: **the capability is genuine and accelerating, but the clinical, operational, and governance work needed to turn capability into safe patient benefit is where most of the value — and most of the risk — actually lives.**

Three shifts define the moment. First, AI has moved from *narrow, single-task tools* (one model, one finding) to *foundation models* — large, general models trained on broad data that adapt to many tasks, including text (LLMs like Med-PaLM 2, Med-Gemini), pathology and radiology images, genomics, and the electronic health record itself. Second, the most credible scientific breakthrough of the era — AlphaFold's protein-structure prediction — won the 2024 Nobel Prize in Chemistry and has already changed how biology is done worldwide. Third, the clearest *deployable* wins today are mundane but valuable: ambient documentation that measurably reduces clinician burnout, and a handful of prospectively validated diagnostic tools.

But the recurring lesson across every block is a gap between the headline and the bedside. Language models that score 84–90% on medical exams drop to 45–69% on clinical-competence tasks and 40–50% on safety tasks. About 80% of FDA-cleared AI devices are in radiology, yet "cleared" almost always means "matched a predicate on retrospective data," not "improved patient outcomes." No AI-discovered drug has yet been approved, and several flagship programs failed in Phase 2. The most widely deployed sepsis-prediction model performed far worse in independent validation than its vendor claimed. And generative tools introduce genuinely new failure modes — hallucination, overconfidence, sycophancy, adversarial fragility, and amplified bias — precisely where decisions touch patients.

For leaders, the implication is not "wait" and not "buy everything." It is to **match deployment to evidence**. Adopt confidently where prospective, external, outcomes-grade evidence exists (ambient scribes; diabetic-retinopathy screening; AI-supported mammography; AI-ECG; protein-structure and variant-interpretation tools for research). Pilot carefully where evidence is thinner (clinical decision support, operations, inbox drafting). And govern everything as a *lifecycle* — with local validation, human-in-the-loop accountability, subgroup-equity monitoring, version tracking, and a committee with the authority to pull a tool — because an AI system is not a static drug with a fixed label; it drifts, it can be updated after purchase, and its biases surface only when you look for them. The organizations that win will be the ones that invest as much in validation, integration, and change management as in the technology itself.

The hardest questions, though, are not about the technology but about **people and institutions**. The reassuring finding is that AI so far automates *tasks, not jobs* — a decade after "stop training radiologists," the workforce grew and faces a shortage; the unsettling one is an early **deskilling** signal, with endoscopists' unaided cancer-detection rate falling after routine AI use. AI can even draft communication that patients rate as *more empathetic* than physicians', yet ~60% of patients are uncomfortable with AI in their own care and trust dips when its use is disclosed. At the institution level, adoption is racing ahead of proof: **no audited, system-scale ROI exists yet**, and most quoted savings are consultancy models. The throughline is the same — the value and the risk are organizational, not technical — which is why the day ends with a hands-on **vendor-evaluation toolkit** that turns all of this into a procurement decision.

---

## 2. A Connected Narrative

### From narrow tools to foundation models (Foundations)

Everything downstream rests on one conceptual shift. Until roughly 2022, medical AI meant bespoke classifiers, each trained to spot one thing. Today the field is built on **foundation models**: large neural networks trained on broad data in a self-supervised way, then adapted to many tasks with little extra labeling. Three terms recur — *LLMs* (text generators like ChatGPT, Gemini, Claude), *generative AI* (anything that produces new content), and *multimodal AI* (models that read images, notes, and labs together, mirroring how clinicians actually reason). The blueprint for medicine is "generalist medical AI" (Moor et al., *Nature*, 2023), and concrete medical foundation models now span text (Med-PaLM 2, Med-Gemini), pathology (Virchow), genomics (Evo 2), and the EHR.

The capability is peer-reviewed, not marketing: AMIE, a diagnostic-dialogue LLM, was rated superior or non-inferior to primary care physicians across most axes in a randomized study — but in a *simulated, text-only* setting. That caveat is the through-line of the entire day: capability is real; *clinical value requires proof on real patients*. The frontier is now moving toward reasoning models (that "think" in steps) and agents (that plan and execute multi-step tasks), which raise both the upside and the risk surface.

### Where AI is most clinically mature (Diagnostics & Imaging)

Diagnostics is AI's deepest track record and most regulated arena. The strongest evidence anywhere is the **MASAI** trial in Sweden: a prospective, population-based RCT of 105,000+ women in which AI-supported mammography reading detected ~29% more cancers without raising false positives, while cutting radiologist screen-reading workload by ~44%, and ultimately met its interval-cancer endpoint. Other prospectively validated wins: **LumineticsCore** (the first autonomous diagnostic AI, for diabetic retinopathy, with real-world equity gains), **EAGLE** and **EchoNet-RCT** in cardiology (AI-ECG and echo assessment matching or beating humans in randomized data).

But the gradient is steep. Pathology foundation models (Virchow, UNI) show strong *retrospective* generalization yet lack prospective validation. Dermatology classifiers that beat dermatologists in contests underperform in the real world and underrepresent darker skin tones. And the field's signature failure modes appear here first: **distribution shift** (specificity drops up to ~24 points on outside data), **automation bias** (a wrong AI suggestion dropped experienced radiologists' accuracy from ~82% to ~46%), and the blunt fact that **"cleared" ≠ "outcomes-proven."** These failure modes make the *interface* a first-class safety concern: how AI advice is shown — the explanation type, whether calibrated confidence is displayed, and *when* in the workflow it appears — determines whether the human–AI team beats either alone, and "explanations" are no cure (saliency highlights failed to undo the harm of a biased model in a 457-clinician study). Designing and human-factors-testing the interaction is itself part of safe deployment.

### A two-speed revolution (Drug Discovery, Genomics & Precision Medicine)

Here the picture is explicitly *two-speed*. In the **science of biology**, AI has already won: AlphaFold solved a 50-year protein-structure problem (2024 Nobel Prize), AlphaFold 3 extended this to molecular interactions, and generative tools (RFdiffusion, AlphaProteo) now design new proteins and even antibodies to order. In genomics, AlphaMissense reclassified ~89% of all possible human missense variants — a tangible win for variant interpretation, though still a *prioritization aid, not a diagnosis*.

In the **business of making a drug a patient can take**, the payoff is unproven. The first end-to-end AI-discovered-and-designed drug (rentosertib for IPF) reported positive *Phase 2a* data in 2025 — a genuine proof-of-concept but small and early. Industry-wide data show AI roughly doubles Phase 1 success (better molecule quality) but does *not* improve Phase 2 efficacy. As of late 2025, **no AI-discovered drug is FDA-approved**, and BenevolentAI and Exscientia saw flagship failures. Precision medicine (multi-omics stratification, digital twins for trial control arms) is real but bounded — "personalize everything" remains aspirational.

### The quiet, near-term payoff (Clinical Workflow & Operations)

The most consequential *near-term* effect is not a diagnostic moonshot — it is how clinicians spend their hours. **Ambient documentation scribes** have the strongest real-world evidence: Kaiser Permanente logged 2.5M+ uses by ~7,260 physicians, saving ~15,000–16,000 documentation hours; a 6-system study cut ambulatory burnout from 51.9% to 38.8%. The benefit is real but driven by reduced after-hours work and cognitive load, not dramatic per-note speedups — and scribes hallucinate (including fabricated exam findings), so edit-before-sign is mandatory.

Two contrasting lessons frame the rest. On clinical decision support, an RCT found that handing physicians GPT-4 *did not* improve their diagnostic accuracy even though the model alone outscored them — capability does not transfer without workflow design. And the canonical cautionary tale is the **Epic Sepsis Model**: deployed widely, then found in independent validation to have AUC 0.63 (vs. claimed 0.76–0.83) and ~33% sensitivity, drowning clinicians in alerts. Its mirror image, **TREWS**, cut sepsis mortality — but only because clinicians acted on the alerts. **Outcomes come from the sociotechnical system, not the model.**

### Augmentation, not replacement — but watch deskilling (The Future of Practitioners)

The fear that AI will replace clinicians is, so far, contradicted by the best base rate we have: a decade after Geoffrey Hinton said we should "stop training radiologists," the U.S. radiologist workforce *grew* and now faces a shortage with rising demand and pay. AI automates *tasks*, not *jobs*. The genuinely new worry runs the other way — **deskilling**: in a 2025 multicentre study, experienced endoscopists' unaided adenoma detection fell from 28.4% to 22.4% after routine AI assistance — the first real-world signal that the tool may erode the unaided baseline (one observational study: credible enough to manage, not settled). The clinician's role migrates toward judgment, communication, and *supervising the machine* — yet >75% of students report no formal AI training. Plan for task redistribution, fund AI literacy, and deliberately preserve "AI-off" practice so skills don't silently decay.

### The relationship at the center of medicine (Doctor–Patient Relationship)

AI now touches the clinical relationship from three directions — it drafts the messages patients read, sits in the exam room as an ambient scribe, and answers patients' questions before they arrive. The surprise in the data: clinician panels, and even actual cancer patients, rate AI-drafted replies as *more empathetic* than physicians' — but only in **text**, judged by proxies, with length confounding warmth, so the honest reading is "AI can write text that *reads* as empathetic," not "AI out-cares your doctor." Against this, ~60% of Americans are uncomfortable with AI in their own care, and trust *drops* when AI use is disclosed — a structural "transparency dilemma," now colliding with new disclosure laws and a class action alleging non-consented ambient recording. The leader's task is *how* to disclose (paired with clear human accountability), where to keep a human, and to measure trust and continuity — not just throughput.

### Adoption is outrunning proof (Hospitals & Health Systems)

At the institution level, ~75% of U.S. health systems now report using AI, but the financial case is far softer than the adoption curve: the headline macro savings ($60–120B/yr) are consultancy *models*, system "wins" are largely self-reported, and **no audited, peer-reviewed demonstration of system-scale ROI yet exists**. The best-evidenced wins are administrative (documentation, capacity/flow); workforce impact is reskilling in a labor-short sector, not layoffs; and 60–80% of true cost is integration, training, change management, and monitoring — the parts vendors don't quote. The "AI front door" can widen access or harden a two-tier system. The repeated lesson: outcomes come from the sociotechnical system and governance, so the institution must stand up a governance committee, local validation, and monitoring *before* it scales.

### What leaders must govern (Ethics, Safety, Regulation & Governance)

This is where accountability lands on medical leaders, not data scientists. **Bias** is the first duty: Obermeyer et al. showed a care-management algorithm covering ~200M people was racially biased because it used cost as a proxy for need; LLMs steer identical cases toward different care based on demographic labels alone. Bias is invisible at the accuracy headline and surfaces only on stratified, post-deployment monitoring.

**Validation** must be external and prospective (reporting standards TRIPOD+AI and DECIDE-AI are fast credibility filters), because models decay silently as populations and lab assays shift. **Regulation** is unsettled: the FDA's Predetermined Change Control Plan (PCCP) means a cleared model can legitimately change after you buy it; the EU AI Act layers high-risk duties onto CE/MDR marking with timelines in flux; and no generative-AI mental-health device was FDA-approved as of late 2025. **Privacy, liability, and trust** round out the duties — with the legal standard shifting toward "reasonable care," meaning both *not using* and *over-relying on* AI can create exposure. The practical answer is a standing **AI governance committee** with an inventory, adoption gates, monitoring requirements, and the authority to pull a tool.

---

## 3. Cross-Cutting Themes

Seven patterns recur in every block and should anchor every adoption decision:

- **The benchmark-vs-bedside gap.** Exam scores, AUCs, and contest wins are *capability* signals, not *readiness* signals. LLMs drop 30+ points from exams to clinical-competence tasks; dermatology and lung-nodule models fade outside their training distribution; AI-discovered drugs ace Phase 1 but not Phase 2. Treat headline numbers as marketing until proven otherwise.
- **The primacy of prospective and external validation.** The most trustworthy results in the entire evidence base are the prospective/randomized ones (MASAI, EAGLE, EchoNet-RCT, LumineticsCore, TREWS). Retrospective accuracy does not predict performance on *your* patients, *your* scanners, *your* workflow. Local validation before go-live is non-negotiable.
- **Equity and bias as a governance requirement.** From the pulse oximeter to care-management algorithms to LLM demographic steering, bias is structural and invisible "on average." Subgroup-stratified performance and ongoing monitoring are mandatory, not optional.
- **Human-in-the-loop.** Scribes hallucinate, coding AI is sub-50% alone, chatbots overprescribe, LLMs are overconfident and adversarially fragile. Current evidence justifies *augmentation* with clinician verification and clear accountability — not autonomy (with narrow, heavily validated exceptions like diabetic-retinopathy screening).
- **Change management and the sociotechnical system.** The Epic/TREWS contrast and the GPT-4 decision-support RCT make the point bluntly: outcomes come from integration, training, and clinician response — not the algorithm. Budget for the workflow, not just the license.
- **"Cleared ≠ outcomes-proven" and "lifecycle, not purchase."** Regulatory clearance reflects the manufacturer's claimed use on a predicate, not benefit in your setting; PCCPs let models change after purchase; performance drifts silently. Governance is a continuous process.
- **Augmentation over replacement — and protect the human core.** AI automates tasks, not jobs (the radiology decade is the base rate), but it can quietly *deskill* clinicians and commoditize the doctor–patient relationship. Capture the productivity *and* defend the unaided skill and the human connection — direct the "gift of time" toward patients, not only throughput.
- **Design the interaction, not just the model.** Whether AI helps or harms a clinician depends on *how it is presented* — explanation type, calibrated confidence, deferral on hard cases, and who-goes-first — and on whether clinicians reach *appropriate reliance* (neither ignoring correct AI nor following wrong AI). Explanations are not a safety control; require human-factors / reader testing, including on cases where the AI is wrong (deep-dive 08).

---

## 4. Signal vs. Hype

| Status | What it covers | Why |
|---|---|---|
| **Proven (signal)** | AlphaFold protein-structure prediction & design (Nobel 2024); AI-supported mammography (MASAI RCT); autonomous diabetic-retinopathy screening (LumineticsCore); AI-ECG / echo (EAGLE, EchoNet-RCT); ambient documentation reducing burnout (Kaiser, 6-system study); AlphaMissense for variant prioritization | Prospective/randomized clinical evidence, large-scale real-world deployment, or undisputed scientific validation |
| **Emerging (watch & pilot)** | Pathology/radiology foundation models (Virchow, UNI, CheXagent); conversational diagnostic AI (AMIE); LLM clinical decision support & inbox drafting; AI command centers & revenue-cycle automation; digital twins for trial control arms; multi-omics stratification; agentic/reasoning systems; AI-drafted patient messaging; AI "front doors"/navigation & capacity command centers (self-reported ROI); a dedicated clinical-AI oversight role; human–AI teaming / appropriate-reliance interface design (explanation type, confidence/deferral, who-goes-first) | Strong retrospective results or promising but mostly simulated/single-site/case-study/self-reported evidence; value depends on integration and local validation |
| **Overstated (hype)** | "AI-discovered" as a quality stamp (no approved drug; Phase 2 unchanged); LLM exam scores as proof of clinical readiness; autonomous dermatology apps; "individual digital-twin treatment selection"; "personalize everything"; plug-and-play decision support that lifts clinician performance without workflow design; "AI will replace radiologists/clinicians" and headcount-cut business cases; "AI is more empathetic than your doctor" (text-only, proxy-rated); consultancy macro-savings or self-reported wins treated as audited system-scale ROI; saliency / XAI "explanations" as a fix for over-reliance or biased models | Benchmark/marketing claims that outrun prospective evidence, ignore distribution shift, or assume capability transfers automatically to the bedside |

---

## 5. Recommendations & Questions for Leaders

**Actions**
1. **Match deployment to the evidence tier.** Adopt confidently where prospective/outcomes evidence exists; pilot narrowly (with pre-specified metrics) where it is case-study or simulated grade.
2. **Require local external validation before go-live** for any predictive, triage, or diagnostic model — plus subgroup, calibration, and alert-PPV data. Treat alert fatigue as a patient-safety metric.
3. **Keep a human in the loop and fix accountability.** Edit-before-sign for documentation; clinician override and a documented reason for following/overriding any recommendation; no vendor accepts clinical liability.
4. **Stand up an AI governance committee with teeth** — clinical, IT, legal/compliance, equity, security, and patient representation — owning a live inventory (tool, version, intended use, owner), adoption gates, monitoring, and rollback authority. Use existing frameworks (WHO guidance, CHAI model cards, TRIPOD+AI, DECIDE-AI).
5. **Govern AI as a lifecycle.** Budget and staff for continuous monitoring, drift detection, and version tracking (PCCPs mean models change after purchase). Monitor subgroup equity and upcoding/compliance from day one.
6. **Invest in change management.** The larger cost is usually integration, training, and workflow redesign — and addressing realistic fears of deskilling and over-reliance.
7. **Treat generative/LLM tools as the highest-uncertainty category** and scope them conservatively, with provenance/fact-checking and tight human control.
8. **Protect against deskilling and defend the relationship.** Build periodic "AI-off" practice and skills audits, fund AI literacy for clinicians *and* faculty, design patient-facing AI disclosure paired with a clear human-accountability statement, and measure patient trust and continuity — not only throughput.
9. **Plan workforce around redeployment, not layoffs**, and budget the full total cost of ownership (integration, training, change management, monitoring — often 60–80% of the real cost), not the license price. Treat vendor and consultancy ROI as unproven until validated locally.
10. **Run every AI purchase through the vendor-evaluation toolkit.** Score each offer on the 11-dimension scorecard (evidence tier, regulatory status/PCCP, local validation, subgroup equity, integration, monitoring/lifecycle, data/IP, liability, total cost, vendor viability, and AI presentation & reliance design) to an explicit Adopt / Pilot / Decline decision — see `toolkit/vendor-evaluation/`.
11. **Validate the interaction, not just the model.** Require human-factors / reader testing of how AI output is presented — explanation type, calibrated confidence/deferral, and workflow placement — *including on cases where the AI is wrong*; saliency "highlights" are not a safety control (deep-dive 08).

**Questions to carry into procurement and governance**
- Was the model validated *prospectively* and *externally*, on patients like ours? Show the evidence tier, not just an AUC.
- What outcome did it actually predict, and what proxies were used? Show subgroup performance by race, sex, age, and language.
- What is the exact regulatory status and *cleared intended use* — and is there a PCCP that lets the model change without re-clearance?
- Is our patient data used to train your models? Can we contractually prohibit it? What are your breach and indemnification terms?
- What is the post-deployment monitoring plan — named owners, metrics, drift thresholds, and a rollback trigger?
- For drug/biotech partners: what is the *actual* trial data and the human genetic evidence for the target — not the "AI-discovered" label?
- How is the AI's output presented (explanation type, confidence, *when* in the workflow), and was that tested with clinicians — including on cases where the AI is *wrong*?

---

## 6. Draft Workshop Agenda (one full day)

*With blocks 06–08 and the vendor-evaluation capstone added, the content now fills a full day (~09:00–17:30). If time is tight, blocks 03 and 08 compress to lightning sessions, or the material splits cleanly into a 1.5-day format.*

| Time | Session | Block | Focus |
|---|---|---|---|
| 09:00–09:15 | Welcome & framing | — | Why leaders own this; the through-line: capability vs. clinical value |
| 09:15–10:00 | What modern AI actually is | 01 | Foundation models, LLMs, multimodal/generative; reasoning & agents; benchmark-vs-bedside |
| 10:00–10:45 | Diagnostics & imaging | 02 | MASAI, retinopathy, AI-ECG; automation bias; designing for human–AI teamwork (deep-dive 08); "cleared ≠ proven" |
| 10:45–11:00 | Break | — | |
| 11:00–11:40 | Discovery, genomics & precision medicine | 03 | AlphaFold/Nobel; the two-speed reality; "AI-discovered" ≠ quality stamp |
| 11:40–12:30 | Clinical workflow & operations | 04 | Ambient scribes (near-term ROI); decision support; the Epic/TREWS lesson |
| 12:30–13:30 | Lunch | — | |
| 13:30–14:15 | The future of the profession | 06 | Augmentation vs. replacement; the deskilling signal; the changing role; education |
| 14:15–15:00 | The doctor–patient relationship | 07 | The empathy paradox; trust & disclosure; the "third party in the room" |
| 15:00–15:15 | Break | — | |
| 15:15–15:55 | Hospitals & health systems | 08 | Workforce, operations at scale, the ROI question, the AI front door |
| 15:55–16:35 | Ethics, safety, regulation & governance | 05 | Bias, validation standards, FDA/EU AI Act; building a governance committee |
| 16:35–17:20 | Capstone: choosing & evaluating vendor AI | Toolkit | The 11-dimension scorecard (incl. AI-presentation/reliance design) + the "SepsisSentinel AI" exercise; signal-vs-hype triage |
| 17:20–17:30 | Close & commitments | — | Each leader's first governance/adoption action |

---

## Sources

- [On the Opportunities and Risks of Foundation Models — Stanford CRFM/HAI, 2021](https://arxiv.org/abs/2108.07258)
- [Foundation models for generalist medical artificial intelligence (Moor et al.) — Nature, 2023](https://www.nature.com/articles/s41586-023-05881-4)
- [Toward expert-level medical question answering with large language models (Med-PaLM 2) — Nature Medicine, 2024/2025](https://www.nature.com/articles/s41591-024-03423-7)
- [Capabilities of Gemini Models in Medicine (Med-Gemini) — arXiv, 2024](https://arxiv.org/abs/2404.18416)
- [A foundation model for clinical-grade computational pathology and rare cancers detection (Virchow) — Nature Medicine, 2024](https://www.nature.com/articles/s41591-024-03141-0)
- [Towards conversational diagnostic artificial intelligence (AMIE) — Nature, 2025](https://www.nature.com/articles/s41586-025-08866-7)
- [Generative artificial intelligence in medicine — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03983-2)
- [Knowledge-Practice Performance Gap in Clinical Large Language Models — Journal of Medical Internet Research, 2025](https://www.jmir.org/2025/1/e84120)
- [A framework to assess clinical safety and hallucination rates of LLMs for medical text summarisation — npj Digital Medicine, 2025](https://www.nature.com/articles/s41746-025-01670-7)
- [LLMs are highly vulnerable to adversarial hallucination attacks in clinical decision support — Communications Medicine, 2025](https://www.nature.com/articles/s43856-025-01021-3)
- [Eric Topol: AI Will Usher In a Whole New Era in Medicine — HCI Innovation Group, 2024](https://www.hcinnovationgroup.com/imaging/article/55246755/eric-topol-ai-will-usher-in-a-whole-new-era-in-medicine)
- [MASAI full RCT results — The Lancet, 2025/2026](https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(25)02464-X/abstract)
- [MASAI screening performance — Lancet Digital Health, 2024](https://www.thelancet.com/journals/landig/article/PIIS2589-7500(24)00267-X/fulltext)
- [MASAI clinical safety analysis — Lancet Oncology, 2023](https://www.thelancet.com/journals/lanonc/article/PIIS1470-2045(23)00298-X/abstract)
- [IDx-DR pivotal trial / first autonomous AI clearance — Digital Diagnostics / npj Digital Medicine](https://www.digitaldiagnostics.com/pivotal-trial-results-behind-the-fdas-first-ever-clearance-of-an-autonomous-ai-diagnostic-system-published-in-nature-digital-medicine/)
- [Autonomous AI access & equity (Johns Hopkins) — PMC, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11263546/)
- [EAGLE AI-ECG trial — Nature Medicine, 2021](https://newsnetwork.mayoclinic.org/discussion/trial-demonstrates-early-ai-guided-detection-of-heart-disease-in-routine-practice/)
- [EchoNet-RCT sonographer vs AI — Nature, 2023](https://www.nature.com/articles/s41586-023-05947-3)
- [Automation bias in mammography — Radiology, 2023](https://pubs.rsna.org/doi/full/10.1148/radiol.222176)
- [Generalizability of AI in radiology: systematic review — PMC, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12689012/)
- [Radiology maintains FDA AI lead — The Imaging Wire, 2026](https://theimagingwire.com/2026/03/11/numbers-from-the-fda-show-radiology-is-maintaining-its-lead/)
- [The Nobel Prize in Chemistry 2024 — NobelPrize.org, 2024](https://www.nobelprize.org/prizes/chemistry/2024/press-release/)
- [Accurate structure prediction of biomolecular interactions with AlphaFold 3 — Nature, 2024](https://www.nature.com/articles/s41586-024-07487-w)
- [De novo design of protein structure and function with RFdiffusion — Nature, 2023](https://www.nature.com/articles/s41586-023-06415-8)
- [A generative AI-discovered TNIK inhibitor for IPF: a randomized phase 2a trial (rentosertib) — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03743-2)
- [How successful are AI-discovered drugs in clinical trials? (BCG) — Drug Discovery Today, 2024](https://www.sciencedirect.com/science/article/pii/S135964462400134X)
- [AI approaches for the discovery and validation of drug targets — PMC, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11383977/)
- [Accurate proteome-wide missense variant effect prediction with AlphaMissense — Science, 2023](https://www.science.org/doi/10.1126/science.adg7492)
- [Genome modelling and design across all domains of life with Evo 2 — Nature, 2026](https://www.nature.com/articles/s41586-026-10176-5)
- [Enhancing randomized clinical trials with digital twins — npj Systems Biology and Applications, 2025](https://www.nature.com/articles/s41540-025-00592-0)
- [Ambient AI Scribes: Learnings after 1 Year and over 2.5 Million Uses — NEJM Catalyst, 2025](https://catalyst.nejm.org/doi/full/10.1056/CAT.25.0040)
- [Use of Ambient AI Scribes to Reduce Administrative Burden and Professional Burnout — JAMA Network Open, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12492056/)
- [Assessing the quality of AI-generated clinical notes — Frontiers in Artificial Intelligence, 2025](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1691499/full)
- [Large Language Model Influence on Diagnostic Reasoning: A Randomized Clinical Trial — JAMA Network Open, 2024](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2825395)
- [GPT-4 Assistance for Physician Performance (Management Reasoning RCT) — Nature Medicine, 2025](https://www.nature.com/articles/s41591-024-03456-y)
- [External Validation of the Epic Sepsis Model — JAMA Internal Medicine, 2021](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307)
- [Prospective, Multi-Site Study of the TREWS ML Early Warning System for Sepsis — Nature Medicine, 2022](https://www.nature.com/articles/s41591-022-01894-0)
- [Quality, safety and disparity of an AI chatbot in managing chronic diseases — npj Digital Medicine, 2025](https://www.nature.com/articles/s41746-025-01956-w)
- [Dissecting racial bias in an algorithm used to manage the health of populations (Obermeyer) — Science, 2019](https://www.science.org/doi/10.1126/science.aax2342)
- [Racial Bias in Pulse Oximetry Measurement (Sjoding et al.) — NEJM, 2020](https://www.nejm.org/doi/full/10.1056/NEJMc2029240)
- [Sociodemographic biases in medical decision making by large language models — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03626-6)
- [TRIPOD+AI statement — BMJ, 2024](https://pubmed.ncbi.nlm.nih.gov/38636956/)
- [Reporting Guidelines for AI Studies in Healthcare (incl. DECIDE-AI) — PMC, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11306008/)
- [Detecting and Remediating Harmful Data Shifts for Clinical AI — PMC, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12138723/)
- [FDA Final Guidance on Predetermined Change Control Plans for AI-Enabled Devices — McDermott+, 2025](https://www.mcdermottplus.com/insights/fda-issues-final-guidance-on-predetermined-change-control-plans-for-ai-enabled-devices/)
- [FDA Digital Health Advisory Committee on generative AI mental health devices — FDA, 2025](https://www.fda.gov/advisory-committees/advisory-committee-calendar/november-6-2025-digital-health-advisory-committee-meeting-announcement-11062025)
- [EU AI Act | Shaping Europe's digital future — European Commission, 2024](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- [A New Legal Standard for Medical Malpractice (ALI) — JAMA, 2025](https://www.ali.org/news/articles/new-legal-standard-medical-malpractice)
- [WHO ethics and governance guidance for large multi-modal models — WHO, 2024](https://www.who.int/publications/i/item/9789240084759)
- [CHAI Assurance Lab Certification and 'Nutrition Label' for Health AI — CHAI, 2024](https://www.chai.org/blog/chai-advances-assurance-lab-certification-and-nutrition-label-for-health-ai)

### Blocks 06–08 (practitioners, relationship, hospitals) & the vendor-evaluation toolkit

- [Endoscopist deskilling risk after exposure to AI in colonoscopy (Budzyń et al.) — The Lancet Gastroenterology & Hepatology, 2025](https://www.thelancet.com/journals/langas/article/PIIS2468-1253(25)00133-5/abstract)
- [A decade after the "Godfather of AI" said radiologists were obsolete… (radiology workforce) — Fortune, 2026](https://fortune.com/2026/05/04/godfather-of-ai-geoffrey-hinton-radiologists-future-of-work-tech-ai-job-anxiety/)
- [Clinical artificial intelligence—the case for a new physician role (Mahajan & Bates) — The Lancet Regional Health – Americas, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12595013/)
- [Comparing Physician and AI Chatbot Responses to Patient Questions (Ayers et al.) — JAMA Internal Medicine, 2023](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2804309)
- [AI chatbots versus human healthcare professionals: empathy meta-analysis (Howcroft et al.) — British Medical Bulletin, 2025](https://academic.oup.com/bmb/article/156/1/ldaf017/8293249)
- [Patient perceptions of empathy in physician vs AI chatbot responses about cancer (Chen et al.) — npj Digital Medicine, 2025](https://www.nature.com/articles/s41746-025-01671-6)
- [60% of Americans Would Be Uncomfortable With Provider Relying on AI in Their Own Health Care — Pew Research Center, 2023](https://www.pewresearch.org/science/2023/02/22/60-of-americans-would-be-uncomfortable-with-provider-relying-on-ai-in-their-own-health-care/)
- [Users of social media and AI chatbots for health information… (usage; Oct 2025 survey) — Pew Research Center, 2026](https://www.pewresearch.org/science/2026/04/07/users-of-social-media-and-ai-chatbots-for-health-information-are-more-likely-to-say-they-are-convenient-than-accurate/)
- [Ethics in Patient Preferences for AI-Drafted Responses to Electronic Messages (Cavalier et al.) — JAMA Network Open, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC11897835/)
- [The transparency dilemma: How AI disclosure erodes trust (Schilke & Reimann) — Org. Behavior and Human Decision Processes, 2025](https://www.sciencedirect.com/science/article/pii/S0749597825000172)
- [New Class Action Targets Healthcare AI Recordings (Sharp HealthCare) — Fisher Phillips, 2025](https://www.fisherphillips.com/en/news-insights/new-class-action-targets-healthcare-ai-recordings.html)
- [Use of Ambient AI Scribes to Reduce Administrative Burden and Professional Burnout (Olson et al.) — JAMA Network Open, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12492056/)
- [Accuracy of online symptom assessment, LLMs, and laypeople for self-triage — npj Digital Medicine, 2025](https://www.nature.com/articles/s41746-025-01566-6)
- [2025: The State of AI in Healthcare — Menlo Ventures, 2025](https://menlovc.com/perspective/2025-the-state-of-ai-in-healthcare/)
- [Generative AI in healthcare: current trends and future outlook (modeled savings) — McKinsey, 2023–2024](https://www.mckinsey.com/industries/healthcare/our-insights/generative-ai-in-healthcare-current-trends-and-future-outlook)
- [Hospital Capacity Command Centers: A Benchmarking Survey (Franklin et al.) — Joint Commission Journal on Quality and Patient Safety, 2023](https://www.sciencedirect.com/science/article/abs/pii/S1553725023000211)
- [AI and digital health equity: a post-pandemic evidence synthesis — Frontiers in Digital Health, 2026](https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2026.1785700/full)
- [FUTURE-AI: international consensus guideline for trustworthy AI in healthcare — BMJ, 2024/2025](https://www.bmj.com/content/388/bmj-2024-081554)
- [ONC HTI-1 Final Rule (algorithm / predictive DSI transparency) — HealthIT.gov, 2024](https://www.healthit.gov/topic/laws-regulation-and-policy/health-data-technology-and-interoperability-certification-program)

### Deep dives — human–AI teaming (design) & automation bias (failure mode)

- [Care to Explain? AI Explanation Types Differentially Impact Chest Radiograph Diagnostic Performance and Physician Trust in AI (Prinster et al.) — Radiology, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11605106/)
- [Measuring the Impact of AI in the Diagnosis of Hospitalized Patients (Jabbour et al.; saliency did not mitigate biased AI) — JAMA, 2023](https://jamanetwork.com/journals/jama/fullarticle/2812615)
- [Enhancing the reliability and accuracy of AI-enabled diagnosis via complementarity-driven deferral to clinicians, CoDoC (Dvijotham et al.) — Nature Medicine, 2023](https://www.nature.com/articles/s41591-023-02437-x)
- [Do as AI say: susceptibility in deployment of clinical decision-aids (Gaube et al.) — npj Digital Medicine, 2021](https://www.nature.com/articles/s41746-021-00385-9)
- [Who Goes First? Influences of Human-AI Workflow on Decision Making in Clinical Imaging (Fogliato et al.) — ACM FAccT, 2022](https://dl.acm.org/doi/10.1145/3531146.3533193)
- [To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI (Buçinca et al.) — CSCW, 2021](https://dl.acm.org/doi/10.1145/3449287)
- [Does the Whole Exceed its Parts? The Effect of AI Explanations on Complementary Team Performance (Bansal et al.) — CHI, 2021](https://dl.acm.org/doi/10.1145/3411764.3445717)
- [Guidelines for Human-AI Interaction (Amershi et al.) — CHI, 2019](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/)
- [Automation Bias in Mammography: The Impact of AI BI-RADS Suggestions on Reader Performance (Dratsch et al.) — Radiology, 2023](https://pubs.rsna.org/doi/full/10.1148/radiol.222176)
