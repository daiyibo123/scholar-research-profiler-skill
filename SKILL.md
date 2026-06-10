---
name: scholar-research-profiler-skill
description: Build an evidence-grounded scholar research profile for a specific scholar, professor, PI, lab head, or researcher. Use when the user asks for 封装学者, 学者研究画像, 教授画像, 研究员画像, 全部论文 or 出版物清单, 论文清洗, 研究路径 or 研究路线, 代表作学习路线, 学术谱系, 合作网络, 未来研究方向预测, advisor/lab fit, or when starting from a paper/PDF/DOI/PMID/arXiv ID to profile an author.
---

# Scholar Research Profiler Skill

中文触发语义包括：封装学者、学者画像、教授画像、研究员画像、从论文反推作者画像、从 PDF 封装作者、全部论文、论文清单、研究路径、研究路线、未来研究方向、代表作学习路线、导师分析、实验室分析、合作网络、学术谱系。

Create an evidence-grounded dossier for one scholar. The core output is not a generic literature review: it is a structured research portrait centered on the scholar's publication corpus, theme evolution, learning path, representative papers, collaboration network, and future direction forecast.

Default output language is Chinese. This is mandatory unless the user explicitly asks for another language. Keep paper titles, venues, method names, datasets, software names, and proper nouns in their original language unless the user asks otherwise.

## First Response Rules

If the user provides only a name, ask for at least one disambiguating source before doing deep analysis: official homepage, Google Scholar, ORCID, Semantic Scholar, DBLP, PubMed author page, lab page, institution, field, or 1-2 known papers. Do not silently choose among same-name scholars.

If the user provides a paper, PDF, DOI, PMID, arXiv ID, or one known publication, use it as a seed. Extract the paper metadata, verify it externally when browsing/API access is available, choose the target author, then continue into a full scholar profile. Do not stop at paper reliability unless the user only asked for reliability.

If browsing or APIs are available, use them. If not, ask the user for links, PDFs, BibTeX, CV, publication list, or exported metadata, then continue with partial coverage.

Always separate:

- **Facts**: directly supported by sources.
- **Inferences**: reasoned from repeated evidence.
- **Speculation**: plausible future possibilities with limited evidence.

Never claim that the publication list is complete unless the coverage evidence justifies it. Prefer "尽力完整" with a coverage report.

## Required Reference Files

Read these when performing a full scholar profile:

- `references/source_policy.md` for source priority, identity disambiguation, and coverage rules.
- `references/output_schema.md` for the final report structure.
- `references/research_path.md` for turning a publication timeline into a learning path.
- `references/future_direction.md` for future-direction forecasting.
- `references/citation_audit.md` for claim/source verification.
- `references/corpus_tools.md` when the user wants a reusable local evidence base, PaperQA2-style Q&A, paperpipe/papi workflow, PDF/LaTeX grounding, or a long-running scholar knowledge pack.
- `references/report_modes.md` to choose between quick profile, complete scholar package, and long-term learning package.
- `references/paper_seed_workflow.md` when starting from a single paper, PDF, DOI, PMID, or arXiv ID.
- `references/publication_cleaning.md` for active source completion, same-name noise removal, preprint/journal merging, and final corpus export.

## Workflow

0. **Paper seed handling, if applicable**
   - If the user provides a paper/PDF/DOI/PMID/arXiv ID, follow `paper_seed_workflow.md`.
   - Verify the paper metadata, identify candidate authors, and select the target author or ask a targeted disambiguation question.
   - Continue to publication corpus building; do not finish with only a paper audit when the task is scholar profiling.

1. **Scope and identity**
   - Extract scholar name, field, institution, provided links, user goal, and desired depth.
   - Disambiguate identity before collecting publications.
   - If multiple candidates remain, present candidates and ask the user to choose.

2. **Build source coverage**
   - Collect sources in priority order from `source_policy.md`.
   - Record source type, URL, access date, what it covers, and known limits.
   - Prefer official and bibliographic sources over search snippets.
   - Actively fill missing source classes when browsing/API access exists: Google Scholar/ORCID/homepage when available, OpenAlex/Semantic Scholar, PubMed/DBLP/field databases, Crossref/DOI, and code/project pages.

3. **Create the publication corpus**
   - Merge records from sources into one table.
   - De-duplicate by DOI, arXiv ID, title normalization, year, venue, and author set.
   - Mark source provenance for every record.
   - Flag uncertain records instead of deleting them when identity is unclear.
   - Follow `publication_cleaning.md`; output both included records and excluded/noise records when noise was found.

4. **Cluster and timeline**
   - Group papers by year and research theme.
   - Identify phases: training/early work, transition, core agenda, expansion, recent frontier.
   - Note method, problem, dataset/domain, venue type, and collaborator signals.

5. **Read and synthesize**
   - Select representative papers for deeper reading using coverage, influence, recency, and theme diversity.
   - Summarize what each representative paper teaches about the scholar's research taste.
   - Convert the corpus into theme taxonomy, research path, and learning route.
   - If the user wants repeatable Q&A over the scholar's papers, propose the local corpus workflow in `corpus_tools.md`.
   - If the user asks to "封装" a scholar, default to the complete scholar package in `report_modes.md`.

6. **Forecast future directions**
   - Base forecasts on recent papers, recurring problems, grants/projects, lab recruiting text, collaborators, datasets, and field movement.
   - Assign high/medium/low confidence and cite evidence for each forecast.
   - Include negative evidence and uncertainty.

7. **Audit before final**
   - Run the citation and uncertainty checks in `citation_audit.md`.
   - Ensure every factual claim has a source or is labeled as uncertain.
   - Ensure future-direction statements are not written as facts.

## Output Requirements

For full reports, include the sections from `references/output_schema.md`. At minimum include:

- identity disambiguation,
- source coverage report,
- cleaned publication list. If the corpus is short or medium, list every included publication in the answer; if very long, export a complete table and summarize in the answer,
- excluded/noise record summary when source pollution was found,
- research trajectory,
- theme taxonomy,
- representative-paper learning path,
- method/problem evolution,
- collaboration network,
- future direction forecast with confidence,
- actionable next steps,
- citation and uncertainty audit.
- optional local evidence-base plan if the user wants to keep studying or querying the scholar's papers.
- a recommended report mode and upgrade path if the user starts with a quick profile but needs a reusable scholar package.

If the corpus is large, do not omit the publication list without saying so. Provide a complete table when feasible; otherwise provide a compact report plus a separate table/export if the environment supports file output.

If the corpus is small or the scholar is early-career, do not overinflate the profile. State that it is an early-career or small-corpus profile, then still provide all required sections: publication list, research path, learning path, and future directions.

## Quality Bar

- Write the final answer in Chinese by default. If source titles are English, keep titles in English and explain them in Chinese.
- Prefer fewer, better-supported claims over broad unsupported narrative.
- Do not use citation counts, h-index, or publication count as a proxy for quality without context.
- Treat authorship order cautiously; norms vary by field.
- Report coverage gaps explicitly.
- Mention that Google Scholar can include duplicates, non-peer-reviewed material, or misattributed works.
- Mention that DBLP undercovers many non-CS fields, PubMed undercovers non-biomedical fields, and arXiv is preprint-focused.
