# Paper Seed Workflow

Use this file when the user provides a PDF, DOI, PMID, arXiv ID, title, or one known paper and wants a scholar profile.

## Goal

Starting from one paper is only the entry point. Unless the user explicitly asks only for paper reliability, the final output must still be a scholar profile with:

- cleaned publication list,
- research path,
- learning path,
- future direction forecast,
- uncertainty and source coverage.

## Steps

1. **Extract seed metadata**
   - title,
   - authors,
   - venue,
   - year/date,
   - DOI/PMID/arXiv ID,
   - affiliations,
   - corresponding author,
   - code/data availability,
   - abstract and core contribution.

2. **Verify seed paper externally**
   - DOI/Crossref for title, venue, date, DOI.
   - PubMed for biomedical papers.
   - arXiv for preprints.
   - publisher page for final metadata.
   - GitHub/project pages for code claims.

3. **Choose target author**
   - If the user names an author, use that author.
   - If not, default to the first author for early-career profiling, or ask whether to profile first/corresponding/senior author when the distinction matters.
   - Record why the target author was chosen.

4. **Build author identity**
   - Search official homepage, ORCID, Google Scholar, OpenAlex, Semantic Scholar, PubMed/DBLP/field database, GitHub/lab page as relevant.
   - Treat the seed paper as a high-confidence anchor: field, coauthors, institution, and time period.

5. **Build publication corpus**
   - Use `publication_cleaning.md`.
   - For early-career authors, expect small corpora. Still produce a complete cleaned list and do not pad the profile with unrelated same-name records.

## Output Requirement

When starting from a seed paper, include a short section:

| Seed paper check | Result |
|---|---|
| Paper verified | DOI/PMID/arXiv/publisher evidence |
| Target author | Name and reason |
| Identity anchors | ORCID/homepage/database/GitHub/institution |
| Corpus scope | Included records and excluded noise |

