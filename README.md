# Scholar Research Profiler Skill（学者研究画像 Skill）

`scholar-research-profiler-skill` 是一个用于“封装学者研究画像”的 Agent Skill。它不是普通学者简介，而是围绕学者研究成果做论文清洗、研究路径、学习路线和未来方向预测。它可以从学者姓名、主页、Google Scholar、ORCID、OpenAlex、PubMed、DBLP 等来源开始，也可以从一篇论文、PDF、DOI、PMID 或 arXiv ID 反推出作者画像。

默认输出语言：中文。

## 功能说明

这个 skill 的目标是生成一个证据驱动的学者研究画像，而不是只做普通文献综述。

它会尽量完成：

- 学者身份消歧：区分同名作者、机构、领域、合作者和时间线。
- 出版物清单：主动查找并清洗 OpenAlex、Semantic Scholar、PubMed、DBLP、Crossref、arXiv、ORCID、Google Scholar、主页/CV 等来源。
- 出版物清洗：剔除同名污染，合并 preprint / journal / conference 版本，保留 DOI、PMID、arXiv 等证据。
- 研究路径：按时间阶段总结研究主题如何演化。
- 学习路线：按入门、核心、进阶、前沿组织代表作。
- 主题 taxonomy：把论文聚类成研究方向。
- 方法/问题/数据演化：总结研究者长期关注的问题、方法和数据形态。
- 合作网络：提取稳定合作者、机构线索、实验室/项目关系。
- 未来方向预测：基于近年论文、项目、代码、合作网络、机构/实验室信息给出高/中/低置信度预测。
- 引用核查：区分事实、推断和猜测，标注不确定性。
- 长期学习包：可选输出 PaperQA2 / paperpipe 风格的本地语料库方案。

## 适合的任务

```text
封装某个学者，给我他的全部论文、研究路径、学习路线和未来方向预测。
```

```text
从这篇 PDF 反推第一作者的学者画像，并清洗他的出版物。
```

```text
分析某教授是否适合申请博士，重点看论文脉络、未来方向和导师/实验室匹配。
```

```text
把这个学者做成长期学习包，后面我要持续追问他的论文和研究方向。
```

## 输入说明

你可以给这个 skill 输入不同粒度的信息。输入越具体，身份消歧和论文清洗越可靠。

### 1. 学者身份输入

适合直接封装某个学者。

可以输入：

- 学者姓名；
- 当前机构；
- 研究领域；
- 个人主页；
- 实验室主页；
- Google Scholar 链接；
- ORCID 链接或 ORCID ID；
- Semantic Scholar 作者页；
- OpenAlex 作者页；
- DBLP 作者页；
- PubMed 作者检索页；
- Scopus / Web of Science / SSRN / RePEc / PhilPapers / MathSciNet 等领域数据库页面；
- GitHub、项目主页、数据集主页或代码仓库。

示例：

```text
封装这个学者：姓名 + 机构 + Google Scholar 链接
```

### 2. 论文种子输入

适合从一篇论文反推出作者画像。

可以输入：

- PDF 文件路径；
- DOI；
- PMID；
- arXiv ID；
- 论文标题；
- 论文 URL；
- 期刊/会议页面；
- 一篇论文的 BibTeX；
- 论文截图或首页信息。

示例：

```text
从这篇 PDF 反推第一作者画像：路径
```

```text
从 DOI 反推通讯作者的研究路径：10.xxxx/xxxxx
```

### 3. 出版物语料输入

适合你已经有一批论文或导出数据。

可以输入：

- BibTeX 文件；
- RIS / EndNote / Zotero 导出；
- CSV / Excel 出版物表；
- 个人 CV；
- 个人主页上的 publication list；
- Google Scholar 导出的论文列表；
- 本地 PDF 文件夹；
- paperpipe / PaperQA2 / Zotero / Obsidian 中已有的论文库。

示例：

```text
根据这个 BibTeX 清洗出版物，并生成研究路径：路径
```

### 4. 用户目标输入

适合让输出更贴合你的用途。

可以输入：

- 你想学习这个学者；
- 你想申请这个导师；
- 你想找合作切入点；
- 你想写 related work / literature review；
- 你想预测未来研究方向；
- 你想做长期追踪包；
- 你的背景、研究兴趣、技能、目标项目或申请时间线。

示例：

```text
我想申请这个导师的 PhD，请重点分析论文路线、未来方向和我的匹配点。
```

### 5. 输入不足时的行为

如果只输入姓名，skill 会先做身份消歧，必要时要求补充至少一个来源，如主页、机构、Google Scholar、ORCID、已知论文或领域。

如果输入的是论文，skill 会先核对论文元数据，再选择目标作者，然后继续生成学者画像。

如果输入的是出版物列表，skill 会先清洗和去重，再生成研究路径与未来方向。

## 输出内容

完整画像通常包含：

- 身份消歧；
- 来源覆盖报告；
- 清洗后的出版物清单；
- 剔除/噪声记录摘要；
- 研究路径；
- 主题 taxonomy；
- 代表作学习路线；
- 方法/问题/数据演化；
- 合作网络；
- 未来方向预测；
- 可执行下一步；
- 引用与不确定性审计。

## 重要原则

- 不把数据库搜索结果直接当作“全部论文”。
- 不盲信单一来源。
- 必须报告覆盖范围和遗漏风险。
- 小语料少于 20 篇时，正文必须列出每一篇清洗后的作品。
- 大语料可以导出 CSV，但正文必须说明完整表在哪里。
- 未来方向预测必须标注置信度，不能写成既成事实。

## 目录结构

```text
scholar-research-profiler-skill/
  SKILL.md
  README.md
  agents/
    openai.yaml
  references/
    citation_audit.md
    corpus_tools.md
    future_direction.md
    output_schema.md
    paper_seed_workflow.md
    publication_cleaning.md
    report_modes.md
    research_path.md
    source_policy.md
```

## 使用方式

### 不安装使用

如果不想安装，可以直接把这个目录作为参考 skill 使用。使用时告诉 Agent：

```text
请参考 路径 里的 scholar-research-profiler-skill，帮我封装某某学者。
```

这种方式不会进入全局 skill 目录，也不会自动触发。

### 从论文开始

如果你只有一篇论文，可以这样使用：

```text
请参考 路径 里的 scholar-research-profiler-skill，从这篇论文反推第一作者的学者画像：路径
```

skill 会先核对论文元数据，再选择目标作者，继续清洗作者出版物并输出研究路径和未来方向。

## 安装说明

### 安装到用户 skill 目录

如果想让 Agent 自动发现这个 skill，可以把整个 `scholar-research-profiler-skill/` 目录复制到用户 skill 目录：

```text
路径
```

PowerShell 示例：

```powershell
$SKILL_DIR = "路径"
$USER_SKILL_DIR = "路径"
Copy-Item -LiteralPath $SKILL_DIR -Destination $USER_SKILL_DIR -Recurse
```

安装后重启 Agent 或开启新会话，再用：

```text
$scholar-research-profiler-skill
```

### 安装到某个项目

如果只想让某个项目使用，可以复制到项目级 skill 目录：

```text
路径
```

PowerShell 示例：

```powershell
$SKILL_DIR = "路径"
$PROJECT_SKILL_DIR = "路径"
Copy-Item -LiteralPath $SKILL_DIR -Destination $PROJECT_SKILL_DIR -Recurse
```

### 校验

可用 skill 校验脚本检查格式：

```powershell
$env:PYTHONUTF8 = "1"
$SKILL_DIR = "路径"
python "路径" $SKILL_DIR
```

成功结果：

```text
Skill is valid!
```

这是成功信息，不是报错。

### 卸载

如果曾经安装到用户目录，删除安装副本即可：

```powershell
$USER_SKILL_DIR = "路径"
Remove-Item -LiteralPath $USER_SKILL_DIR -Recurse -Force
```

注意：这只删除安装副本，不要删除原始 skill 包。
