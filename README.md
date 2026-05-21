# Digital Health — AI for Medical Leaders (FS26)

Materials, research, and planning for a **one-day workshop** that introduces
**AI in medicine** to **medical leaders** — clinicians, department heads,
hospital executives, and decision-makers who want to understand how artificial
intelligence is reshaping healthcare and what it means for their organizations.

## Goals of the workshop

By the end of the day, participants should be able to:

1. **Understand the landscape** — what modern AI (foundation models, LLMs,
   multimodal and generative AI) actually is, and where it is realistically
   headed in medicine.
2. **Recognize the main applications** — across diagnostics and imaging, drug
   discovery and precision medicine, and clinical workflow and operations.
3. **Reason about impact** — how AI changes clinical work, patient outcomes,
   and the economics of care.
4. **Lead responsibly** — evaluate evidence, navigate regulation and ethics,
   and make sound adoption and governance decisions.

The audience is **non-technical medical professionals**. Material should
prioritize clarity, credible evidence, and decision-relevant takeaways over
mathematical or implementation detail.

## Repository structure

```
.
├── README.md                  ← you are here
├── CLAUDE.md                  ← guidance for AI assistants working in this repo
├── research/                  ← evidence base, organized into thematic blocks
│   ├── CLAUDE.md
│   ├── 01-foundations-future/         Future of AI in medicine; foundation models, LLMs
│   ├── 02-diagnostics-imaging/        Radiology, pathology, and diagnostic AI
│   ├── 03-drug-discovery-genomics/    Drug discovery, genomics, precision medicine
│   ├── 04-clinical-workflow-operations/  Documentation, decision support, operations
│   └── 05-ethics-regulation-governance/  Safety, bias, regulation, leadership
└── synthesis/                 ← unified report drawing across all blocks
    └── CLAUDE.md
```

Each research block contains a `report.md` summarizing recent, credible work
(peer-reviewed papers, leading AI/medicine conferences, and reputable
institutions), plus a `CLAUDE.md` describing that block's scope.

## How the evidence base was built

Research was produced by parallel AI research agents, one per thematic block,
each tasked with surveying recent literature from prestigious venues
(e.g., *Nature Medicine*, *NEJM AI*, *The Lancet Digital Health*, *JAMA*,
NeurIPS, ICML, MICCAI, CHIL, ML4H) and reputable institutions. A final
synthesis agent integrated the block reports into a single narrative in
`synthesis/`.

> **Note:** Reports are research summaries intended to inform workshop design.
> Always verify specific claims and statistics against the cited primary
> sources before presenting them as fact.
