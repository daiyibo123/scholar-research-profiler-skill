# Publication Cleaning

Use this file when building a scholar's publication list.

## Active Source Completion

Do not stop at "suggested follow-up sources" when browsing or APIs are available. Actively attempt the missing source classes:

- ORCID,
- Google Scholar or profile snippets when accessible,
- official homepage / institution page / lab page,
- OpenAlex,
- Semantic Scholar,
- PubMed for biomedical scholars,
- DBLP for CS scholars,
- Crossref / DOI,
- arXiv / SSRN / RePEc / field repositories,
- GitHub or project pages when software is central.

If a source is blocked, rate-limited, missing, or ambiguous, report that explicitly.

## Cleaning Rules

1. **Use identity anchors**
   - Keep records matching field, institution, coauthors, DOI family, time period, and known seed papers.
   - Exclude records with incompatible field, impossible timeline, unrelated coauthors, or no identity support.

2. **Merge versions**
   - Merge preprint and journal/conference versions.
   - Preserve alternate DOI/arXiv/PMID IDs.
   - Prefer peer-reviewed final versions for the main row, but keep preprint IDs in notes.

3. **Classify records**
   - `included`: likely target author's work.
   - `excluded_noise`: same-name or database pollution.
   - `uncertain`: plausible but insufficiently supported.
   - `related_version`: preprint, abstract, poster, or prior version of an included work.

4. **Export when possible**
   - `cleaned_publications.csv`,
   - `excluded_noise.csv`,
   - `uncertain_records.csv` if needed.

## Required Corpus Summary

Every full report must state:

- raw records by source,
- included count,
- excluded/noise count,
- uncertain count,
- duplicate/version merges,
- coverage confidence.

## Small Corpus Rule

If the cleaned corpus has fewer than 20 works, list every included publication in the answer. Do not replace it with representative examples only.

## Large Corpus Rule

If the cleaned corpus is large, export the complete table and include:

- year counts,
- theme counts,
- representative works,
- recent works,
- location of the exported complete list.

