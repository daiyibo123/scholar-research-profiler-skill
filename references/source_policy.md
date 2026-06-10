# Source Policy

Use this file when collecting publications and evidence for a scholar profile.

## Source Priority

1. **Identity anchors**
   - Official personal homepage.
   - Institution faculty profile.
   - Lab/group homepage.
   - ORCID profile.
   - CV or official publication list.
   - Verified Google Scholar, Semantic Scholar, DBLP, PubMed, OpenAlex, Scopus, Web of Science, arXiv, SSRN, PhilPapers, MathSciNet, ACL Anthology, ACM DL, IEEE Xplore, Nature/Science journal pages, or field-specific databases.

2. **Publication corpus sources**
   - Official CV/publication page for curated completeness.
   - Google Scholar for broad coverage, citations, and missing items.
   - Semantic Scholar or OpenAlex for metadata, abstracts, fields of study, references, and IDs.
   - Field databases:
     - CS: DBLP, ACL Anthology, ACM DL, IEEE Xplore, arXiv.
     - Biomedical: PubMed, Europe PMC, clinical trial pages, institutional lab pages.
     - Economics/social science: SSRN, RePEc, NBER, journal pages.
     - Humanities/philosophy/math: PhilPapers, MathSciNet, Project Euclid, publisher pages, monograph catalogs.
   - Crossref/DOI pages for final publication metadata.

3. **Context sources**
   - Grant/project pages.
   - Lab recruiting pages.
   - Recent talks, keynote abstracts, course pages, workshop pages.
   - Student theses and lab alumni pages.
   - News pages only as weak supporting evidence.

## Identity Disambiguation

Before merging publications, establish:

- full name variants,
- current and past institutions,
- field and subfield,
- coauthor cluster,
- known homepage or ORCID,
- known papers or venues,
- time period of activity.

If a paper conflicts on field, institution, coauthor network, or time period, mark it as `identity_uncertain` and exclude it from conclusions until verified.

## Coverage Report

Every full profile must report:

- sources used,
- date accessed,
- coverage period,
- number of records found by source,
- duplicate handling,
- known gaps,
- same-name risk,
- confidence in corpus completeness.

Use these levels:

- **High coverage**: official publication list plus at least one broad bibliographic source agree on most records.
- **Medium coverage**: two or more bibliographic sources agree, but no official complete list is available.
- **Low coverage**: search results or one source only, same-name risk, missing official identity anchor, or field database is likely incomplete.

Do not say "all publications" unless coverage is high. Prefer "尽力完整论文清单" and explain the evidence.

## De-duplication

Merge records when DOI, arXiv ID, PubMed ID, title, year, and author set indicate the same work. Preserve alternate versions:

- preprint vs conference/journal version,
- workshop vs full paper,
- technical report vs final version,
- title changes.

Keep provenance fields so the user can trace where each record came from.

