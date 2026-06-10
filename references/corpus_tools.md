# Corpus Tools

Use this file when the user wants the scholar profile to become a reusable knowledge base, not just a one-time report.

## When to Recommend a Local Corpus

Recommend a local corpus when:

- the scholar has more than 20 papers,
- the user wants to ask follow-up questions across papers,
- the user has PDFs, BibTeX, Zotero exports, CVs, or publication lists,
- the task requires exact quotes, equations, figures, or implementation details,
- the user wants to update the profile over time.

## PaperQA2-Style Workflow

Use this pattern when the environment supports PaperQA2 or another scientific RAG backend:

1. Create a folder for the scholar's papers.
2. Add PDFs or text files with stable filenames: `YEAR_short-title.pdf`.
3. Keep a manifest table with title, year, DOI/arXiv/PubMed ID, source URL, and identity confidence.
4. Build or reuse the index.
5. Ask grounded questions such as:
   - "What problems recur across this scholar's 2021-2026 papers?"
   - "Which papers introduce datasets, systems, or methods?"
   - "What limitations are repeatedly mentioned?"
   - "Which recent papers support future direction X?"
6. Cite retrieved papers and page/section evidence when available.

Do not let RAG output replace metadata verification. Use it for reading and synthesis after identity and publication records are cleaned.

## paperpipe / papi-Style Workflow

Use this pattern when the user wants local paper management:

1. Add papers by DOI, arXiv ID, URL, title, or local PDF.
2. Keep notes for each paper: problem, method, contribution, evidence, limitations, relation to scholar trajectory.
3. Use exact paper text, equations, LaTeX source, figures, and implementation notes when available.
4. Use cross-paper ask/compare features for method evolution, representative-paper choice, and future-direction evidence.

Recommended metadata fields:

| Field | Purpose |
|---|---|
| `scholar_profile_id` | Link paper to this scholar profile. |
| `identity_confidence` | Avoid same-name contamination. |
| `theme` | Enable taxonomy and learning path. |
| `phase` | Enable research trajectory. |
| `evidence_role` | Gateway, foundation, method, bridge, frontier, outlier. |
| `source_urls` | Preserve provenance. |

## Export Suggestions

If writing files is allowed, create:

- `publication_corpus.csv` for cleaned metadata,
- `representative_papers.md` for reading route,
- `future_direction_evidence.md` for forecast evidence,
- `uncertain_records.md` for same-name or metadata conflicts.

If writing files is not allowed, include compact tables in the answer and tell the user what data is missing.

