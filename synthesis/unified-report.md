# AI in Medicine: A Synthesis for Medical Leaders

*Workshop evidence base — "AI for Medical Leaders" (FS26). This document integrates five research blocks (foundations, diagnostics & imaging, drug discovery/genomics/precision, clinical workflow & operations, ethics/regulation/governance) into one decision-oriented narrative for clinicians, department heads, and executives who are not AI specialists.*

---

## 1. Executive Summary

AI in medicine in 2026 is real, uneven, and frequently oversold — all at once. The honest one-line summary for a medical leader is this: **the capability is genuine and accelerating, but the clinical, operational, and governance work needed to turn capability into safe patient benefit is where most of the value — and most of the risk — actually lives.**

Three shifts define the moment. First, AI has moved from *narrow, single-task tools* (one model, one finding) to *foundation models* — large, general models trained on broad data that adapt to many tasks, including text (LLMs like Med-PaLM 2, Med-Gemini), pathology and radiology images, genomics, and the electronic health record itself. Second, the most credible scientific breakthrough of the era — AlphaFold's protein-structure prediction — won the 2024 Nobel Prize in Chemistry and has already changed how biology is done worldwide. Third, the clearest *deployable* wins today are mundane but valuable: ambient documentation that measurably reduces clinician burnout, and a handful of prospectively validated diagnostic tools.

But the recurring lesson across every block is a gap between the headline and the bedside. Language models that score 84–90% on medical exams drop to 45–69% on clinical-competence tasks and 40–50% on safety tasks. About 80% of FDA-cleared AI devices are in radiology, yet "cleared" almost always means "matched a predicate on retrospective data," not "improved patient outcomes." No AI-discovered drug has yet been approved, and several flagship programs failed in Phase 2. The most widely deployed sepsis-prediction model performed far worse in independent validation than its vendor claimed. And generative tools introduce genuinely new failure modes — hallucination, overconfidence, sycophancy, adversarial fragility, and amplified bias — precisely where decisions touch patients.

For leaders, the implication is not "wait" and not "buy everything." It is to **match deployment to evidence**. Adopt confidently where prospective, external, outcomes-grade evidence exists (ambient scribes; diabetic-retinopathy screening; AI-supported mammography; AI-ECG; protein-structure and variant-interpretation tools for research). Pilot carefully where evidence is thinner (clinical decision support, operations, inbox drafting). And govern everything as a *lifecycle* — with local validation, human-in-the-loop accountability, subgroup-equity monitoring, version tracking, and a committee with the authority to pull a tool — because an AI system is not a static drug with a fixed label; it drifts, it can be updated after purchase, and its biases surface only when you look for them. The organizations that win will be the ones that invest as much in validation, integration, and change management as in the technology itself.

---

## 2. A Connected Narrative

### From narrow tools to foundation models (Foundations)

Everything downstream rests on one conceptual shift. Until roughly 2022, medical AI meant bespoke classifiers, each trained to spot one thing. Today the field is built on **foundation models**: large neural networks trained on broad data in a self-supervised way, then adapted to many tasks with little extra labeling. Three terms recur — *LLMs* (text generators like ChatGPT, Gemini, Claude), *generative AI* (anything that produces new content), and *multimodal AI* (models that read images, notes, and labs together, mirroring how clinicians actually reason). The blueprint for medicine is "generalist medical AI" (Moor et al., *Nature*, 2023), and concrete medical foundation models now span text (Med-PaLM 2, Med-Gemini), pathology (Virchow), genomics (Evo 2), and the EHR.

The capability is peer-reviewed, not marketing: AMIE, a diagnostic-dialogue LLM, was rated superior or non-inferior to primary care physicians across most axes in a randomized study — but in a *simulated, text-only* setting. That caveat is the through-line of the entire day: capability is real; *clinical value requires proof on real patients*. The frontier is now moving toward reasoning models (that "think" in steps) and agents (that plan and execute multi-step tasks), which raise both the upside and the risk surface.

### Where AI is most clinically mature (Diagnostics & Imaging)

Diagnostics is AI's deepest track record and most regulated arena. The strongest evidence anywhere is the **MASAI** trial in Sweden: a prospective, population-based RCT of 105,000+ women in which AI-supported mammography reading detected ~29% more cancers without raising false positives, while cutting radiologist screen-reading workload by ~44%, and ultimately met its interval-cancer endpoint. Other prospectively validated wins: **LumineticsCore** (the first autonomous diagnostic AI, for diabetic retinopathy, with real-world equity gains), **EAGLE** and **EchoNet-RCT** in cardiology (AI-ECG and echo assessment matching or beating humans in randomized data).

But the gradient is steep. Pathology foundation models (Virchow, UNI) show strong *retrospective* generalization yet lack prospective validation. Dermatology classifiers that beat dermatologists in contests underperform in the real world and underrepresent darker skin tones. And the field's signature failure modes appear here first: **distribution shift** (specificity drops up to ~24 points on outside data), **automation bias** (a wrong AI suggestion dropped experienced radiologists' accuracy from ~82% to ~46%), and the blunt fact that **"cleared" ≠ "outcomes-proven."**

### A two-speed revolution (Drug Discovery, Genomics & Precision Medicine)

Here the picture is explicitly *two-speed*. In the **science of biology**, AI has already won: AlphaFold solved a 50-year protein-structure problem (2024 Nobel Prize), AlphaFold 3 extended this to molecular interactions, and generative tools (RFdiffusion, AlphaProteo) now design new proteins and even antibodies to order. In genomics, AlphaMissense reclassified ~89% of all possible human missense variants — a tangible win for variant interpretation, though still a *prioritization aid, not a diagnosis*.

In the **business of making a drug a patient can take**, the payoff is unproven. The first end-to-end AI-discovered-and-designed drug (rentosertib for IPF) reported positive *Phase 2a* data in 2025 — a genuine proof-of-concept but small and early. Industry-wide data show AI roughly doubles Phase 1 success (better molecule quality) but does *not* improve Phase 2 efficacy. As of late 2025, **no AI-discovered drug is FDA-approved**, and BenevolentAI and Exscientia saw flagship failures. Precision medicine (multi-omics stratification, digital twins for trial control arms) is real but bounded — "personalize everything" remains aspirational.

### The quiet, near-term payoff (Clinical Workflow & Operations)

The most consequential *near-term* effect is not a diagnostic moonshot — it is how clinicians spend their hours. **Ambient documentation scribes** have the strongest real-world evidence: Kaiser Permanente logged 2.5M+ uses by ~7,260 physicians, saving ~15,000–16,000 documentation hours; a 6-system study cut ambulatory burnout from 51.9% to 38.8%. The benefit is real but driven by reduced after-hours work and cognitive load, not dramatic per-note speedups — and scribes hallucinate (including fabricated exam findings), so edit-before-sign is mandatory.

Two contrasting lessons frame the rest. On clinical decision support, an RCT found that handing physicians GPT-4 *did not* improve their diagnostic accuracy even though the model alone outscored them — capability does not transfer without workflow design. And the canonical cautionary tale is the **Epic Sepsis Model**: deployed widely, then found in independent validation to have AUC 0.63 (vs. claimed 0.76–0.83) and ~33% sensitivity, drowning clinicians in alerts. Its mirror image, **TREWS**, cut sepsis mortality — but only because clinicians acted on the alerts. **Outcomes come from the sociotechnical system, not the model.**

### What leaders must govern (Ethics, Safety, Regulation & Governance)

This is where accountability lands on medical leaders, not data scientists. **Bias** is the first duty: Obermeyer et al. showed a care-management algorithm covering ~200M people was racially biased because it used cost as a proxy for need; LLMs steer identical cases toward different care based on demographic labels alone. Bias is invisible at the accuracy headline and surfaces only on stratified, post-deployment monitoring.

**Validation** must be external and prospective (reporting standards TRIPOD+AI and DECIDE-AI are fast credibility filters), because models decay silently as populations and lab assays shift. **Regulation** is unsettled: the FDA's Predetermined Change Control Plan (PCCP) means a cleared model can legitimately change after you buy it; the EU AI Act layers high-risk duties onto CE/MDR marking with timelines in flux; and no generative-AI mental-health device was FDA-approved as of late 2025. **Privacy, liability, and trust** round out the duties — with the legal standard shifting toward "reasonable care," meaning both *not using* and *over-relying on* AI can create exposure. The practical answer is a standing **AI governance committee** with an inventory, adoption gates, monitoring requirements, and the authority to pull a tool.

---

## 3. Cross-Cutting Themes

Five patterns recur in every block and should anchor every adoption decision:

- **The benchmark-vs-bedside gap.** Exam scores, AUCs, and contest wins are *capability* signals, not *readiness* signals. LLMs drop 30+ points from exams to clinical-competence tasks; dermatology and lung-nodule models fade outside their training distribution; AI-discovered drugs ace Phase 1 but not Phase 2. Treat headline numbers as marketing until proven otherwise.
- **The primacy of prospective and external validation.** The most trustworthy results in the entire evidence base are the prospective/randomized ones (MASAI, EAGLE, EchoNet-RCT, LumineticsCore, TREWS). Retrospective accuracy does not predict performance on *your* patients, *your* scanners, *your* workflow. Local validation before go-live is non-negotiable.
- **Equity and bias as a governance requirement.** From the pulse oximeter to care-management algorithms to LLM demographic steering, bias is structural and invisible "on average." Subgroup-stratified performance and ongoing monitoring are mandatory, not optional.
- **Human-in-the-loop.** Scribes hallucinate, coding AI is sub-50% alone, chatbots overprescribe, LLMs are overconfident and adversarially fragile. Current evidence justifies *augmentation* with clinician verification and clear accountability — not autonomy (with narrow, heavily validated exceptions like diabetic-retinopathy screening).
- **Change management and the sociotechnical system.** The Epic/TREWS contrast and the GPT-4 decision-support RCT make the point bluntly: outcomes come from integration, training, and clinician response — not the algorithm. Budget for the workflow, not just the license.
- **"Cleared ≠ outcomes-proven" and "lifecycle, not purchase."** Regulatory clearance reflects the manufacturer's claimed use on a predicate, not benefit in your setting; PCCPs let models change after purchase; performance drifts silently. Governance is a continuous process.

---

## 4. Signal vs. Hype

| Status | What it covers | Why |
|---|---|---|
| **Proven (signal)** | AlphaFold protein-structure prediction & design (Nobel 2024); AI-supported mammography (MASAI RCT); autonomous diabetic-retinopathy screening (LumineticsCore); AI-ECG / echo (EAGLE, EchoNet-RCT); ambient documentation reducing burnout (Kaiser, 6-system study); AlphaMissense for variant prioritization | Prospective/randomized clinical evidence, large-scale real-world deployment, or undisputed scientific validation |
| **Emerging (watch & pilot)** | Pathology/radiology foundation models (Virchow, UNI, CheXagent); conversational diagnostic AI (AMIE); LLM clinical decision support & inbox drafting; AI command centers & revenue-cycle automation; digital twins for trial control arms; multi-omics stratification; agentic/reasoning systems | Strong retrospective results or promising but mostly simulated/single-site/case-study evidence; value depends on integration and local validation |
| **Overstated (hype)** | "AI-discovered" as a quality stamp (no approved drug; Phase 2 unchanged); LLM exam scores as proof of clinical readiness; autonomous dermatology apps; "individual digital-twin treatment selection"; "personalize everything"; plug-and-play decision support that lifts clinician performance without workflow design | Benchmark/marketing claims that outrun prospective evidence, ignore distribution shift, or assume capability transfers automatically to the bedside |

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

**Questions to carry into procurement and governance**
- Was the model validated *prospectively* and *externally*, on patients like ours? Show the evidence tier, not just an AUC.
- What outcome did it actually predict, and what proxies were used? Show subgroup performance by race, sex, age, and language.
- What is the exact regulatory status and *cleared intended use* — and is there a PCCP that lets the model change without re-clearance?
- Is our patient data used to train your models? Can we contractually prohibit it? What are your breach and indemnification terms?
- What is the post-deployment monitoring plan — named owners, metrics, drift thresholds, and a rollback trigger?
- For drug/biotech partners: what is the *actual* trial data and the human genetic evidence for the target — not the "AI-discovered" label?

---

## 6. Draft One-Day Workshop Agenda

| Time | Session | Block | Focus |
|---|---|---|---|
| 09:00–09:15 | Welcome & framing | — | Why medical leaders own this; the day's through-line: capability vs. clinical value |
| 09:15–10:15 | Foundations: what modern AI actually is | 01 | Foundation models, LLMs, multimodal/generative AI; the benchmark-vs-bedside gap; agents & reasoning |
| 10:15–10:30 | Break | — | |
| 10:30–11:30 | Diagnostics & imaging: AI's deepest track record | 02 | MASAI, retinopathy, AI-ECG; second-reader vs. autonomous; distribution shift & automation bias; "cleared ≠ proven" |
| 11:30–12:30 | Discovery, genomics & precision medicine | 03 | AlphaFold/Nobel; the two-speed reality; "AI-discovered" is not a quality stamp; genetics as the success predictor |
| 12:30–13:30 | Lunch | — | |
| 13:30–14:30 | Clinical workflow & operations | 04 | Ambient scribes (strongest near-term ROI); decision support; the Epic/TREWS lesson; operations & equity |
| 14:30–15:30 | Ethics, safety, regulation & governance | 05 | Bias, validation standards, FDA/EU AI Act, privacy/liability; building a governance committee |
| 15:30–15:45 | Break | — | |
| 15:45–16:45 | Synthesis & decision workshop | All | Cross-cutting themes; signal-vs-hype triage of a real candidate tool; vendor-question checklist exercise |
| 16:45–17:00 | Close & commitments | — | Each participant's first governance/adoption action |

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
