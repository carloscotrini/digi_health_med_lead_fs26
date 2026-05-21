# CLAUDE.md — Repository guidance

## What this repository is

A working space to **brainstorm and develop material for a one-day workshop
titled "AI for Medical Leaders" (FS26)**. The audience is medical
professionals and healthcare decision-makers who are **not** AI specialists.

## Who the material is for

- **Audience:** clinicians, clinic/department heads, hospital executives,
  policymakers in healthcare.
- **Assumed background:** strong medical/clinical and organizational knowledge;
  little to no machine-learning background.
- **Tone:** clear, credible, decision-oriented. Explain *why it matters to
  them*. Avoid jargon; when a technical term is unavoidable, define it plainly.

## Working principles

1. **Evidence first.** Prefer peer-reviewed papers and reputable institutions.
   Cite sources (title, venue, year, link). Distinguish demonstrated results
   from hype, pilots, and aspirations.
2. **Be honest about limitations.** Medical leaders need to know failure modes,
   risks, and open questions as much as the success stories.
3. **Decision-relevant.** For each topic, surface the "so what" for a leader:
   what to adopt, what to watch, what to be cautious about.
4. **Stay current.** Today is 2026; favor 2024–2026 sources. Note when a
   finding is preliminary or contested.

## Repository conventions

- `research/<NN-block-name>/report.md` — one research summary per thematic block.
- `research/<NN-block-name>/CLAUDE.md` — scope and instructions for that block.
- `synthesis/unified-report.md` — integrated cross-block narrative.
- `deep-dives/<NN-topic>/report.md` — focused follow-up brief on a single
  topic, with the primary paper(s) saved alongside it (open-access PDFs as
  `paper*.pdf`; paywalled ones as a citation + abstract in `sources.md`).
- `toolkit/<name>/` — practical, participant-facing materials (scorecards,
  exercises, reference sheets) used in or taken home from the workshop, as
  opposed to the background evidence in `research/` and `synthesis/`.
- Every folder carries a `CLAUDE.md` describing its purpose.
- Markdown for all documents. Keep reports skimmable: headers, short
  paragraphs, bulleted takeaways, and a clear sources list.

## Citation format

Use a consistent inline style and a Sources section, e.g.:

> Foundation models can generalize across clinical tasks with limited labels
> [Moor et al., *Nature*, 2023].

```
## Sources
- Moor, M. et al. "Foundation models for generalist medical AI." *Nature* (2023). https://...
```

When you cannot verify a claim against a real source, say so explicitly rather
than inventing a citation.
