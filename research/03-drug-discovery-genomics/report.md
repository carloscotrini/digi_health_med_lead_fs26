# Drug Discovery, Genomics & Precision Medicine

*Block 03 — Evidence base for "AI for Medical Leaders" (FS26)*

**The question this block answers:** *How is AI changing how we discover treatments and tailor them to patients?*

This is the part of medicine where AI has produced its single most credible, undisputed scientific achievement — predicting the 3-D structure of proteins — and, simultaneously, some of its most overheated commercial promises. The honest picture is two-speed. In the **science of biology** (protein structure, protein design, variant interpretation), AI has already changed how research is done worldwide and was recognized by the 2024 Nobel Prize in Chemistry. In the **business of making a drug a patient can take**, AI has compressed the earliest steps but has *not yet* delivered an approved medicine, and several high-profile programs have failed. Medical leaders should hold both truths at once: a genuine platform shift in the lab, and an unproven, still-maturing payoff in the clinic.

---

## 1. Protein Structure & Biology: the proven breakthrough

**AlphaFold solved a 50-year problem.** AlphaFold2 (2020–21) made accurate protein-structure prediction routine; by October 2024 it had been used by more than two million researchers in 190 countries. The 2024 **Nobel Prize in Chemistry** formalized the field's significance: one half to **David Baker** (University of Washington) for computational *protein design*, and one half jointly to **Demis Hassabis and John Jumper** (Google DeepMind) for AlphaFold's *structure prediction* ([Nobel Prize in Chemistry 2024 — NobelPrize.org, 2024](https://www.nobelprize.org/prizes/chemistry/2024/press-release/); [Chemistry Nobel goes to AlphaFold developers — Nature, 2024](https://www.nature.com/articles/d41586-024-03214-7)).

**AlphaFold 3 (2024)** extended prediction from single proteins to the *interactions* that matter for medicine — protein complexes with DNA, RNA, small-molecule drugs, ions and modified residues — using a new diffusion-based architecture. It is reported substantially more accurate than specialized docking tools for protein–ligand interactions ([Accurate structure prediction of biomolecular interactions with AlphaFold 3 — Nature, 2024](https://www.nature.com/articles/s41586-024-07487-w)).

**Protein design is now generative.** The Baker lab's **RFdiffusion** (a diffusion model, conceptually similar to image generators) designs entirely new proteins to order — binders, enzymes, vaccine scaffolds — with experimentally validated success ([De novo design of protein structure and function with RFdiffusion — Nature, 2023](https://www.nature.com/articles/s41586-023-06415-8)). DeepMind's **AlphaProteo (2024)** designs protein binders that, in wet-lab tests, bound on average ~10× more tightly than prior methods and succeeded for ~88% of candidates against one viral target ([De novo design of high-affinity protein binders with AlphaProteo — arXiv, 2024](https://arxiv.org/abs/2409.08022)). In 2025 the field reached *de novo* design of antibodies ([Atomically accurate de novo design of antibodies with RFdiffusion — Nature, 2025](https://www.nature.com/articles/s41586-025-09721-5)). Protein **language models** (Meta's ESMFold; EvolutionaryScale's **ESM3**, which reasons jointly over sequence, structure and function and generated a novel fluorescent protein) offer fast, alignment-free alternatives ([Simulating 500 million years of evolution with a language model — bioRxiv, 2024](https://www.biorxiv.org/content/10.1101/2024.07.01.600583v1)).

**The candid caveats.** AlphaFold 3's Nature publication initially withheld its code, drawing a protest letter from 1,000+ scientists; DeepMind later released academic-only weights, partly to protect Isomorphic Labs' commercial drug work ([AlphaFold3 — why did Nature publish it without its code? — Nature, 2024](https://www.nature.com/articles/d41586-024-01463-0)). More importantly for medicine: a predicted *structure* is not a predicted *drug*. Independent assessments find AlphaFold 3 predicts static structures well but struggles with large conformational changes and is unreliable at ranking subtle drug **binding affinities** — the property that actually decides whether a molecule works ([AlphaFold3 in Drug Discovery: Capabilities, Limitations, and Applications — bioRxiv, 2025](https://www.biorxiv.org/content/10.1101/2025.04.07.647682v1.full)).

> **Takeaway:** Protein structure prediction and protein design are *proven, transformative, Nobel-recognized* science already embedded in research worldwide. They accelerate the front end of discovery but do not, by themselves, produce a clinic-ready medicine.

---

## 2. Drug Discovery & Development: real acceleration, unproven payoff

**Where AI helps.** AI now contributes across the early pipeline: **target identification** (mining genetics, multi-omics and biological networks to find what to drug), **generative molecule design** (inventing candidate compounds), and **lead optimization** ([Target identification and assessment in the era of AI — Nature Reviews Drug Discovery, 2026](https://www.nature.com/articles/s41573-026-01412-8)). A crucial, well-established lesson: targets with **human genetic evidence** are roughly twice as likely to succeed in trials — so AI's value depends heavily on grounding in genetics, not just pattern-finding ([AI approaches for the discovery and validation of drug targets — PMC, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11383977/)).

**The headline clinical result.** Insilico Medicine's **rentosertib (ISM001-055)**, a TNIK inhibitor for idiopathic pulmonary fibrosis, is the first *end-to-end* AI effort — AI-discovered target *and* AI-designed molecule — to report positive randomized Phase 2a data, published in **Nature Medicine** (June 2025). In 71 patients over 12 weeks, the 60 mg once-daily arm showed a mean lung-function (FVC) improvement of +98.4 mL vs −20.3 mL for placebo, with acceptable safety ([A generative AI-discovered TNIK inhibitor for IPF: a randomized phase 2a trial — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03743-2)). This is a genuine proof-of-concept — but it is a *small Phase 2a*, not approval.

**The big-money players.** Alphabet's **Isomorphic Labs** (spun out of DeepMind, built on AlphaFold) signed pharma deals with Eli Lilly and Novartis worth up to ~$3B in milestones, raised $600M in 2025, and is preparing its first oncology clinical trials — but as of late 2025 had **not yet dosed a patient** ([Isomorphic Labs announces $600M funding — PR Newswire, 2025](https://www.prnewswire.com/news-releases/isomorphic-labs-announces-600-million-funding-to-further-develop-its-next-generation-ai-drug-design-engine-and-advance-therapeutic-programs-into-the-clinic-302415534.html)). **Recursion and Exscientia merged** in November 2024 to form one of the largest AI-native drug companies, with a broad clinical/preclinical portfolio ([Exscientia FY2024 filings — SEC, 2024](https://www.sec.gov/Archives/edgar/data/0001865408/000094787124000937/ss4137056_ex9901.htm)).

**Be realistic — the failures matter.** As of late 2025, **no AI-discovered drug has been approved** by the FDA. Several flagship programs failed: **BenevolentAI's** lead candidate BEN-2293 missed efficacy in a Phase 2a eczema trial, triggering deep layoffs and a strategic retreat ([BenevolentAI makes deep cuts after midphase flop — Fierce Biotech](https://www.fiercebiotech.com/biotech/benevolentai-makes-deep-cuts-after-midphase-flop-laying-180-and-shrinking-lab-footprint)); **Exscientia** wound down its AI-designed immuno-oncology candidate EXS-21546 and pruned its pipeline before the merger ([Exscientia trims pipeline — pharmaphorum](https://pharmaphorum.com/news/exscientia-trims-pipeline-focus-top-cancer-prospects)).

**What the first systematic data show.** A Boston Consulting Group analysis (Drug Discovery Today, 2024), the first industry-wide look at AI-discovered molecules in trials, found **Phase 1 success rates of ~80–90%** (vs ~40–65% historically) — strong evidence AI improves the *drug-like quality* of molecules. But **Phase 2 success fell to ~40%**, in line with the industry norm, meaning AI does **not** yet improve the hard part: proving a drug actually treats disease ([How successful are AI-discovered drugs in clinical trials? — Drug Discovery Today, 2024](https://www.sciencedirect.com/science/article/pii/S135964462400134X)).

> **Takeaway:** AI demonstrably *speeds and de-risks the earliest steps* (better Phase 1 survival). It has **not** yet been shown to raise the odds of clinical efficacy (Phase 2) or produced an approved drug. Treat "AI-discovered" as a marketing label, not a guarantee — judge each candidate on its actual trial data and the genetic evidence behind its target.

---

## 3. Genomics: from sequences to interpretation

**Variant interpretation — AlphaMissense.** A central clinical bottleneck is the "variant of uncertain significance": a patient's genome shows a mutation no one knows how to read. DeepMind's **AlphaMissense** (an AlphaFold adaptation) scored all ~71 million possible human missense variants, classifying ~89% as likely benign or likely pathogenic — far more than were previously interpretable — and outperformed prior predictors ([Accurate proteome-wide missense variant effect prediction with AlphaMissense — Science, 2023](https://www.science.org/doi/10.1126/science.adg7492)). *Caveat:* these are computational predictions to *prioritize and hypothesize*, not clinical diagnoses; professional guidelines still require corroborating evidence before acting.

**Genomic foundation models.** The Arc Institute's **Evo** and **Evo 2** are large models trained on DNA across all domains of life. Evo 2 (7B/40B parameters) was trained on ~9 trillion DNA bases and can both *predict* functional effects of genetic variation and *generate* sequences ([Genome modelling and design across all domains of life with Evo 2 — Nature, 2026](https://www.nature.com/articles/s41586-026-10176-5)). These are research tools today, signaling a future where a single model reasons across the genome — but clinical-grade validation is still early.

**Multi-omics integration.** AI increasingly fuses genomics, transcriptomics, proteomics, imaging and clinical records to stratify patients more finely than any single biomarker, especially in oncology ([AI-driven multi-omics integration in precision oncology — Clinical and Experimental Medicine, 2025](https://link.springer.com/article/10.1007/s10238-025-01965-9)). The honest limitation: deep-learning models are data-hungry and often hard to interpret, which slows clinical trust and adoption.

> **Takeaway:** Variant interpretation is the most clinically tangible genomics win — it expands what geneticists can read. Foundation models and multi-omics are promising but still maturing toward validated clinical use.

---

## 4. Precision / Personalized Medicine: tailoring treatment

**Biomarker discovery and treatment selection.** Multi-omics + AI is being used to derive predictive signatures for who will respond to immunotherapy, targeted agents or combinations — the core promise of precision oncology ([Advancing precision oncology with AI-powered genomic analysis — Frontiers in Pharmacology, 2025](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2025.1591696/full)). Most of this is at the research/validation stage; few signatures are yet standard-of-care.

**Digital twins.** A "digital twin" is a computational model of an individual patient (or a virtual control patient) used to predict disease trajectory or treatment response. The most concrete near-term use is in **clinical trials**: companies such as Unlearn.AI generate AI "twins" to shrink the placebo arm, with reported potential to reduce control-group size by roughly a third in retrospective analyses, and regulators (FDA) are engaging with in-silico modeling ([Enhancing randomized clinical trials with digital twins — npj Systems Biology and Applications, 2025](https://www.nature.com/articles/s41540-025-00592-0); [Digital twins, synthetic patient data, and in-silico trials — Lancet Digital Health, 2025](https://www.thelancet.com/journals/landig/article/PIIS2589-7500(25)00007-X/fulltext)). *Caveat:* full "virtual patient" simulation for individual treatment decisions remains aspirational; current credible uses are narrower (trial efficiency, imaging/radiotherapy planning) and depend on solid epidemiological and mechanistic grounding.

> **Takeaway:** Precision medicine's AI payoff is real but uneven — strongest where the data are rich and the question is well-bounded (e.g., trial control arms, oncology stratification), weakest where "personalize everything" is promised.

---

## Implications for Medical Leaders

- **Distinguish the two speeds.** AI's biology breakthroughs (structure, design, variant interpretation) are *proven and durable*. AI's drug-development payoff is *real at the front end, unproven at the finish line*. Budget, partnership and communication decisions should reflect that asymmetry.
- **"AI-discovered" is not a quality stamp.** No AI-originated drug is FDA-approved yet, and several have failed in Phase 2. Evaluate any candidate on its actual trial data and on the **strength of human genetic evidence** for its target — the single most reliable predictor of success.
- **Adopt the proven tools now.** AlphaFold/AlphaMissense-class tools are free or low-cost, widely validated, and useful today for research, variant triage and hypothesis generation. Treat their outputs as **prioritization aids, not diagnoses** — clinical action still requires corroboration under existing guidelines.
- **Watch the near-term operational wins.** Digital twins for trial control arms and multi-omics stratification in oncology are the most credible places to expect tangible value in the next few years; "individual digital-twin treatment selection" is not yet there.
- **Manage the hype cycle internally.** The gap between computational promise and clinical reality is the field's defining risk. Funding cycles for AI-biotech are volatile (mergers, layoffs, deprioritized pipelines). Set expectations on **decade-scale** timelines for AI to demonstrably change approved-medicine outcomes, while capturing **immediate** value in research productivity and trial design.

---

## Sources

- [The Nobel Prize in Chemistry 2024 — NobelPrize.org, 2024](https://www.nobelprize.org/prizes/chemistry/2024/press-release/)
- [Chemistry Nobel goes to developers of AlphaFold AI — Nature, 2024](https://www.nature.com/articles/d41586-024-03214-7)
- [Accurate structure prediction of biomolecular interactions with AlphaFold 3 — Nature, 2024](https://www.nature.com/articles/s41586-024-07487-w)
- [AlphaFold3 — why did Nature publish it without its code? — Nature, 2024](https://www.nature.com/articles/d41586-024-01463-0)
- [De novo design of protein structure and function with RFdiffusion — Nature, 2023](https://www.nature.com/articles/s41586-023-06415-8)
- [Atomically accurate de novo design of antibodies with RFdiffusion — Nature, 2025](https://www.nature.com/articles/s41586-025-09721-5)
- [De novo design of high-affinity protein binders with AlphaProteo — arXiv, 2024](https://arxiv.org/abs/2409.08022)
- [Simulating 500 million years of evolution with a language model (ESM3) — bioRxiv, 2024](https://www.biorxiv.org/content/10.1101/2024.07.01.600583v1)
- [AlphaFold3 in Drug Discovery: Capabilities, Limitations, and Applications — bioRxiv, 2025](https://www.biorxiv.org/content/10.1101/2025.04.07.647682v1.full)
- [How Good is AlphaFold3 at Ranking Drug Binding Affinities? — bioRxiv, 2025](https://www.biorxiv.org/content/10.1101/2025.05.27.656341v1.full)
- [Target identification and assessment in the era of AI — Nature Reviews Drug Discovery, 2026](https://www.nature.com/articles/s41573-026-01412-8)
- [AI approaches for the discovery and validation of drug targets — PMC, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11383977/)
- [A generative AI-discovered TNIK inhibitor for IPF: a randomized phase 2a trial (rentosertib) — Nature Medicine, 2025](https://www.nature.com/articles/s41591-025-03743-2)
- [Insilico Medicine announces positive topline Phase 2a results of ISM001-055 — PR Newswire, 2024](https://www.prnewswire.com/news-releases/insilico-medicine-announces-positive-topline-results-of-ism001-055-for-the-treatment-of-idiopathic-pulmonary-fibrosis-ipf-developed-using-generative-ai-302302583.html)
- [How successful are AI-discovered drugs in clinical trials? A first analysis (BCG) — Drug Discovery Today, 2024](https://www.sciencedirect.com/science/article/pii/S135964462400134X)
- [Isomorphic Labs announces $600 million funding — PR Newswire, 2025](https://www.prnewswire.com/news-releases/isomorphic-labs-announces-600-million-funding-to-further-develop-its-next-generation-ai-drug-design-engine-and-advance-therapeutic-programs-into-the-clinic-302415534.html)
- [Isomorphic Labs prepares to launch trials for AI-designed drugs — Clinical Trials Arena](https://www.clinicaltrialsarena.com/news/isomorphic-labs-prepares-trials-ai-designed-drugs/)
- [Exscientia FY2024 / Recursion combination filing — SEC, 2024](https://www.sec.gov/Archives/edgar/data/0001865408/000094787124000937/ss4137056_ex9901.htm)
- [Exscientia trims pipeline to focus on top cancer prospects — pharmaphorum](https://pharmaphorum.com/news/exscientia-trims-pipeline-focus-top-cancer-prospects)
- [BenevolentAI makes deep cuts after midphase flop — Fierce Biotech](https://www.fiercebiotech.com/biotech/benevolentai-makes-deep-cuts-after-midphase-flop-laying-180-and-shrinking-lab-footprint)
- [AI in drug discovery: 2025 in review — Drug Target Review, 2025](https://www.drugtargetreview.com/article/192951/ai-in-drug-discovery-2025-in-review/)
- [Accurate proteome-wide missense variant effect prediction with AlphaMissense — Science, 2023](https://www.science.org/doi/10.1126/science.adg7492)
- [Genome modelling and design across all domains of life with Evo 2 — Nature, 2026](https://www.nature.com/articles/s41586-026-10176-5)
- [Sequence modeling and design from molecular to genome scale with Evo — Arc Institute, 2024](https://arcinstitute.org/manuscripts/Evo.pdf)
- [AI-driven multi-omics integration in precision oncology — Clinical and Experimental Medicine, 2025](https://link.springer.com/article/10.1007/s10238-025-01965-9)
- [Advancing precision oncology with AI-powered genomic analysis — Frontiers in Pharmacology, 2025](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2025.1591696/full)
- [Enhancing randomized clinical trials with digital twins — npj Systems Biology and Applications, 2025](https://www.nature.com/articles/s41540-025-00592-0)
- [Digital twins, synthetic patient data, and in-silico trials: can they empower paediatric clinical trials? — Lancet Digital Health, 2025](https://www.thelancet.com/journals/landig/article/PIIS2589-7500(25)00007-X/fulltext)
