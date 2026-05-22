# Sources — Automation bias in medical AI

**PDF download status:** the two open-access papers are saved locally —
`paper-goddard-jamia-2012.pdf` and `paper-prinster-radiology-2024.pdf`. The
anchor study (Dratsch et al., *Radiology* 2023) is paywalled and Cloudflare-
protected on RSNA, so no PDF could be retrieved; its abstract and verified
figures are captured below.

## Primary source (paywalled — abstract only)

**Dratsch T, Chen X, Rezazade Mehrizi M, Kloeckner R, Mähringer-Kunz A, Püsken M, Baeßler B, Sauer S, Maintz D, Pinto dos Santos D.**
"Automation Bias in Mammography: The Impact of Artificial Intelligence BI-RADS Suggestions on Reader Performance."
*Radiology* 307(4): e222176 (2023). DOI: 10.1148/radiol.222176.
Link: https://pubs.rsna.org/doi/full/10.1148/radiol.222176

**Status: paywalled — abstract only.** PDF download was attempted via curl against
`https://pubs.rsna.org/doi/pdf/10.1148/radiol.222176`; the server returned a
Cloudflare challenge page (HTML, ~5.5 KB), not a PDF. No valid PDF could be
retrieved.

### Abstract / key details (fetched via WebFetch from the article page)

The study examined how automation bias — the tendency to favor automated system
suggestions — affects radiologists reading mammograms with AI support. Incorrect
AI predictions substantially impaired performance across all experience levels;
inexperienced readers were most vulnerable when the system suggested elevated
BI-RADS categories, while experienced readers were comparatively more resilient
to flawed recommendations (but still markedly impaired).

**Participants:** 27 radiologists — 11 inexperienced (< 2 months), 11 moderately
experienced (avg. ~13 months), 5 very experienced (avg. ~129.6 months / 10.8 years).

**Materials:** 50 mammograms (four standard views each), spanning BI-RADS 2–5.
AI showed a BI-RADS suggestion plus a heat map (red = suspicious, green = benign).

**Manipulation:** First 10 cases had correct AI suggestions (to build trust). Of
the remaining 40, 12 had incorrect suggestions (6 suggesting a higher category,
6 a lower category); 28 were correct.

**Accuracy — correct AI vs. incorrect AI:**
- Inexperienced: 79.7% → 19.8% (P < .001)
- Moderately experienced: 81.3% → 24.8% (P < .001)
- Very experienced: 82.3% → 45.5% (P = .003)

**Errors of commission** (following incorrect *higher* suggestions): experience
strongly protective — inexperienced mean degree 4.0, moderate 2.4, very
experienced 1.2 (≈71% less bias than novices). **Errors of omission** (following
incorrect *lower* suggestions): no significant difference across experience —
all groups similarly vulnerable.

## Related, verifiable automation-bias literature

**Goddard K, Roudsari A, Wyatt JC.** "Automation bias: a systematic review of
frequency, effect mediators, and mitigators." *Journal of the American Medical
Informatics Association (JAMIA)* 19(1): 121–127 (2012).
DOI: 10.1136/amiajnl-2011-000089.
Open access: https://pmc.ncbi.nlm.nih.gov/articles/PMC3240751/
PubMed: https://pubmed.ncbi.nlm.nih.gov/21685142/
— Foundational systematic review defining automation bias in clinical decision
support; documents errors of commission and omission and notes that decision
support, while improving performance overall, introduces new errors that are
often unrecognized.
**Saved locally as `paper-goddard-jamia-2012.pdf`** (open access; verified PDF, 7 pages).

**Prinster D, Mahmood A, Saria S, Jeudy J, Lin CT, Yi PH, Huang C-M.** "Care to Explain? AI
Explanation Types Differentially Impact Chest Radiograph Diagnostic Performance
and Physician Trust in AI." *Radiology* 313(2):e233261 (2024). DOI: 10.1148/radiol.233261.
Open access via PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC11605106/
RSNA news summary: https://www.rsna.org/news/2024/november/ai-influences-diagnostic-decisions
**Saved locally as `paper-prinster-radiology-2024.pdf`** (open access; verified PDF, ~1.6 MB).
— Multi-site reader study (220 physicians, 8 chest X-ray cases). When AI advice
was incorrect, *local* feature-highlighting explanations led to lower accuracy
(~23.6%) than *global* prototype explanations (~26.1%); physicians rapidly
accepted wrong AI advice when shown "highlighted areas of concern" — evidence
that some explanation designs deepen over-reliance.
