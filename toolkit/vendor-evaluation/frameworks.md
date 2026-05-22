# Frameworks reference sheet

*Each scorecard dimension maps to one or more real, published frameworks you can
cite when you push back on a vendor. Use this sheet to say "we evaluate against
CHAI / FUTURE-AI / FDA guidance" rather than "we have concerns." One paragraph
each: what it is, and what it gives a buyer. All citations were verified in May
2026.*

## CHAI — Coalition for Health AI (assurance standards & "nutrition labels")

CHAI is a multi-stakeholder non-profit (health systems, vendors, academia, with
federal engagement) that publishes voluntary assurance standards for health AI.
Its flagship buyer-facing artifact is the **Applied Model Card** — a "nutrition
label" template (open-sourced on GitHub) that standardizes disclosure of a
model's intended use, training data, known risks and limitations, bias-mitigation
approach, performance, and ongoing maintenance. CHAI is also building a
certification scheme for independent **assurance labs** that test models. *What
it gives a buyer:* a ready-made checklist of what a vendor should disclose, and a
common format that maps directly to scorecard dimensions (a), (b), (d), (f).
Built to align with the ONC HTI-1 rule (below). [CHAI, *Assurance Lab
Certification and "Nutrition Label" for Health AI*, 2024].

## FUTURE-AI (international consensus guideline, BMJ)

FUTURE-AI is an international consensus guideline (118 experts, 51 countries) for
trustworthy and deployable AI in healthcare, organized around six principles
spelled out by its name — **F**airness, **U**niversality, **T**raceability,
**U**sability, **R**obustness, **E**xplainability — with 30 concrete
recommendations spanning design, development, validation, and deployment. *What
it gives a buyer:* a principled vocabulary and a 30-item yardstick to ask
"does this product address fairness, robustness to our setting, traceability
(audit trail), and explainability?" — supporting dimensions (a), (c), (d), (e),
(f). [Lekadir et al., "FUTURE-AI: international consensus guideline for
trustworthy and deployable artificial intelligence in healthcare," *BMJ*, 2025;
388:e081554]. *(Note: DOI registered as bmj-2024-081554; final article published
2025.)*

## TRIPOD+AI (reporting guideline, BMJ 2024)

TRIPOD+AI is the 2024 update of the TRIPOD reporting standard for clinical
prediction models, covering both regression and machine-learning methods. It
specifies what a study *must report* — data, population, outcome definition,
validation approach, performance, and fairness considerations — for the result
to be credible. *What it gives a buyer:* a fast credibility filter for a
vendor's evidence (dimension a). If the published study can't be matched against
the TRIPOD+AI checklist, treat the evidence as weak. [Collins et al., "TRIPOD+AI
statement: updated guidance for reporting clinical prediction models...," *BMJ*,
2024; 385:e078378].

## DECIDE-AI (early-stage clinical evaluation reporting guideline)

DECIDE-AI is a consensus reporting guideline for the *early-stage clinical
evaluation* of AI-driven decision-support systems — the human-factors and
small-scale live-use stage between offline accuracy and a full trial. It
emphasizes safety, real clinician interaction, and implementation factors. *What
it gives a buyer:* the standard for what a credible **pilot** report should
contain — directly relevant to dimensions (c) local validation and (e) workflow
fit. [Vasey et al., "Reporting guideline for the early-stage clinical evaluation
of decision support systems driven by artificial intelligence: DECIDE-AI,"
*Nature Medicine*, 2022; 28:924–933 (also *BMJ*, 2022)].

## FDA PCCP guidance (Predetermined Change Control Plan, 2024)

The FDA's final guidance (December 2024) lets manufacturers of AI-enabled
devices pre-specify a **Predetermined Change Control Plan** — the planned future
modifications, the method to develop/validate them, and an impact assessment —
so the model can be updated *after* clearance without a new submission. In 2025
the FDA, Health Canada, and the UK MHRA issued joint guiding principles (changes
must be focused, risk-based, and evidence-based). *What it gives a buyer:* the
language to ask dimension (b) precisely — "Is there a PCCP? What exactly is it
allowed to change, and what re-validation is triggered?" A model can legitimately
change after you buy it; the PCCP is where you learn how. [FDA, "Marketing
Submission Recommendations for a Predetermined Change Control Plan for Artificial
Intelligence-Enabled Device Software Functions," final guidance, 2024].

## WHO 2024 guidance on large multi-modal models (LMMs)

The WHO's January 2024 guidance gives 40+ recommendations on the ethics and
governance of large multi-modal models (systems that take text/images/etc. and
generate varied outputs) across five health uses: diagnosis/clinical care,
patient-guided use, clerical/administrative tasks, education, and research/drug
development. It addresses governments, developers, and providers. *What it gives
a buyer:* a governance backbone for the highest-uncertainty category
(generative/LLM tools) — accountability, oversight, and risk duties that inform
dimensions (f), (g), (h). [WHO, "Ethics and governance of artificial
intelligence for health: Guidance on large multi-modal models," 2024].

## ONC HTI-1 rule (algorithm / predictive-DSI transparency)

The US ONC HTI-1 final rule (published Dec 2023; the predictive
**Decision Support Intervention** criterion effective Jan 1, 2025) requires
certified EHRs to surface a defined set of **source attributes** — 31 attributes
across nine categories covering how a predictive model was developed, how it
performs, and how it is maintained/validated for fairness — to the end user.
*What it gives a buyer:* if a predictive tool runs inside a certified EHR, the
vendor is *required* to provide this transparency package; ask for it directly.
Supports dimensions (a), (b), (d), (f). [ONC/HHS, "Health Data, Technology, and
Interoperability: Certification Program Updates, Algorithm Transparency, and
Information Sharing (HTI-1)," final rule, 2024].

## FAVES principles (Fair, Appropriate, Valid, Effective, Safe)

FAVES is the plain-language outcome standard adopted by HHS / the White House
voluntary-commitments effort and embedded in the HTI-1 rule: health AI should be
**F**air, **A**ppropriate, **V**alid, **E**ffective, and **S**afe. *What it gives
a buyer:* a memorable five-word test to apply to any product and to anchor a
board-level conversation — Fair (equity, dim. d), Appropriate (right use, dim.
b/e), Valid and Effective (evidence, dim. a/c), Safe (monitoring/liability, dim.
f/h). [HHS, "Fact Sheet: Voluntary Commitments from Leading Healthcare Companies
to Harness the Potential and Manage the Risks Posed by AI," 2023; FAVES embedded
in ONC HTI-1, 2024].

## Human-factors & interaction design (for dimension k)

How an AI is *presented* — explanation type, confidence/uncertainty, and where
it sits in the workflow — measurably changes clinician performance and trust, so
the interaction must be designed and tested, not assumed. Two anchors: the
**FDA's human-factors / usability-engineering** expectations for medical devices
(evidence that the device can be used safely *as presented*), and the HCI
**"Guidelines for Human-AI Interaction"** (Amershi et al., CHI 2019; 18 design
guidelines — e.g., make clear what the system can do, show contextually relevant
information, support efficient correction). *What it gives a buyer:* the basis to
ask dimension (k) — "show me the human-factors / reader testing of how clinicians
use this output, *including when the AI is wrong*." See **deep-dive 08 (human–AI
teaming)** for the underlying evidence (Prinster, Jabbour, Gaube, Fogliato,
Buçinca, Bansal). [FDA, *Applying Human Factors and Usability Engineering to
Medical Devices*, 2016; Amershi et al., "Guidelines for Human-AI Interaction,"
*CHI*, 2019].

---

## Sources

- CHAI. "CHAI Advances Assurance Lab Certification and 'Nutrition Label' for Health AI." Coalition for Health AI (2024). https://www.chai.org/blog/chai-advances-assurance-lab-certification-and-nutrition-label-for-health-ai
- Lekadir, K. et al. "FUTURE-AI: international consensus guideline for trustworthy and deployable artificial intelligence in healthcare." *BMJ* (2025); 388:e081554. https://pmc.ncbi.nlm.nih.gov/articles/PMC11832024/
- Collins, G.S. et al. "TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods." *BMJ* (2024); 385:e078378. https://pubmed.ncbi.nlm.nih.gov/38626949/
- Vasey, B. et al. "Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI." *Nature Medicine* (2022); 28:924–933. https://www.nature.com/articles/s41591-022-01772-9
- FDA. "Marketing Submission Recommendations for a Predetermined Change Control Plan for Artificial Intelligence-Enabled Device Software Functions" (final guidance, 2024). https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence
- WHO. "Ethics and governance of artificial intelligence for health: Guidance on large multi-modal models" (2024). https://www.who.int/publications/i/item/9789240084759
- ONC/HHS. "Health Data, Technology, and Interoperability: Certification Program Updates, Algorithm Transparency, and Information Sharing (HTI-1)" (final rule, 2024). https://www.federalregister.gov/documents/2024/01/09/2023-28857/health-data-technology-and-interoperability-certification-program-updates-algorithm-transparency-and
- HHS. "Fact Sheet: Biden-Harris Administration Announces Voluntary Commitments from Leading Healthcare Companies to Harness the Potential and Manage the Risks Posed by AI" (2023). https://www.hhs.gov/about/news/2023/12/14/fact-sheet-biden-harris-administration-announces-voluntary-commitments-leading-healthcare-companies-harness-potential-manage-risks-posed-ai.html
- Amershi, S. et al. "Guidelines for Human-AI Interaction." *CHI* (2019). https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/
- FDA. "Applying Human Factors and Usability Engineering to Medical Devices" (final guidance, 2016). https://www.fda.gov/regulatory-information/search-fda-guidance-documents/applying-human-factors-and-usability-engineering-medical-devices
