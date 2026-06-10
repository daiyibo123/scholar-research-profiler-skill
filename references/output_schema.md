# Output Schema

Use this structure for a full scholar profile. Short answers may compress sections, but full reports should preserve this order.

## 1. Scholar Identity

- Name and name variants.
- Current institution and role.
- Field/subfield.
- Source links: homepage, institution, lab, Google Scholar, ORCID, Semantic Scholar, DBLP/PubMed/OpenAlex/arXiv as available.
- Disambiguation notes and same-name risks.

## 2. Source Coverage Report

Include a table:

| Source | URL | Records / evidence found | Coverage period | Limits | Confidence |
|---|---|---:|---|---|---|

Then state corpus confidence: high, medium, or low.

If the profile started from one paper/PDF/DOI, include:

| Seed paper check | Result |
|---|---|
| Verified seed paper | DOI/PMID/arXiv/publisher evidence |
| Target author | Selected author and reason |
| Identity anchors | ORCID/homepage/database/GitHub/institution |
| Corpus scope | Raw, included, excluded, and uncertain records |

## 3. Publication Corpus

For manageable corpora, include a table:

| Year | Title | Venue / Type | Authors | Theme | Links / IDs | Source | Confidence |
|---:|---|---|---|---|---|---|---|

If the cleaned corpus has fewer than 20 works, list every included publication in the answer. Do not show only representative papers.

For very large corpora:

- include a year-by-year count table,
- include all representative and recent papers,
- say where the full table/export is stored if a file was created,
- do not pretend the table is complete if it is summarized.

## 3B. Excluded and Uncertain Records

If any source returned polluted, same-name, or duplicate records, include a compact audit:

| Record | Source | Reason excluded or uncertain |
|---|---|---|

Also state:

- raw records by source,
- included count,
- excluded/noise count,
- uncertain count,
- duplicate/version merges.

## 4. Research Trajectory

Break into phases:

| Phase | Years | Main questions | Methods | Representative papers | What changed |
|---|---|---|---|---|---|

Write a short narrative explaining how the scholar's agenda evolved.

## 5. Theme Taxonomy

Cluster papers into themes:

| Theme | Core problem | Typical methods | Key papers | Recent activity | Importance |
|---|---|---|---|---|---|

Themes should be grounded in the corpus, not invented from field stereotypes.

## 6. Representative-Paper Learning Path

Create a staged reading route:

| Stage | Paper | Why read it | What to learn | Prerequisites |
|---|---|---|---|---|

Stages:

- entry papers,
- core agenda papers,
- method-heavy papers,
- bridge/transition papers,
- latest frontier papers.

## 7. Method and Problem Evolution

Summarize:

- persistent research questions,
- method changes,
- dataset/domain changes,
- evaluation style,
- theory vs empirical balance,
- tool/software/system outputs if relevant.

## 8. Collaboration Network

Include:

- recurring coauthors,
- students/postdocs if public evidence supports it,
- institutional/lab shifts,
- cross-field collaboration signals,
- caution about authorship norms.

## 9. Future Direction Forecast

Use this table:

| Predicted direction | Confidence | Evidence | Why it follows | What would falsify it |
|---|---|---|---|---|

Separate:

- high-confidence continuation,
- medium-confidence expansion,
- low-confidence speculative opportunities.

## 10. Actionable Next Steps

Tailor this section to the user goal:

- learning the scholar's work,
- preparing a literature review,
- applying to the lab,
- collaboration,
- finding research gaps,
- building a local PaperQA2/paperpipe corpus.

## 11. Citation and Uncertainty Audit

End with:

- unsupported claims removed or marked,
- uncertain papers or identity conflicts,
- missing sources,
- recommended follow-up sources,
- date of analysis.
