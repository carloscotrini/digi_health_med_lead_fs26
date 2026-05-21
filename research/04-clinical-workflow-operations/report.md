# Clinical Workflow & Operations

*AI for Medical Leaders (FS26) — Evidence Block 4*

## Framing

The most consequential near-term effect of AI in medicine is not a futuristic diagnostic breakthrough but a quieter shift in how clinicians spend their hours and how hospitals move patients through their doors. The clearest, best-evidenced wins today are in *documentation and administrative burden*. The most cautionary lessons come from *prediction and triage tools* that were deployed widely before they were rigorously validated. For a medical leader, the strategic question is rarely "does the model work in a benchmark?" but "does this tool produce a measured improvement in clinician time, patient safety, or operating margin once it is wired into our EHR and our workflows — and what does it cost to govern?"

This block summarizes recent, credible evidence (2021–2026) across documentation, decision support, triage/early-warning, operations, and patient-facing tools, with a deliberate emphasis on *measured outcomes versus vendor claims*.

---

## 1. Ambient AI documentation / scribes

Ambient scribes listen to the clinical encounter and draft a note for the clinician to edit. This is the category with the strongest real-world evidence and the fastest enterprise adoption.

**Large-scale deployment evidence (Kaiser Permanente).** The Permanente Medical Group reported on more than **2.5 million ambient-AI uses by ~7,260 physicians over roughly 14 months** (ending December 2024), publishing learnings in *NEJM Catalyst*. The deployment was associated with reduced documentation time and EHR time and produced "high-quality clinical documentation for physicians' editing." The organization estimated nearly **15,000–16,000 hours of documentation time saved**. Uptake was highest in mental health, emergency medicine, primary care, allergy, and cardiology, and lowest in infectious disease, OB-GYN, and urology — a reminder that benefit is specialty-dependent.

**Multi-system burnout evidence.** A quality-improvement study of **263 clinicians across 6 US health systems** (deploying the Abridge scribe, conducted Feb–Oct 2024, published in *JAMA Network Open*, 2025) found that after 30 days, ambulatory burnout fell from **51.9% to 38.8%**. After-hours "catch-up" documentation dropped ~0.90 hours/week, with improvements in cognitive task load and attention to the patient.

**Randomized evidence.** A randomized clinical trial of two ambient AI scribes (2025) measured documentation efficiency and burnout, and a UCLA Health study likewise found scribes "may reduce documentation time and improve physician well-being." Time-motion data is more modest than headline claims — one real-world study found per-note writing time fell only ~41 seconds (4:30 to 3:49), illustrating that *total* time saved comes from reduced after-hours work and cognitive load, not dramatic per-note speedups.

**Note quality and the hallucination risk.** Quality is real but imperfect. A validated 2025 evaluation in *Frontiers in Artificial Intelligence* found LLM-generated ambient notes were comparable in quality to physician notes, **more thorough but less succinct and more prone to hallucination**. Reported hallucination rates run roughly 7% on average, with one study detecting hallucinations in ~31% of ambient notes versus ~20% of human "gold" notes, and ~3 errors per case across five platforms. Physical-exam sections are especially vulnerable — AI has documented exams that never happened, because scribes can only capture what is *spoken aloud*. Critically, **no vendor accepts clinical liability**; the signing physician remains fully responsible.

**Key takeaways**
- Strongest, most reproducible AI wins today are in documentation burden and burnout, not in autonomous clinical decisions.
- Headline "hours saved" are real at scale but driven by after-hours/cognitive relief more than per-note speed.
- Hallucinations (especially fabricated exam findings) demand mandatory clinician review and edit-before-sign policies.

---

## 2. Clinical decision support and LLM assistants

**Diagnostic reasoning — the assistant did not help (but the model alone was strong).** In a randomized clinical trial (*JAMA Network Open*, 2024), internal-medicine physicians given GPT-4 plus conventional resources showed **no significant improvement in diagnostic accuracy or speed** versus conventional resources alone — yet the **LLM alone outscored physicians**. The lesson is about *human–AI interaction*: simply handing clinicians a chatbot does not transfer the model's capability; workflow design and training matter.

**Management reasoning — modest measured benefit.** A separate randomized controlled trial (Goh, Rodman et al.; *Nature Medicine*, 2025; n=92 physicians) found GPT-4 assistance produced a **statistically significant ~6.5-percentage-point improvement** in open-ended management-reasoning scores. Benefit appears for richer, open-ended tasks more than for closed differential-diagnosis tasks.

**Patient-message / inbox drafting (EHR-integrated GPT pilots).** Stanford Medicine routed patient portal messages through GPT-4 (via Epic) to generate draft replies (*JAMA Network Open*, 2024; Tai-Seale, UC San Diego co-authors). Draft *utilization* was modest (~20% cumulative over 5 weeks), but clinicians reported improvements in task load and emotional exhaustion. A pediatric follow-up (*JAMIA Open*, 2025) confirmed feasibility. The pattern: AI inbox drafts help *well-being and tone* more than they reduce raw click counts, and adoption depends heavily on draft quality and trust.

**Key takeaways**
- LLMs can outperform clinicians on isolated reasoning tasks yet fail to lift real clinician performance unless workflow and training are deliberately designed.
- Inbox-draft tools improve clinician experience but show modest utilization; expect change-management effort, not plug-and-play gains.

---

## 3. Triage, risk prediction, and early warning

This is the category richest in *cautionary tales* — high-stakes predictions deployed before rigorous external validation.

**The Epic Sepsis Model failure (the canonical cautionary case).** An external validation at Michigan Medicine (~38,500 hospitalizations; *JAMA Internal Medicine*, 2021; Wong, Otles et al.) found the widely deployed proprietary model performed far worse than the vendor reported: **AUC 0.63** (vendor claimed 0.76–0.83), **sensitivity ~33%** (missing two-thirds of sepsis cases), with substantial **alert fatigue** — clinicians would review ~109 alerts to catch one true case. An accompanying editorial, "The Epic Sepsis Model Falls Short — The Importance of External Validation," underscored that proprietary models silently embedded in EHRs were being used clinically without independent evidence.

**The contrasting success — when the deployment, not just the model, is studied.** A prospective, multi-site study of the **TREWS** machine-learning sepsis early-warning system (*Nature Medicine*, 2022; ~590,000 patients monitored, ~6,877 sepsis cases) found that when providers *confirmed* the alert within 3 hours, in-hospital mortality fell by a **3.3-percentage-point absolute (≈18.7% relative)** reduction, with shorter stays and less organ failure. The decisive variable was *clinician interaction with the alert* — i.e., the sociotechnical implementation, not the algorithm in isolation.

**Key takeaways**
- A model's published or vendor AUC is not evidence it works in *your* population — local external validation is mandatory before clinical reliance.
- Alert fatigue is a patient-safety hazard; low positive predictive value can do net harm.
- The TREWS/Epic contrast shows outcomes hinge on workflow integration and clinician response, not the model alone.

---

## 4. Operations: scheduling, capacity, coding, revenue cycle, supply chain

**Capacity and patient flow ("command centers").** AI-enabled command centers and scheduling platforms (e.g., Qventus, LeanTaaS iQueue), often combined with Lean methods, have reported capacity gains equivalent to **30+ beds without physical expansion**, ~0.8-day reductions in length of stay, ~25% lower ED wait times, fewer ambulance diversions, and tens of millions in net financial impact in individual systems. *Caveat:* much of this evidence is single-site, vendor-associated, or operational case-study quality rather than peer-reviewed randomized data — promising but to be treated as directional.

**Coding, billing, and revenue cycle.** AI/NLP autocoding, claim scrubbing, and denial prediction are among the fastest-spreading operational uses; about **46% of hospitals report using AI in revenue cycle and ~74% use automation**. Hybrid AI+human teams are reported to reach >99% coding accuracy and cut denials. *But* a 2024 evaluation found standalone LLMs achieved **under 50% exact-match accuracy** on ICD/CPT prediction — human oversight is non-negotiable, and there is a real compliance/upcoding risk if outputs are trusted blindly. Adoption intent far outpaces implementation (one 2025 survey: 67% believe AI helps claims, only 14% have deployed it).

**Key takeaways**
- Operational ROI is plausible and sometimes large, but evidence quality is weaker (case studies, vendor data) than for documentation — demand local pilots with pre-specified metrics.
- In coding/billing, AI is a productivity multiplier under human review, not an autonomous coder; compliance exposure is the leadership risk.

---

## 5. Patient-facing tools: chatbots, communication, access & equity

**Access can improve — and bias can be amplified.** Patient-facing AI (chatbots, triage, message drafting) can expand access, especially for underserved or off-hours populations. At the same time, chatbots evaluated under simulated conditions showed **higher diagnostic accuracy but a greater tendency to overprescribe than human physicians** (*npj Digital Medicine*, 2025), and models trained on narrow/biased data **underperform across demographic subgroups**, risking amplified disparities (KFF analysis; *Frontiers in Public Health*, 2025). Empathetic chatbot phrasing has, in some studies, *reduced* patients' perception of authenticity.

**Equity as a governance requirement.** Equity is not a soft add-on: an unvalidated patient-facing model can systematically disadvantage subgroups while appearing accurate "on average." Subgroup performance reporting and post-deployment monitoring are essential.

**Key takeaways**
- Patient-facing AI can widen access but can also encode bias and over-treat; subgroup validation is required, not optional.
- Communication tone and patient trust are measurable design variables, not afterthoughts.

---

## Implications for Medical Leaders

1. **Buy where the evidence is strongest, pilot where it is thin.** Ambient documentation has multi-site, multi-thousand-clinician evidence of burnout and time relief; capacity/operations and inbox tools are promising but largely case-study grade. Match your risk appetite to the evidence tier.
2. **Insist on local external validation for any predictive/triage model.** The Epic Sepsis Model is the textbook warning: vendor AUC ≠ performance in your population. Require subgroup and calibration data, and treat alert fatigue as a safety metric.
3. **Outcomes come from the *sociotechnical system*, not the model.** TREWS worked because clinicians acted on alerts; LLM diagnostic tools failed to help because handing over a chatbot is not workflow integration. Budget for change management, training, and EHR integration — typically the larger cost.
4. **Keep a human in the loop and clarify liability.** Scribes hallucinate (including fabricated exams); coding AI is sub-50% alone; chatbots overprescribe. Edit-before-sign, clinician accountability, and documented review policies are mandatory.
5. **Measure what matters, pre-specified.** Track clinician time and after-hours work, burnout, note quality/error rates, alert PPV and fatigue, length of stay, denial rates, and subgroup equity — and compare against the *vendor's* claims.
6. **Govern for equity and compliance from day one.** Subgroup monitoring and upcoding controls protect both patients and the institution.

---

## Sources

- [Ambient Artificial Intelligence Scribes: Learnings after 1 Year and over 2.5 Million Uses — NEJM Catalyst, 2025](https://catalyst.nejm.org/doi/full/10.1056/CAT.25.0040)
- [16K hours saved: Ambient AI scribes at Kaiser Permanente — Becker's Hospital Review, 2025](https://www.beckershospitalreview.com/healthcare-information-technology/ai/16k-hours-saved-ambient-ai-scribes-at-kaiser-permanente/)
- [Quality assurance informs large-scale use of ambient AI clinical documentation — Permanente Medicine, 2024](https://permanente.org/quality-assurance-informs-large-scale-use-of-ambient-ai-clinical-documentation/)
- [Use of Ambient AI Scribes to Reduce Administrative Burden and Professional Burnout — JAMA Network Open (PMC), 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12492056/)
- [Olson et al., Ambient AI Scribes study (article PDF) — JAMA Network Open, 2025](https://jamanetwork.com/journals/jamanetworkopen/articlepdf/2839542/olson_2025_oi_250979_1758815527.03283.pdf)
- [A Randomized Clinical Trial of Two Ambient Artificial Intelligence Scribes — medRxiv/PMC, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12265753/)
- [UCLA study finds AI scribes may reduce documentation time and improve physician well-being — UCLA Health, 2025](https://www.uclahealth.org/news/release/ucla-study-finds-ai-scribes-may-reduce-documentation-time)
- [Impact of an Ambient AI Scribe Among Clinicians and Patients: Time-Motion Study — JMIR Medical Informatics, 2026](https://medinform.jmir.org/2026/1/e85580)
- [Assessing the quality of AI-generated clinical notes: validated evaluation of an LLM ambient scribe — Frontiers in Artificial Intelligence, 2025](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1691499/full)
- [Beyond human ears: navigating the uncharted risks of AI scribes in clinical practice — PMC, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12460601/)
- [Large Language Model Influence on Diagnostic Reasoning: A Randomized Clinical Trial — JAMA Network Open, 2024](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2825395)
- [GPT-4 Assistance for Improvement of Physician Performance on Patient Care Tasks (Management Reasoning RCT) — Nature Medicine, 2025](https://www.nature.com/articles/s41591-024-03456-y)
- [Artificial Intelligence–Generated Draft Replies to Patient Inbox Messages — JAMA Network Open (PMC), 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC10955355/)
- [AI-Generated Draft Replies Integrated Into Health Records and Physicians' Electronic Communication — PMC, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11019394/)
- [Artificial intelligence-generated draft replies to patient messages in pediatrics — JAMIA Open, 2025](https://academic.oup.com/jamiaopen/article/8/6/ooaf159/8341623)
- [External Validation of a Widely Implemented Proprietary Sepsis Prediction Model (Epic Sepsis Model) — JAMA Internal Medicine, 2021](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307)
- [The Epic Sepsis Model Falls Short—The Importance of External Validation (Editorial) — JAMA Internal Medicine, 2021](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781313)
- [Prospective, Multi-Site Study of Patient Outcomes After Implementation of the TREWS ML Early Warning System for Sepsis — Nature Medicine, 2022](https://www.nature.com/articles/s41591-022-01894-0)
- [Impact of an AI-Powered Hospital Command Center on Patient Flow and Operational Efficiency — NEJM Catalyst (summary), 2025](https://orbdoc.com/research/ai-hospital-command-center-patient-flow-nejm-catalyst-2025)
- [Optimizing hospital bed capacity: lean-AI integration — ScienceDirect, 2026](https://www.sciencedirect.com/science/article/pii/S3050837126000019)
- [3 Ways AI Can Improve Revenue-Cycle Management — American Hospital Association, 2024](https://www.aha.org/aha-center-health-innovation-market-scan/2024-06-04-3-ways-ai-can-improve-revenue-cycle-management)
- [Where AI actually helps in medical billing and revenue cycle management, and where it doesn't — Medical Economics, 2024](https://www.medicaleconomics.com/view/where-artificial-intelligence-actually-helps-in-medical-billing-and-revenue-cycle-management-and-where-it-doesn-t)
- [Quality, safety and disparity of an AI chatbot in managing chronic diseases: simulated patient experiments — npj Digital Medicine, 2025](https://www.nature.com/articles/s41746-025-01956-w)
- [The Growing Use of Artificial Intelligence in Health Care and Implications for Disparities — KFF, 2024](https://www.kff.org/racial-equity-and-health-policy/the-growing-use-of-artificial-intelligence-in-health-care-and-implications-for-disparities/)
- [Algorithmic bias in public health AI: a silent threat to equity in low-resource settings — Frontiers in Public Health, 2025](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2025.1643180/full)
