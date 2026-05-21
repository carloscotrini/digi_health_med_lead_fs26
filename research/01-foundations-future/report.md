# Foundations & the Future of AI in Medicine

*Block 01 of the "AI for Medical Leaders" workshop (FS26). This block sets the conceptual stage for everything that follows. It answers two questions in plain language: **What is modern AI?** and **Where is it taking medicine?** The goal is a durable mental model — not technical mastery — so that the diagnostics, drug-discovery, workflow, and governance discussions later in the day land in context.*

---

## 1. What "modern AI" actually means

For most of the last decade, medical AI meant **narrow, single-task tools**: an algorithm trained to find one thing (a diabetic-retinopathy lesion, an arrhythmia on an ECG) and nothing else. The shift since roughly 2022 is the arrival of **foundation models** — and this is the single most important concept for a non-technical leader to internalize.

A **foundation model** is a large neural network trained on enormous, broad datasets (text, images, code, biological sequences) in a *self-supervised* way — meaning it learns patterns from raw data without humans labeling every example. The result is a single, general-purpose model that can then be adapted to many downstream tasks with little or no additional task-specific data. The term and framing were established by Stanford's HAI Center for Research on Foundation Models ([On the Opportunities and Risks of Foundation Models — Stanford CRFM/HAI, 2021](https://arxiv.org/abs/2108.07258)).

Three terms you will hear repeatedly:

- **Large language model (LLM):** a foundation model trained on vast amounts of text that predicts and generates language. ChatGPT, Gemini, and Claude are LLMs. They can read, summarize, answer questions, and write — including clinical text — but they are fundamentally *next-word predictors*, not databases of verified facts.
- **Generative AI:** any model that *produces* new content (text, images, audio, molecular structures) rather than only classifying existing inputs. An LLM that drafts a discharge summary is generative AI.
- **Multimodal AI:** a model that handles more than one data type at once — e.g., reading an X-ray *and* the accompanying clinical note *and* lab values together. Medicine is inherently multimodal, which is why this capability matters so much.

**Key takeaways**
- The big change is from *many narrow tools* to *few general models* that adapt to many tasks.
- LLMs generate plausible language; plausibility is not the same as correctness — a recurring theme in this report.
- Modern clinical AI is increasingly multimodal, mirroring how clinicians actually integrate evidence.

---

## 2. Generalist medical AI and medical foundation models

The conceptual blueprint for applying this paradigm to medicine is **Moor et al., "Foundation models for generalist medical artificial intelligence" (Nature, 2023)**. The authors define *generalist medical AI* (GMAI): models trained on diverse data (imaging, EHRs, labs, genomics, text) that can flexibly perform many tasks with little task-specific labeled data, and even handle tasks they were never explicitly trained on ([Nature, 2023](https://www.nature.com/articles/s41586-023-05881-4)). This is the intellectual anchor of the whole block.

Concrete medical foundation models now exist across modalities:

- **Medical text / LLMs.** Google's **Med-PaLM 2** was the first AI to reach human-expert-level accuracy (~86.5%) on USMLE-style MedQA questions, and physician raters preferred its long-form answers to other physicians' answers on eight of nine clinical quality axes ([Toward expert-level medical question answering with large language models — Nature Medicine, 2024/2025](https://www.nature.com/articles/s41591-024-03423-7)).
- **Multimodal clinical models.** Google/DeepMind's **Med-Gemini** family set new state-of-the-art results on 10 of 14 medical benchmarks, scored ~91.1% on MedQA, and excelled across text, imaging, and long-context tasks including chest X-ray report generation ([Capabilities of Gemini Models in Medicine — arXiv, 2024](https://arxiv.org/abs/2404.18416)).
- **Pathology imaging.** **Virchow**, a 632-million-parameter vision model trained self-supervised on 1.5 million whole-slide images, achieved clinical-grade pan-cancer detection (0.95 AUC across 16 cancer types, including rare cancers) — a foundation model generalizing across many tumor types rather than one ([A foundation model for clinical-grade computational pathology and rare cancers detection — Nature Medicine, 2024](https://www.nature.com/articles/s41591-024-03141-0)). A 2025 follow-up extended this to whole-slide multimodal reasoning ([A multimodal whole-slide foundation model for pathology — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03982-3)).
- **Genomics.** Foundation models now operate on DNA itself. The **Nucleotide Transformer** series provides genomics foundation models for many downstream prediction tasks ([Nucleotide Transformer — Nature Methods, 2024](https://www.nature.com/articles/s41592-024-02523-z)), and the **Evo 2** model (up to 40B parameters, trained on ~9 trillion DNA base pairs across all domains of life) predicts functional effects and generates genomic sequences ([Genome modelling and design across all domains of life with Evo 2 — Nature, 2026](https://www.nature.com/articles/s41586-026-10176-5)).
- **Electronic health records.** A growing class of EHR foundation models (e.g., ETHOS) tokenizes a patient's longitudinal timeline and predicts future events — mortality, readmission, disease onset — from one self-supervised model rather than many bespoke risk scores ([Foundation models for electronic health records — arXiv, 2025](https://arxiv.org/abs/2504.10422)).

**Key takeaways**
- "Medical foundation model" is now a real category, not a slogan — spanning text, pathology, radiology, genomics, and EHRs.
- The promise is **generalization**: one model adapting to many tasks, including rare conditions where labeled data is scarce.
- The most credible results are still mostly *benchmark* results (see §4), not yet broad clinical outcomes.

---

## 3. The trajectory: agents, reasoning models, and multimodal clinical systems

Three converging trends define where the field is heading.

**(a) Reasoning models.** Newer LLMs are trained to "think" through problems in explicit multi-step chains before answering, improving performance on complex diagnostic and decision tasks. This is the basis of medical applications built on reasoning-optimized models ([Towards Next-Generation Medical Agent: How o1 is Reshaping Decision-Making in Medical Scenarios — arXiv, 2024](https://arxiv.org/pdf/2411.14461)).

**(b) Agentic AI.** "Agents" go beyond answering a single prompt: they *plan, call external tools, and execute multi-step tasks* toward a goal. In medicine this might mean an agent that retrieves guidelines, queries a drug database, checks a patient's record, and proposes a therapeutic plan — e.g., **TxAgent** for therapeutic reasoning across a library of tools. A 2025 Nature Medicine review argues that multimodal, agentic, and reasoning-oriented systems are now capable of assisting with complex, multistage clinical and research tasks ([Generative artificial intelligence in medicine — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03983-2)). Multi-agent frameworks that cross-check each other's reasoning (e.g., MedMMV) are an active research direction for improving reliability ([MedMMV — arXiv, 2025](https://arxiv.org/pdf/2509.24314)).

**(c) Conversational, multimodal clinical models.** The most striking recent milestone is **AMIE** (Articulate Medical Intelligence Explorer), an LLM optimized for diagnostic dialogue. In a randomized, double-blind study against primary care physicians using validated patient-actors across 159 scenarios, AMIE was rated *superior or non-inferior to PCPs* on most evaluation axes — including diagnostic accuracy, communication, and empathy — in a text-based setting ([Towards conversational diagnostic artificial intelligence — Nature, 2025](https://www.nature.com/articles/s41586-025-08866-7)). A 2025 extension added multimodal reasoning ([Advancing Conversational Diagnostic AI with Multimodal Reasoning — arXiv, 2025](https://arxiv.org/pdf/2505.04653)).

**Credible near- and medium-term predictions.** Cardiologist and digital-medicine scholar **Eric Topol** argues medicine is entering "the most exciting time in medicine," with two multimodal AI streams maturing — one over text/speech/images, one over deep individual human data (genomics, sensors) — enabling individual-level prediction, revamped screening for age-related disease, and expanded hospital-at-home models. He pairs this optimism with an explicit warning about hallucinations/confabulations ([Eric Topol: AI Will Usher In a Whole New Era in Medicine — HCI Innovation Group, 2024](https://www.hcinnovationgroup.com/imaging/article/55246755/eric-topol-ai-will-usher-in-a-whole-new-era-in-medicine); [NIH Record, 2024](https://nihrecord.nih.gov/2024/11/22/topol-discusses-potential-ai-transform-medicine)).

**Key takeaways**
- The frontier is moving from *answer this question* to *carry out this multi-step task* (agents) and *reason before answering* (reasoning models).
- Conversational diagnostic AI has, in controlled studies, matched or exceeded physicians on key axes — a genuine inflection point, but in *simulated*, text-only settings.
- Credible experts forecast major impact in prediction, screening, and care delivery, while flagging the same reliability risks researchers do.

---

## 4. Capability vs. clinical value: the critical gap

This is the most important section for decision-makers, because the headline numbers and the deployable reality diverge sharply.

**The capability is real.** LLMs now routinely exceed passing thresholds on medical licensing exams, and the AMIE and Med-Gemini results above are not marketing — they are peer-reviewed.

**But exam scores are misleading proxies for clinical readiness.** A 2025 systematic review of LLM medical benchmarks found a stark **knowledge–practice gap**: models scoring 84–90% on knowledge exams dropped to **45–69% on clinical-competence assessments** and **40–50% on safety assessments** ([Knowledge-Practice Performance Gap in Clinical Large Language Models — Journal of Medical Internet Research, 2025](https://www.jmir.org/2025/1/e84120)). A review of LLM evaluation studies found only **~5% assessed performance on real patient-care data** — the vast majority used exam-style questions ([same source; see also Validity Gap analysis — arXiv, 2026](https://arxiv.org/abs/2603.18294)).

**Why benchmarks don't equal value:**
- **Hallucinations.** LLMs can produce confident, plausible-but-false statements. Studies report fabricated references in a meaningful fraction of outputs and high hallucination rates on certain clinical case formats ([A framework to assess clinical safety and hallucination rates of LLMs for medical text summarisation — npj Digital Medicine, 2025](https://www.nature.com/articles/s41746-025-01670-7); [Clinicians' Guide to LLMs / hallucinations — Interactive Journal of Medical Research, 2025](https://www.i-jmr.org/2025/1/e59823)).
- **Overconfidence and brittle reasoning.** Models are often overconfident relative to their accuracy and show inflexible reasoning that fails on atypical presentations ([Limitations of large language models in clinical problem-solving arising from inflexible reasoning — 2025](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12606185/)).
- **Adversarial / safety vulnerability.** Clinical decision-support LLMs can be steered into harmful errors by manipulated inputs ([LLMs are highly vulnerable to adversarial hallucination attacks in clinical decision support — Communications Medicine, 2025](https://www.nature.com/articles/s43856-025-01021-3)).
- **Workflow gap.** Benchmark superiority does not translate into improved patient outcomes without integration, prospective trials, and monitoring; the field is building dynamic, simulation-based evaluation to close this ([A clinical environment simulator for dynamic AI evaluation — Nature Medicine, 2026](https://www.nature.com/articles/s41591-026-04252-6); [Scaling medical AI across clinical contexts — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-04184-7)).

**Key takeaways**
- Exam performance is a *capability* signal, not a *safety or readiness* signal.
- The evidence base for real-world patient outcomes is still thin (~5% of studies).
- Hallucination, overconfidence, brittleness, and adversarial vulnerability are documented, not hypothetical — and they matter most precisely where decisions affect patients.

---

## Implications for Medical Leaders

1. **Adopt a foundation-model mental model.** Expect to evaluate fewer single-task tools and more general, adaptable models. Ask vendors what the model was trained on, what it was *adapted* for, and what it was *not* validated for.
2. **Treat benchmark scores as marketing, not proof.** A 90% MedQA score tells you almost nothing about safety in your patient population. Demand evidence on *real clinical data*, ideally prospective, in your care setting.
3. **Insist on human-in-the-loop for the foreseeable future.** Current evidence does not justify autonomous clinical deployment. The right framing today is *augmentation* (drafting, summarizing, flagging, differential generation), with clinician verification.
4. **Plan governance for hallucination and overconfidence specifically.** These are intrinsic to LLMs. Require provenance/citations, fact-checking against source records, monitoring, and post-deployment surveillance — not one-time validation.
5. **Watch the agent/reasoning frontier deliberately.** Agentic systems that take multi-step actions raise the stakes (and the risk surface) compared to chatbots. Pilot narrowly, with clear audit trails, before scaling.
6. **Prioritize multimodal and ambient use cases with strong evidence.** Diagnostic-dialogue (AMIE-style), documentation, and pathology/radiology support show the most credible early results — but verify each against local data and the governance principles above (covered further in Blocks 02–05).

---

## Sources

- [On the Opportunities and Risks of Foundation Models — Stanford CRFM/HAI, 2021](https://arxiv.org/abs/2108.07258)
- [Foundation models for generalist medical artificial intelligence (Moor et al.) — Nature, 2023](https://www.nature.com/articles/s41586-023-05881-4)
- [Toward expert-level medical question answering with large language models (Med-PaLM 2) — Nature Medicine, 2024/2025](https://www.nature.com/articles/s41591-024-03423-7)
- [Capabilities of Gemini Models in Medicine (Med-Gemini) — arXiv, 2024](https://arxiv.org/abs/2404.18416)
- [A foundation model for clinical-grade computational pathology and rare cancers detection (Virchow) — Nature Medicine, 2024](https://www.nature.com/articles/s41591-024-03141-0)
- [A multimodal whole-slide foundation model for pathology — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03982-3)
- [Nucleotide Transformer: robust foundation models for human genomics — Nature Methods, 2024](https://www.nature.com/articles/s41592-024-02523-z)
- [Genome modelling and design across all domains of life with Evo 2 — Nature, 2026](https://www.nature.com/articles/s41586-026-10176-5)
- [Foundation models for electronic health records: representation dynamics and transferability — arXiv, 2025](https://arxiv.org/abs/2504.10422)
- [Towards Next-Generation Medical Agent: How o1 is Reshaping Decision-Making in Medical Scenarios — arXiv, 2024](https://arxiv.org/pdf/2411.14461)
- [Generative artificial intelligence in medicine — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03983-2)
- [MedMMV: A Controllable Multimodal Multi-Agent Framework for Reliable Clinical Reasoning — arXiv, 2025](https://arxiv.org/pdf/2509.24314)
- [Towards conversational diagnostic artificial intelligence (AMIE) — Nature, 2025](https://www.nature.com/articles/s41586-025-08866-7)
- [Advancing Conversational Diagnostic AI with Multimodal Reasoning — arXiv, 2025](https://arxiv.org/pdf/2505.04653)
- [Eric Topol: AI Will Usher In a Whole New Era in Medicine — HCI Innovation Group, 2024](https://www.hcinnovationgroup.com/imaging/article/55246755/eric-topol-ai-will-usher-in-a-whole-new-era-in-medicine)
- [Topol Discusses Potential of AI to Transform Medicine — NIH Record, 2024](https://nihrecord.nih.gov/2024/11/22/topol-discusses-potential-ai-transform-medicine)
- [Knowledge-Practice Performance Gap in Clinical Large Language Models: Systematic Review of 39 Benchmarks — Journal of Medical Internet Research, 2025](https://www.jmir.org/2025/1/e84120)
- [The Validity Gap in Health AI Evaluation: A Cross-Sectional Analysis of Benchmark Composition — arXiv, 2026](https://arxiv.org/abs/2603.18294)
- [A framework to assess clinical safety and hallucination rates of LLMs for medical text summarisation — npj Digital Medicine, 2025](https://www.nature.com/articles/s41746-025-01670-7)
- [The Clinicians' Guide to Large Language Models: A Focus on Hallucinations — Interactive Journal of Medical Research, 2025](https://www.i-jmr.org/2025/1/e59823)
- [Limitations of large language models in clinical problem-solving arising from inflexible reasoning — 2025](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12606185/)
- [LLMs are highly vulnerable to adversarial hallucination attacks in clinical decision support — Communications Medicine, 2025](https://www.nature.com/articles/s43856-025-01021-3)
- [A clinical environment simulator for dynamic AI evaluation — Nature Medicine, 2026](https://www.nature.com/articles/s41591-026-04252-6)
- [Scaling medical AI across clinical contexts — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-04184-7)
