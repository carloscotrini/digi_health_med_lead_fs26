# Ethics, Safety, Regulation & Governance

AI is moving from pilots into routine clinical use, and the people ultimately accountable for it are not data scientists but medical leaders: chief medical officers, department heads, quality and safety officers, and boards. This block translates the technical and legal risks of medical AI into governance actions you can take. The recurring theme: an AI tool is not a static product like a drug with a fixed label — it is a system whose performance depends on the population it sees, can drift silently over time, can encode historical inequities, and sits inside an unsettled and fast-moving regulatory landscape. Responsible adoption is therefore an ongoing governance process, not a one-time procurement decision.

## 1. Bias, Fairness & Equity

AI learns from historical data, and historical healthcare data reflects historical inequities. The most cited proof is Obermeyer et al. (Science, 2019): a commercial algorithm used to flag patients for extra care — applied to ~200 million people in the US — was found to be racially biased because it used **health costs as a proxy for health needs**. Because less money had historically been spent on Black patients with the same level of illness, the algorithm systematically scored them as healthier than equally sick White patients. At a given risk score, Black patients were sicker; correcting the target variable would have more than doubled the proportion of Black patients flagged for extra help (from ~17.7% to ~46.5%).

The lesson generalizes beyond software. The pulse oximeter — ubiquitous hardware, not "AI" — illustrates how a measurement device can embed bias. Sjoding et al. (NEJM, 2020) found Black patients had nearly **three times the rate of occult hypoxemia** (true arterial saturation <88% despite a "reassuring" 92–96% reading) than White patients, because skin melanin biases the optical measurement. Any AI trained on, or triaging from, oximeter data inherits this flaw.

Generative AI introduces new fairness failure modes. Omar, Klang et al. (Nature Medicine, 2025) ran ~1.7 million outputs from nine LLMs across 1,000 emergency cases, varying only sociodemographic labels while holding clinical facts constant. Cases labeled Black, unhoused, or LGBTQIA+ were more often steered toward urgent care, invasive interventions, or mental-health evaluations than identical control cases — bias generated from labels alone, not clinical need.

**Key takeaways**
- Bias is often invisible at the accuracy headline; it appears only when you stratify performance by race, sex, age, language, insurance status, and site.
- The *target variable* and *proxies* matter as much as the model; "cost," "prior utilization," or "no-show risk" can smuggle in inequity.
- Mitigation is continuous: subgroup performance monitoring after deployment, not just at validation.

**Questions to ask vendors**
- What outcome did the model actually predict, and what proxies were used?
- Show subgroup performance (sensitivity, false-negative rate, calibration) by race, sex, age, and language.
- What was the demographic and site composition of training and validation data, and how does it compare to *our* population?

## 2. Safety & Validation

Strong reported accuracy is necessary but not sufficient. Three failure modes deserve board-level attention.

**Hallucination and adversarial fragility.** LLMs can generate fluent, confident, and false clinical content. A clinical-safety framework in npj Digital Medicine (2025), using ~13,000 clinician-annotated sentences, measured a ~1.5% hallucination rate and a ~3.5% omission rate even in medical text summarization — low, but non-zero in safety-critical text. Worse, Communications Medicine (2025) showed LLMs are highly vulnerable to **adversarial hallucination attacks** during clinical decision support, and the FDA's November 2025 advisory committee specifically flagged hallucination and **sycophancy** (the model telling users what they want to hear) as novel risks of generative mental-health tools.

**Validation must be prospective and external.** Most published AI is validated retrospectively on data resembling its training set. Real value (and real risk) appears only on *external* data and in *prospective* deployment. This is why reporting standards now exist: **TRIPOD+AI** (BMJ, 2024) for prediction-model reporting, and **DECIDE-AI** for early-stage live clinical evaluation. Demanding adherence is a fast credibility filter.

**Silent performance decay.** Models degrade as practice patterns, populations, lab assays, and IT systems change — "dataset shift." A 2025 study across seven Toronto hospitals (143,049 patients) detected significant shifts in demographics, admission sources, and lab assays that silently eroded model performance until continual-learning strategies corrected them. Reviews of clinical-prediction post-market surveillance confirm monitoring practices lag far behind development practices.

**Key takeaways**
- Retrospective accuracy does not predict bedside performance; require external and prospective evidence.
- Deployed models decay silently — assume it and budget for monitoring.
- Generative tools add hallucination, sycophancy, and adversarial fragility on top of classic risks.

**Governance checklist — before go-live**
- External validation on data the vendor did not train on; ideally prospective evaluation (DECIDE-AI style).
- A defined human-in-the-loop and override pathway for every clinical recommendation.
- A post-deployment monitoring plan with named owners, metrics, alert thresholds, and a rollback trigger.

## 3. Regulation

**United States (FDA).** The FDA regulates AI as Software as a Medical Device (SaMD). As of end-2025 it had authorized roughly **1,200–1,450 AI-enabled devices**, of which ~75–76% are radiology — overwhelmingly traditional "locked" or narrow ML, cleared via 510(k). The signature recent innovation is the **Predetermined Change Control Plan (PCCP)**: final guidance issued December 2024 (and a January 2025 lifecycle-management draft) lets manufacturers pre-specify which model updates they may make — and how they will validate and monitor them — *without* a new submission. By mid-2025 ~26 devices had authorized PCCPs, and FDA/Health Canada/MHRA issued joint guiding principles (August 2025). Generative/LLM tools remain largely unsettled: FDA began tagging foundation-model devices in 2025, but as of the November 2025 advisory committee it had **not approved any generative-AI mental-health device**, signaling caution about free-text outputs that resist the constraints of traditional device review.

**European Union (AI Act + MDR/IVDR).** The EU AI Act (Regulation 2024/1689) is the first comprehensive AI law and sits *on top of* existing MDR/IVDR. AI-enabled medical devices are generally classified **high-risk**, triggering obligations on data governance, transparency, human oversight, risk management, and post-market monitoring. Originally most high-risk obligations applied from August 2026, with AI embedded in regulated medical devices effectively from August 2027. A 2026 "Digital Omnibus" proposal would push these to roughly **December 2027 / August 2028** — timelines remain in flux, so treat exact dates as moving targets and watch for the final text.

**Key takeaways**
- A regulatory clearance reflects the *intended use and population the manufacturer claimed* — not necessarily yours.
- PCCPs mean an FDA-cleared model can legitimately change after purchase; your governance must track versions.
- The EU now layers AI-specific duties (oversight, monitoring, transparency) onto CE/MDR marking; generative tools are the least settled category in both jurisdictions.

**Questions to ask vendors**
- What is the exact regulatory status (510(k)/De Novo/PMA, or CE class) and the *cleared intended use*?
- Is there an authorized PCCP? If so, what changes can you make without re-clearance, and how will you notify us?
- For EU operations, how will you meet AI Act high-risk obligations (logging, human oversight, post-market monitoring)?

## 4. Privacy & Security

Patient data drives medical AI, creating distinct exposures. **De-identification is imperfect and in tension with utility** — overly aggressive masking degrades model performance, while weak masking risks re-identification. LLMs add **memorization and leakage**: models can regurgitate verbatim training data, and research through 2024–2026 shows the leakage risk grows with model size and that healthcare lacks standardized PHI-aware leakage benchmarks. Training or fine-tuning on protected health information can therefore create HIPAA/GDPR exposure and erode trust.

**Liability and malpractice** are unsettled and shifting. The American Law Institute's revised negligence standard (discussed in JAMA, 2025) moves from "customary practice" toward "reasonable medical care," squeezing clinicians from both sides: *not* using a widely adopted AI tool may eventually look negligent, while over-relying on one may look careless. Commentators report rising AI-related malpractice exposure and note that some malpractice insurers are adding AI-specific clauses or training requirements. Documentation, informed consent, and a defensible reason for following or overriding the AI are the practical defenses.

**Key takeaways**
- Where your data goes (and whether it is used to train the vendor's models) is a contractual and compliance question, not a technical footnote.
- LLMs can leak training data; treat any PHI used in training/fine-tuning as a disclosure risk.
- Liability is in flux — clinician oversight and documentation remain the accountable human's protection.

**Questions to ask vendors**
- Is our patient data used to train or improve your models? Can we contractually prohibit it?
- Where is data processed and stored, and what are your breach notification and indemnification terms?
- What evidence do you have that the model does not memorize/leak training data?

## 5. Governance & Leadership

Frameworks now exist to operationalize oversight. The **WHO** guidance on large multi-modal models (January 2024) issued 40+ recommendations spanning diagnosis, patient-facing use, administration, education, and research, and assigns duties to governments, developers, *and* provider organizations — emphasizing equity, safety, transparency, and accountability. The **Coalition for Health AI (CHAI)** is building US infrastructure: a model-card "nutrition label" (built on HHS HTI-1 transparency requirements, available openly) and certified independent **assurance labs** to test models free of developer conflicts. Reporting standards **TRIPOD+AI** and **DECIDE-AI** give you a literature-quality bar.

The practical structure most institutions are converging on is a standing **AI governance committee** — clinical, IT, legal/compliance, equity, security, and patient representation — that owns an inventory of deployed models, approves new use cases, sets monitoring requirements, and can pull a tool. Trust (clinician and patient) is earned through transparency: clinicians need to know when AI is involved and retain override authority; patients increasingly expect disclosure. Workforce change management — training, workflow redesign, and addressing the realistic fear of deskilling or over-reliance — determines whether a technically sound tool actually helps.

**Governance checklist — institutional**
- Maintain a live inventory of every AI tool in use, its version, intended use, and owner.
- Require a model card (CHAI-style) and adherence to TRIPOD+AI / DECIDE-AI before adoption.
- Define monitoring metrics, subgroup checks, drift alerts, and a rollback authority for each tool.
- Assign clear human accountability for every AI-influenced decision; ensure clinician override and patient transparency.

## Implications for Medical Leaders

- **Govern AI as a lifecycle, not a purchase.** Performance can drift, models can be updated under a PCCP after you buy them, and bias surfaces only under monitoring. Budget and staff for continuous oversight, not just procurement.
- **Demand the right evidence.** Subgroup-stratified performance, external/prospective validation, and adherence to TRIPOD+AI/DECIDE-AI separate credible tools from demos. Headline accuracy is not enough.
- **Stand up a governance committee with teeth** — an inventory, adoption gates, monitoring requirements, and the authority to pull a tool — and use frameworks (WHO, CHAI model cards) so you are not reinventing oversight.
- **Treat generative/LLM tools as the highest-uncertainty category.** Hallucination, sycophancy, leakage, and unsettled regulation (no FDA-approved generative mental-health device as of late 2025; EU timelines in flux) all argue for tight human-in-the-loop control and conservative scoping.
- **The accountable human is still a human.** Liability standards are shifting toward "reasonable care," but clinician judgment, documentation, override authority, and patient transparency remain the defensible core of responsible adoption.

## Sources

- [Dissecting racial bias in an algorithm used to manage the health of populations — Science, 2019](https://www.science.org/doi/10.1126/science.aax2342)
- [Widely used health care prediction algorithm biased against black people — Berkeley News, 2019](https://news.berkeley.edu/2019/10/24/widely-used-health-care-prediction-algorithm-biased-against-black-people/)
- [Racial Bias in Pulse Oximetry Measurement (Sjoding et al.) — NEJM, 2020](https://www.nejm.org/doi/full/10.1056/NEJMc2029240)
- [Sociodemographic biases in medical decision making by large language models — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03626-6)
- [A framework to assess clinical safety and hallucination rates of LLMs for medical text summarisation — npj Digital Medicine, 2025](https://www.nature.com/articles/s41746-025-01670-7)
- [Multi-model assurance analysis: LLMs are highly vulnerable to adversarial hallucination attacks during clinical decision support — Communications Medicine, 2025](https://www.nature.com/articles/s43856-025-01021-3)
- [TRIPOD+AI statement: updated guidance for reporting clinical prediction models — BMJ, 2024](https://pubmed.ncbi.nlm.nih.gov/38636956/)
- [Reporting Guidelines for AI Studies in Healthcare: What's New in 2024 (incl. DECIDE-AI) — PMC, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11306008/)
- [Detecting and Remediating Harmful Data Shifts for the Responsible Deployment of Clinical AI Models — PMC, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12138723/)
- [Challenges in the Postmarket Surveillance of Clinical Prediction Models — PMC, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12380398/)
- [FDA Issues Final Guidance on Predetermined Change Control Plans for AI-Enabled Devices — McDermott+, 2025](https://www.mcdermottplus.com/insights/fda-issues-final-guidance-on-predetermined-change-control-plans-for-ai-enabled-devices/)
- [Regulating Flexibility for AI: FDA Experience with Predetermined Change Control Plans — medRxiv, 2025](https://www.medrxiv.org/content/10.1101/2025.08.26.25334477.full.pdf)
- [FDA AI Approvals Surge Past 1k for Radiology — The Imaging Wire, 2025](https://theimagingwire.com/2025/12/10/ai-enabled-medical-devices-granted-fda-marketing-authorization/)
- [Numbers from the FDA show radiology is maintaining its lead — The Imaging Wire, 2026](https://theimagingwire.com/2026/03/11/numbers-from-the-fda-show-radiology-is-maintaining-its-lead/)
- [November 6, 2025: Digital Health Advisory Committee Meeting Announcement (generative AI mental health devices) — FDA, 2025](https://www.fda.gov/advisory-committees/advisory-committee-calendar/november-6-2025-digital-health-advisory-committee-meeting-announcement-11062025)
- [FDA Committee Meets on Generative AI Digital Mental Health Devices — Psychiatric Times, 2025](https://www.psychiatrictimes.com/view/fda-committee-meets-on-generative-ai-digital-mental-health-devices)
- [EU AI Act | Shaping Europe's digital future — European Commission, 2024](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- [The EU AI Act implementation timeline: understanding the next deadline — Kennedys, 2026](https://www.kennedyslaw.com/en/thought-leadership/article/2026/the-eu-ai-act-implementation-timeline-understanding-the-next-deadline-for-compliance/)
- [AI Act & AI-Enabled Medical Devices: Regulatory Status 2026 — DQS, 2026](https://www.dqsglobal.com/en/explore/blog/ai-act-ai-enabled-medical-devices)
- [Recent advances in defending privacy attacks of LLMs for healthcare — Frontiers in AI, 2026](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2026.1816692/full)
- [A New Legal Standard for Medical Malpractice (Aaron) — JAMA / ALI, 2025](https://www.ali.org/news/articles/new-legal-standard-medical-malpractice)
- [How Physicians Might Get in Trouble Using AI (or Not Using AI) — PMC, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12309835/)
- [WHO releases AI ethics and governance guidance for large multi-modal models — WHO, 2024](https://www.who.int/news/item/18-01-2024-who-releases-ai-ethics-and-governance-guidance-for-large-multi-modal-models)
- [Ethics and governance of AI for health: guidance on large multi-modal models — WHO, 2024](https://www.who.int/publications/i/item/9789240084759)
- [CHAI Advances Assurance Lab Certification and 'Nutrition Label' for Health AI — CHAI, 2024](https://www.chai.org/blog/chai-advances-assurance-lab-certification-and-nutrition-label-for-health-ai)
- [CHAI Applied Model Card template and schema — CHAI / GitHub, 2024](https://github.com/coalition-for-health-ai/mc-schema)
