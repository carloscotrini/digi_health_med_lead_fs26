# Designing AI Interfaces for Human–Machine Teamwork

*The way an AI's answer is presented to a clinician — what it shows, how confident it sounds, and when it appears — can decide whether the human–AI team beats either alone or performs worse than the clinician unaided. The interface, not just the model's accuracy, is a patient-safety variable.*

**How to read the evidence labels.** Each major claim is tagged:
- **[Evidence]** — a study that measured the effect (still, in this field, usually a controlled reader study or vignette experiment, not a prospective outcomes trial).
- **[Early signal]** — a small, single-task, lab, or vignette HCI study; directionally useful but not generalizable.
- **[Perspective]** — an opinion, framing, or guidance document, not a measured result.

**Be candid about the field.** Almost all of the human-factors evidence below comes from controlled reader studies, online vignette surveys, and lab HCI experiments — not from prospective trials measuring patient outcomes. The findings are consistent and decision-relevant, but they tell us how clinicians *behave with prototypes*, not yet how a given interface changes mortality or downstream care. Treat them as strong design hypotheses, not settled clinical fact.

This brief is the **design response** to deep-dive 03 (automation bias). Deep-dive 03 documents the failure mode — clinicians over-trust confident, wrong AI. This brief asks: given that failure mode, *how should AI be presented* so the team does better, not worse?

## Why it matters to leaders

When you buy a clinical AI, you are buying a model **and** an interface — and the interface is doing as much clinical work as the algorithm. The same model, shown two different ways, can raise or lower a clinician's accuracy. That makes "how is the AI presented to my clinicians?" a procurement and patient-safety question, not a cosmetic one.

Three practical consequences for a leader:

- **Headline accuracy does not predict team performance.** A more accurate model with a persuasive interface can produce *worse* decisions than a less accurate model shown cautiously, because clinicians defer to it on the cases where it is wrong.
- **The interface is largely invisible in vendor materials.** AUC and sensitivity are advertised; "what does the clinician see, and in what order?" usually is not. You have to ask.
- **You can validate the interface, not just the model.** Human-factors testing — does clinician accuracy improve on a realistic mix of right *and wrong* AI outputs? — is a thing you can require in a pilot. The rest of this brief is the menu of design levers to ask about.

## From "AI vs. clinician" to human–AI teams

The right mental model is not "is the AI better than the doctor?" but "does the **team** — clinician plus AI — beat either one alone?" That property has a name: **complementarity**. The promise is real: in skin-cancer recognition, good AI support raised clinicians' diagnostic accuracy above either the AI or the physician alone, and the least-experienced clinicians gained the most **[Evidence]** [Tschandl et al., *Nature Medicine*, 2020]. But the same study warns that *poor* AI predictions can drag physicians' decisions down with them — collaboration cuts both ways.

The catch: complementarity is hard to achieve and frequently *not* achieved. Across many AI-assisted decision studies, teams often fail to beat the better of the two members — and a major reason is that AI **explanations increased the chance the human accepted the AI's recommendation regardless of whether it was right** **[Evidence]** [Bansal et al., *CHI*, 2021]. The human becomes a rubber stamp instead of a check.

The goal, in plain language, is **appropriate (calibrated) reliance**: the clinician follows the AI when it is right and overrides it when it is wrong. Two failure modes flank it:
- **Over-reliance** — accepting the AI even when one's own judgment or the evidence says otherwise (the automation-bias problem of deep-dive 03).
- **Under-reliance** — ignoring or distrusting the AI even when it is correct, so its value is wasted.

Good interface design is the work of moving a team toward appropriate reliance and away from both ditches. The trouble is that many "obvious" design choices — richer explanations, confident phrasing, showing the AI first — push *toward* over-reliance, not away from it.

## Design lever 1 — Explanation type (anchor: Prinster)

The intuition that "explainable AI" makes teams safer is only half true: **the *type* of explanation changes the outcome, and the most intuitive type can be the most dangerous.**

The anchor study compared two families of explanation in a chest-radiograph reading task with **220 physicians** (132 radiologists, 88 non-radiologists), each reading 8 cases **[Evidence]** [Prinster et al., *Radiology*, 2024]:
- **Local explanations** — feature/saliency style: a highlighted region of the image ("here is the area of concern").
- **Global explanations** — prototype style: "this looks like these other known examples."

Findings:
- **When the AI was right, local explanations helped more** — accuracy 92.8% (local) vs 85.3% (global).
- **When the AI was wrong, both collapsed and there was no meaningful difference** — accuracy ~23.6% (local) vs ~26.1% (global). The explanation did not protect clinicians from bad advice.
- **Physicians showed more rapid trust ("simple trust") in local explanations regardless of correctness**, including when the advice was incorrect — i.e., the vivid "highlighted region" invited over-trust precisely when it should have invited scrutiny.

The leadership takeaway: a localizing overlay is persuasive. It *feels* like proof. That makes it excellent when the AI is right and hazardous when it is wrong — and the interface cannot tell the clinician which case they are in. Do not assume "more explanation = safer." Ask which explanation type a product uses and what was measured on *wrong*-AI cases.

## Design lever 2 — Uncertainty & deferral

Two related levers move a team toward calibrated reliance: communicating *how confident* the AI is, and letting the AI *step back* on cases it is likely to get wrong.

**Calibrated confidence.** A confidence number is only useful if it is *calibrated* — i.e., the cases the AI calls "80% confident" really are right about 80% of the time. A crisp, confident verdict invites deference (deep-dive 03); a calibrated, hedged output invites scrutiny on the hard cases. This is a design hypothesis the field broadly endorses **[Perspective]**, but note that uncertainty displays are not a guaranteed fix — clinicians can still anchor on a number.

**Complementarity-driven deferral.** Rather than always showing an answer, the system can *decide who should decide*: handle the cases it is reliably good at, and **defer the rest to the clinician**. The CoDoC approach learns when to trust the AI versus the clinical workflow, using the AI's own confidence **[Evidence]** [Dvijotham et al., *Nature Medicine*, 2023]. In retrospective evaluation on real screening data:
- For **breast-cancer screening**, compared with a UK double-reading-with-arbitration program, deferral cut false positives by ~25% at the same false-negative rate, with a ~66% reduction in second-reader workload.
- For **tuberculosis triage**, it achieved a 5–15% reduction in false positives at the same false-negative rate versus standalone AI or the clinical workflow alone.

Honest caveat: CoDoC is a *retrospective* demonstration on existing datasets, not a prospective deployment trial, and its gains depend on the AI's confidence scores being well-calibrated. But the design principle is the most direct answer to the complementarity problem: don't make the AI weigh in on everything — route hard cases to humans.

## Design lever 3 — Workflow & timing ("who goes first")

*When* the AI speaks is itself a design choice with measurable effects.

**AI-first anchors the reader.** Showing the AI's inference before the clinician forms a view risks **anchoring** — the clinician's read drifts toward the AI's. A controlled clinical-imaging study compared a **one-step** workflow (AI shown together with the image) against a **two-step** workflow (clinician records a provisional read *first*, then sees the AI) and measured anchoring, agreement, time, and confidence **[Evidence]** [Fogliato et al., *FAccT*, 2022]. This is the experimental basis for the "read-then-reveal" recommendation in deep-dive 03. (The trade-offs are real: delaying the AI costs time and can reduce its uptake on the cases where it would have helped — under-reliance — so timing is a tuning knob, not a free win.)

**Cognitive forcing functions.** A complementary tactic is to design small frictions that make the clinician *think* before accepting the AI. A lab study found that **cognitive forcing functions reduced over-reliance on incorrect AI** compared with simply showing an explanation — for example, asking the user to commit to an answer before revealing the AI, or showing the explanation only on demand **[Early signal]** [Buçinca et al., *CSCW*, 2021]. Two caveats this study itself raises: the interventions that reduced over-reliance were also rated as **more effortful and less liked**, and they helped people high in "need for cognition" more than others. Friction works, but it has a usability cost and is not uniform across users.

**On-demand AI.** A middle path: keep the AI available but not automatically displayed, so the clinician pulls it in when they want a second opinion rather than being shown an answer up front. This reduces anchoring at the cost of relying on the clinician to ask — promising in principle, but not yet backed by strong clinical-outcome evidence **[Perspective]**.

## Design lever 4 — Framing, labeling & trust calibration

How the advice is *labeled and worded* — independent of its content — shifts reliance.

In a study where physicians received chest-X-ray advice that was sometimes wrong, the *same* advice was labeled as coming from either an AI or a human expert (all advice was in fact human-generated) **[Evidence]** [Gaube et al., *npj Digital Medicine*, 2021]. Findings:
- **Inaccurate advice degraded diagnostic accuracy regardless of its labeled source** — bad advice hurt whether it was attributed to AI or to a human.
- **Radiologists (the task experts) rated the advice as lower quality when it was labeled "AI"; less-expert physicians did not** — i.e., source labeling interacts with expertise. Lower-task-expertise physicians were markedly more "susceptible" (more likely to follow inaccurate advice) than the experts.

The leadership takeaway: framing is a lever, but a blunt one. You cannot simply label something "AI" or "human" and reliably get safer behavior — the effect depends on who is reading and how expert they are. And the dominant effect is sobering: **wrong advice hurts regardless of how it is framed.** This is the over-/under-reliance trade-off in miniature — every nudge that increases trust to fix under-reliance also increases the risk of over-reliance on the wrong cases.

## Explanations are not a panacea

The single most important corrective to "just add explainability": **explanations do not reliably protect clinicians from a biased or wrong model — and can fail to mitigate real harm.**

The clearest demonstration is a randomized clinical vignette survey of **457 hospitalist physicians, NPs, and PAs across 13 US states**, who diagnosed the cause of acute respiratory failure (pneumonia, heart failure, or COPD) with AI support **[Evidence]** [Jabbour et al., *JAMA*, 2023]:
- **Standard (accurate) AI predictions improved clinicians' diagnostic accuracy.**
- **Systematically *biased* AI predictions reduced diagnostic accuracy** — the AI dragged clinicians down.
- **Commonly used image-based (saliency-map) explanations did *not* mitigate the harm** of the biased model. Showing clinicians "where the model looked" did not rescue them from following a biased model's wrong conclusions.

This is the empirical refutation of the comfortable assumption that an explanation lets a clinician "catch" a bad model. It dovetails with the Prinster and Bansal findings: explanations increase acceptance and trust more reliably than they increase *appropriate* trust. For a leader, this means an "explainable AI" label is **not** a safety guarantee, and a vendor's saliency map is not evidence that clinicians will catch the model's errors. Demand the *measured* effect on wrong-AI cases instead.

## Guidance & standards

The human-factors view of clinical AI is increasingly backed by formal guidance — useful both as procurement leverage and as a checklist:

- **FDA — *Applying Human Factors and Usability Engineering to Medical Devices* (2016).** Establishes that device safety depends on validated *use*, not just the device in isolation; manufacturers are expected to conduct human-factors/usability studies to minimize use-error and resulting harm **[Perspective/guidance]** [FDA, 2016]. For a software/AI device, this is the regulatory hook for asking "show me the human-factors validation."
- **Guidelines for Human-AI Interaction (Amershi et al., CHI 2019).** Eighteen broadly applicable, evidence-informed design guidelines covering how an AI system should behave initially, during use, **when it is inevitably wrong**, and over time — e.g., make clear what the system can do and how well, scope services to context, support efficient correction and dismissal **[Perspective]** [Amershi et al., *CHI*, 2019]. A practical lens for reviewing any AI interface.
- **DECIDE-AI (Vargas et al. / DECIDE-AI Steering Group, *Nature Medicine* 2022).** A consensus reporting guideline specifically for the *early-stage clinical evaluation* of AI decision-support systems, with an explicit emphasis on **human-factors assessment, safety, and reporting of errors/malfunctions** **[Perspective/guidance]** [DECIDE-AI Steering Group, *Nature Medicine*, 2022]. Ask whether a product's early-stage studies were reported against it.

Together these say the same thing this brief argues from the evidence: evaluate the *human–AI system in use*, not the model on a benchmark.

## So what — for a medical leader

The interface is a clinical variable you can specify, test, and contract on. Concretely:

- **Require human-factors / interface validation, not just model metrics.** In any pilot, measure clinician accuracy on a realistic mix of *correct and incorrect* AI outputs — the wrong-AI cases are where over-reliance shows up. A vendor who only reports accuracy when the AI is right is hiding the risk.
- **Ask the vendor how the AI is presented**, specifically:
  - *What does the clinician see?* Explanation type — a highlighted region (local/saliency) or comparison to known examples (global/prototype)? Remember local overlays drive over-trust on wrong cases [Prinster, 2024].
  - *What is the default reliance behavior?* Is the AI shown automatically (anchoring risk) or on demand? Is there a read-then-reveal option [Fogliato, 2022]?
  - *How is confidence and uncertainty conveyed, and is it calibrated?* Does the system **defer/abstain** on hard cases and route them to a clinician [Dvijotham, 2023]?
  - *Where in the workflow does it sit — who goes first?* And is there any cognitive forcing function to keep the clinician engaged [Buçinca, 2021]?
- **Treat "explainable AI" claims with suspicion.** A saliency map is not proof clinicians will catch errors; biased models harmed clinicians *despite* explanations [Jabbour, 2023]. Ask for the measured wrong-AI effect.
- **Add an interface dimension to the vendor scorecard.** The current scorecard (`../../toolkit/vendor-evaluation/scorecard.md`) covers workflow/integration fit (row e) but not *how the AI's output is presented and the default reliance behavior*. Recommend a new row — "AI presentation & reliance design": explanation type, who-goes-first, confidence/deferral, and human-factors validation on wrong-AI cases — gated like the others.
- **Cross-link the failure mode and the fix.** Pair this brief with deep-dive 03 (automation bias) in training: 03 shows clinicians *will* over-rely on confident wrong AI; this brief shows the design levers (read-then-reveal, deferral, cognitive forcing, cautious explanation) that push back. Neither the model nor the clinician alone makes the team safe — the interface does much of that work.

## Sources

> Good-quality AI support raised clinicians' skin-cancer diagnostic accuracy above either AI or physician alone, with the least-experienced gaining most — but poor AI predictions dragged physicians' decisions down [Tschandl et al., *Nature Medicine*, 2020].

> AI explanations increased the chance that humans accepted the AI's recommendation regardless of whether it was correct, so teams often failed to achieve complementary performance [Bansal et al., *CHI*, 2021].

> Among 220 physicians reading chest radiographs, local (saliency) explanations beat global (prototype) ones when the AI was right (92.8% vs 85.3%) but not when it was wrong (~23.6% vs ~26.1%), and physicians showed more rapid trust in local explanations even on incorrect advice [Prinster et al., *Radiology*, 2024].

> A complementarity-driven deferral system (CoDoC) that routes hard cases to clinicians cut false positives by ~25% at equal false-negative rate in breast screening (with ~66% less second-reader workload) and 5–15% in TB triage [Dvijotham et al., *Nature Medicine*, 2023].

> Showing the AI inference only after the clinician records a provisional read ("two-step") versus alongside the image ("one-step") changes anchoring, agreement, time, and confidence in clinical imaging [Fogliato et al., *FAccT*, 2022].

> Cognitive forcing functions reduced over-reliance on incorrect AI relative to simply showing an explanation, but were rated more effortful and less liked and helped high-need-for-cognition users most [Buçinca et al., *CSCW*, 2021].

> The same chest-X-ray advice degraded diagnostic accuracy when inaccurate regardless of whether it was labeled "AI" or "human"; radiologists rated AI-labeled advice as lower quality while less-expert physicians did not [Gaube et al., *npj Digital Medicine*, 2021].

> In a randomized vignette survey of 457 clinicians, biased AI predictions reduced diagnostic accuracy and commonly used image-based (saliency) explanations did not mitigate the harm [Jabbour et al., *JAMA*, 2023].

> Eighteen design guidelines specify how AI systems should behave initially, during use, when wrong, and over time [Amershi et al., *CHI*, 2019].

> A consensus reporting guideline for early-stage clinical evaluation of AI decision-support systems emphasizes human-factors assessment, safety, and reporting of errors [DECIDE-AI Steering Group, *Nature Medicine*, 2022].

> Medical-device safety depends on validated human use; manufacturers should apply human-factors/usability engineering to minimize use error and harm [FDA, 2016].

### Full reference list

- Tschandl P, Rinner C, Apalla Z, et al. "Human–computer collaboration for skin cancer recognition." *Nature Medicine* 26:1229–1234 (2020). DOI: 10.1038/s41591-020-0942-0. https://www.nature.com/articles/s41591-020-0942-0 (paywalled — see `sources.md`).
- Bansal G, Wu T, Zhou J, Fok R, Nushi B, Kamar E, Ribeiro MT, Weld D. "Does the Whole Exceed its Parts? The Effect of AI Explanations on Complementary Team Performance." *CHI* (2021). DOI: 10.1145/3411764.3445717. arXiv: https://arxiv.org/abs/2006.14779 (open access; PDF saved locally).
- Prinster D, Mahmood A, Saria S, Jeudy J, Lin CT, Yi PH, Huang C-M. "Care to Explain? AI Explanation Types Differentially Impact Chest Radiograph Diagnostic Performance and Physician Trust in AI." *Radiology* 313(2):e233261 (2024). DOI: 10.1148/radiol.233261. https://pmc.ncbi.nlm.nih.gov/articles/PMC11605106/ (open access; PDF saved locally, also held in deep-dive 03).
- Dvijotham K, Winkens J, Barsbey M, et al. "Enhancing the reliability and accuracy of AI-enabled diagnosis via complementarity-driven deferral to clinicians." *Nature Medicine* 29:1814–1820 (2023). DOI: 10.1038/s41591-023-02437-x. https://www.nature.com/articles/s41591-023-02437-x (paywalled — see `sources.md`).
- Fogliato R, Chappidi S, Lungren M, Fitzke M, Parkinson M, Wilson D, Fisher P, Horvitz E, Inkpen K, Nushi B. "Who Goes First? Influences of Human-AI Workflow on Decision Making in Clinical Imaging." *ACM FAccT* (2022). DOI: 10.1145/3531146.3533193. arXiv: https://arxiv.org/abs/2205.09696 (open access; PDF saved locally).
- Buçinca Z, Malaya MB, Gajos KZ. "To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making." *Proc. ACM Human-Computer Interaction* 5, CSCW1 (2021). DOI: 10.1145/3449287. arXiv: https://arxiv.org/abs/2102.09692 (open access; PDF saved locally).
- Gaube S, Suresh H, Raue M, et al. "Do as AI say: susceptibility in deployment of clinical decision-aids." *npj Digital Medicine* 4:31 (2021). DOI: 10.1038/s41746-021-00385-9. https://pmc.ncbi.nlm.nih.gov/articles/PMC7896064/ (open access; PDF saved locally).
- Jabbour S, Fouhey D, Shepard S, et al. "Measuring the Impact of AI in the Diagnosis of Hospitalized Patients: A Randomized Clinical Vignette Survey Study." *JAMA* 330(23):2275–2284 (2023). DOI: 10.1001/jama.2023.22295. https://pmc.ncbi.nlm.nih.gov/articles/PMC10731487/ (open access via PMC; PDF saved locally).
- Amershi S, Weld D, Vorvoreanu M, Fourney A, Nushi B, Collisson P, Suh J, Iqbal S, Bennett PN, Inkpen K, Teevan J, Kikin-Gil R, Horvitz E. "Guidelines for Human-AI Interaction." *CHI* (2019). DOI: 10.1145/3290605.3300233. https://www.microsoft.com/en-us/research/wp-content/uploads/2019/01/Guidelines-for-Human-AI-Interaction-camera-ready.pdf (open access; PDF saved locally).
- DECIDE-AI Steering Group. "Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI." *Nature Medicine* 28(5):924–933 (2022). DOI: 10.1038/s41591-022-01772-9. https://www.nature.com/articles/s41591-022-01772-9 (paywalled — see `sources.md`).
- U.S. Food and Drug Administration. "Applying Human Factors and Usability Engineering to Medical Devices." Guidance for Industry and FDA Staff (2016). https://www.fda.gov/regulatory-information/search-fda-guidance-documents/applying-human-factors-and-usability-engineering-medical-devices

*Locally saved open-access PDFs: see `sources.md` for download status of each. Paywalled items (Tschandl, Dvijotham/CoDoC, DECIDE-AI) are captured as citation + abstract in `sources.md`.*
