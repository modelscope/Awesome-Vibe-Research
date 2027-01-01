<p align="center">
  <img src="assets/cover.png" alt="Awesome Vibe Research" width="800"/>
</p>

<h1 align="center">🔬 Awesome Vibe Research</h1>

<p align="center">
  <em>An open, community-driven repository for AI-assisted scientific research</em><br/>
  Curating agents, skills, workflows, tools & best practices across the entire research lifecycle
</p>

<p align="center">
  <a href="./README.md">🇨🇳 中文版</a> | <strong>🇬🇧 English</strong>
</p>

<p align="center">
  <a href="#0--end-to-end-automated-research">🧪 End-to-End</a> •
  <a href="#1--topic-discovery--problem-definition">🔭 Topic Discovery</a> •
  <a href="#2--literature-research-retrieval-reading-review--citation-networks">📚 Literature</a> •
  <a href="#3--data-acquisition--preparation">🗃️ Data</a> •
  <a href="#4--method-design">🧩 Method Design</a> •
  <a href="#5--experiment-execution--analysis">⚗️ Experiments</a> •
  <a href="#6--scientific-visualization-figures-plots--visual-communication">📊 Visualization</a> •
  <a href="#7--paper-writing-submission--peer-review">✍️ Writing</a> •
  <a href="#8--reproduction-release--archiving">📦 Reproduction</a> •
  <a href="#9--dissemination-teaching--impact-analysis">📡 Dissemination</a> •
  <a href="#-how-to-contribute">🤝 Contribute</a>
</p>

---

We focus on AI-assisted capabilities that are **reusable** across research workflows, **verifiable** by peers, **evolvable** over time, and **state-of-the-art** in performance.

This repository grew out of the "Doing Research with Agents" seminar series. We aim to consolidate speakers' hands-on experience, audience feedback, open-source projects, and reusable workflows into a community-maintained knowledge base.

---

## 🗺️ Research Lifecycle Map

The table below shows our **10-stage** decomposition of the research lifecycle. Each stage lists "typical questions" and "types of AI-assisted components that can be distilled." The main body expands each stage into a curated project table.

> 💡 **See something missing? Just add a row to the relevant table!**

| Stage | Typical Questions | Scope |
|:---:|---|---|
| 🔄 0. End-to-End | Spans multiple stages below | — |
| 🔭 1. Topic Discovery & Problem Definition | What's happening in this field? What problems are worth pursuing? | trend scanner, paper radar, venue tracker; idea generator, novelty checker, hypothesis workflow |
| 📚 2. Literature Research | How to find, read, compare, and synthesize related work? | literature review workflow, paper reading skill, citation graph agent |
| 🗃️ 3. Data Acquisition & Preparation | Where are the raw data, and how can they be collected, parsed, cleaned, and provenance-tracked legally and reproducibly? | web/data crawler, document parser, data extraction agent, provenance workflow |
| 🧩 4. Method Design | How to design the approach, experiments, and evaluation metrics? | experiment design skill, ablation planner, protocol checker |
| ⚗️ 5. Experiment Execution & Analysis | How to code, run experiments, and log failures? Are results reliable? | experiment runner, statistical analysis skill, failure analysis workflow, robustness checker |
| 📊 6. Visualization | Do the figures clearly communicate the scientific question? | figure generation agent, visualization critique skill |
| ✍️ 7. Paper Writing | How to structure the paper, manage citations, supplement experiments? | paper writing workflow, citation verifier, rebuttal assistant |
| 📦 8. Reproduction & Release | How to enable others to reproduce and use your work? | artifact packaging workflow, model card, data card, reproducibility checklist |
| 📡 9. Dissemination & Impact | How to track impact after publication? How to build academic influence? | impact analysis tool, social summary skill, citation monitor |

---

## 0 🔄 End-to-End Automated Research

End-to-end systems from idea to paper. Agents spanning three or more stages go here; single-stage tools belong in their respective section.

| Project | Description | Type | Stars | Link | Demo | Paper |
|---|---|---|---|---|---|---|
| AI-Scientist | End-to-end automated scientific discovery: idea generation, experiments, paper writing, and peer review | agent | <!--stars:SakanaAI/AI-Scientist-->⭐&nbsp;15.2k<!--/stars--> | [GitHub](https://github.com/SakanaAI/AI-Scientist) | - | [Nature 2024](https://modelscope.cn/papers/2408.06292/) |
| AI-Scientist-v2 | Agentic tree search for automated research, template-free, targeting general ML exploration | agent | <!--stars:SakanaAI/AI-Scientist-v2-->⭐&nbsp;7.7k<!--/stars--> | [GitHub](https://github.com/SakanaAI/AI-Scientist-v2) | - | [arXiv 2025](https://modelscope.cn/papers/2504.08066/) |
| EvoScientist | Multi-agent AI scientist with persistent memory, skill evolution, and end-to-end research collaboration | agent | <!--stars:EvoScientist/EvoScientist-->⭐&nbsp;5.1k<!--/stars--> | [GitHub](https://github.com/EvoScientist/EvoScientist) | [Demo](https://evoscientist.ai) | [arXiv 2025](https://modelscope.cn/papers/2603.08127/) |
| nature-skills | Skills for Nature-grade academic writing and scientific figure creation | skill | <!--stars:Yuan1z0825/nature-skills-->⭐&nbsp;58.8k<!--/stars--> | [GitHub](https://github.com/Yuan1z0825/nature-skills) · [ModelScope Skills](https://modelscope.cn/collections/stn54999/nature-skills) | - | - |
| AutoResearchClaw | Autonomous, self-evolving multi-stage research pipeline from idea to paper artifacts | agent | <!--stars:aiming-lab/AutoResearchClaw-->⭐&nbsp;15.2k<!--/stars--> | [GitHub](https://github.com/aiming-lab/AutoResearchClaw) | [Demo](https://openclaw.ai) | [arXiv 2025](https://modelscope.cn/papers/2605.22662/) |
| autoresearch | Andrej Karpathy's autonomous ML research agent running experiments on a single GPU | agent | <!--stars:karpathy/autoresearch-->⭐&nbsp;103.7k<!--/stars--> | [GitHub](https://github.com/karpathy/autoresearch) | - | - |
| Auto Claude Code Research in Sleep | Automated Claude Code research workflow for unattended experiment execution | skill | <!--stars:wanshuiyin/Auto-claude-code-research-in-sleep-->⭐&nbsp;21.6k<!--/stars--> | [GitHub](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | - | - |
| AgentLaboratory | End-to-end autonomous research workflow with LLM-powered specialized agents for literature review through report writing | agent | <!--stars:SamuelSchmidgall/AgentLaboratory-->⭐&nbsp;6k<!--/stars--> | [GitHub](https://github.com/SamuelSchmidgall/AgentLaboratory) | - | - |
| Aether | Open-source AI research environment with unified web & desktop experience, powered by research-focused agents and skills | agent/app | <!--stars:Science-Discovery/Aether-->⭐&nbsp;75<!--/stars--> | [GitHub](https://github.com/Science-Discovery/Aether) | - | - |
| Dr. Claw | Local-first open-source AI research workbench covering literature research, experiment execution, paper writing, and research artifact management | agent/app | <!--stars:OpenLAIR/dr-claw-->⭐&nbsp;1.2k<!--/stars--> | [GitHub](https://github.com/OpenLAIR/dr-claw) | - | - |
| EurekAgent | Environment-engineered autonomous research system for metric-driven tasks, coordinating Claude Code sessions to propose, implement, evaluate, and iterate solutions | agent | <!--stars:THU-Team-Eureka/EurekAgent-->⭐&nbsp;91<!--/stars--> | [GitHub](https://github.com/THU-Team-Eureka/EurekAgent) | - | [arXiv 2026](https://arxiv.org/abs/2606.13662) |
| InternAgent | Unified agentic framework for long-horizon autonomous scientific discovery, covering hypothesis generation, automated experimentation, paper reproduction, memory, and Deep Research | agent | <!--stars:InternScience/InternAgent-->⭐&nbsp;1.5k<!--/stars--> | [GitHub](https://github.com/InternScience/InternAgent) | [Website](https://discovery.intern-ai.org.cn/home) | [arXiv 2026](https://arxiv.org/abs/2602.08990) |
| Tashan Research Skills | 16 research skills built by the Tashan team at UCAS, organized into literature evidence, ideation, expression, collaboration memory, and tool evaluation; each skill ships with its own scripts, templates, and tests | skill | <!--stars:TashanGKD/tashan-research-skills-->⭐&nbsp;27<!--/stars--> | [GitHub](https://github.com/TashanGKD/tashan-research-skills) | - | - |
| BrainPilot | Open-source multi-agent research workspace spanning literature research, experiments, data analysis, coding, and writing, with self-hosting, cloud access, and Graph of Trace execution tracking | agent/app | <!--stars:NeuroAIHub/BrainPilot-->⭐&nbsp;1.1k<!--/stars--> | [GitHub](https://github.com/NeuroAIHub/BrainPilot) | [Demo](https://brainpilot.chat) | [arXiv 2026](https://arxiv.org/abs/2607.15079) |
| Raven | Autonomous experiment loop on a multi-agent harness: a host agent plans the task as a DAG and runs experiment planning, code writing, execution, and evaluation on its own, keeping only verified changes, and can also delegate to built-in research, coding, design, and on-call agents | agent | <!--stars:EverMind-AI/Raven-->⭐&nbsp;6.5k<!--/stars--> | [GitHub](https://github.com/EverMind-AI/Raven) | [Demo](https://raven.evermind.ai) | [arXiv 2026](https://arxiv.org/abs/2609.33439) |
| Agon | Claude Code plugin for autonomous research across domains: multi-role agent loops handle literature checks, code implementation, and peer review across topic, idea, proposal, and experiment stages, with file-based handoffs for recoverable, auditable, long-running unattended execution | agent | <!--stars:AutoResearch-Factory/Agon-->⭐&nbsp;60<!--/stars--> | [GitHub](https://github.com/AutoResearch-Factory/Agon) | [Website](https://haizhaoyang.github.io/research/autoresearch.html) | [arXiv 2026](https://modelscope.cn/papers/2606.24177/) |
| CS Research Skill | Zero-dependency full-lifecycle Computer Science research and paper publishing skill covering 10 CS subfields and 274 curated venues (CCF/CORE/Nature CS/Chinese T1–T3), with 9 pure-Python deterministic scripts for multi-source trend radar, 2-hop surveys, dataset leakage forensics & Croissant 1.0, contract-governed multi-seed experiments, editable draw.io diagrams, field-level citation verification, submission timelines, rebuttal checks, and post-pub citation portraits | skill | <!--stars:Eapp1e/cs-research-skill-->⭐ updating<!--/stars--> | [GitHub](https://github.com/Eapp1e/cs-research-skill) | [Showcase](https://github.com/Eapp1e/cs-research-skill/blob/main/examples/README.md) | - |

---

## 1 🔭 Topic Discovery & Problem Definition

Trend tracking, research inspiration, novelty verification, hypothesis generation. When overlapping with literature search, the deciding factor is: "Does it output a viable research question?"

| Project | Description | Type | Stars | Link | Demo | Paper |
|---|---|---|---|---|---|---|
| SciAgentsDiscovery | MIT open-source scientific discovery system combining knowledge graphs and multi-agent collaboration for cross-domain hypothesis generation | agent | <!--stars:lamm-mit/SciAgentsDiscovery-->⭐&nbsp;650<!--/stars--> | [GitHub](https://github.com/lamm-mit/SciAgentsDiscovery) | - | [arXiv 2024](https://arxiv.org/abs/2409.05556) |
| AutoDiscovery | AllenAI open-ended scientific discovery framework using Bayesian Surprise to find testable hypotheses from data | benchmark/workflow | <!--stars:allenai/autodiscovery-neurips-->⭐&nbsp;217<!--/stars--> | [GitHub](https://github.com/allenai/autodiscovery-neurips) | - | [NeurIPS 2024](https://arxiv.org/abs/2406.13266) |
| last30days | Trend research skill for Claude Code, Codex and other agents: aggregates trending content from the past 30 days across Reddit, X, GitHub, arXiv and other sources, ranks it by real engagement, and generates a cited brief for a quick read on current field trends | skill | <!--stars:mvanhorn/last30days-skill-->⭐&nbsp;89.2k<!--/stars--> | [GitHub](https://github.com/mvanhorn/last30days-skill) | [Skill](https://github.com/mvanhorn/last30days-skill/blob/main/skills/last30days/SKILL.md) | - |

---

## 2 📚 Literature Research: Retrieval, Reading, Review & Citation Networks

Literature search, RAG Q&A, automated survey generation, citation graph analysis. Pure writing/polishing tools go in Stage 7.

| Project | Description | Type | Stars | Link | Demo | Paper |
|---|---|---|---|---|---|---|
| STORM | Stanford's open-source knowledge curation system generating cited reports via multi-perspective question generation | agent | <!--stars:stanford-oval/storm-->⭐&nbsp;32.1k<!--/stars--> | [GitHub](https://github.com/stanford-oval/storm) | [Demo](https://storm.genie.stanford.edu) | [NAACL 2024](https://modelscope.cn/papers/2402.14207/) |
| paperseek | A researcher-oriented literature discovery tool supporting natural language queries with iterative search expansion | agent/skill | <!--stars:paperseek/paperseek-->⭐&nbsp;256<!--/stars--> | [GitHub](https://github.com/paperseek/paperseek) | [paperseek.xyz](https://www.paperseek.xyz/) | - |
| OpenAlex Search Skill | OpenAlex is an open global scholarly graph covering works, authors, institutions, venues, and citations. This Codex skill packages OpenAlex works search into a reusable command-line workflow; recommended defaults are title + abstract Boolean search, `include_xpac=true`, and stemming enabled, with optional customization through semantic mode, citation sorting, year filters, XPAC/stemming switches, and JSON output. | skill | <!--stars:XiaokunDuan/openalex_search-->⭐&nbsp;0<!--/stars--> | [GitHub](https://github.com/XiaokunDuan/openalex_search) | [Skill](https://github.com/XiaokunDuan/openalex_search/blob/main/openalex_search/SKILL.md) | - |
| arXiv Browser Research Skill | Codex/browser-use skill for polite arXiv browser fallback when OpenAlex, Semantic Scholar, or the arXiv API are rate limited or incomplete; extracts structured titles, authors, abstracts, arXiv IDs, and PDF links from arXiv result pages. | skill | <!--stars:pikaqiu2333/arxiv-browser-research-->⭐&nbsp;0<!--/stars--> | [GitHub](https://github.com/pikaqiu2333/arxiv-browser-research) | [Skill](https://github.com/pikaqiu2333/arxiv-browser-research/blob/main/SKILL.md) | - |
| Lune | MCP server providing agentic search over top-tier papers, with grounding for both academic literature and research best practices | agent/tool | <!--stars:RetrogradeLabs/lune-mcp-server-->⭐&nbsp;4<!--/stars--> | [GitHub](https://github.com/RetrogradeLabs/lune-mcp-server) | [Demo](https://luneresearch.com) | - |
| PaperQA2 | High-accuracy RAG system for scientific papers, producing evidence-grounded answers with citations | python pkg | <!--stars:Future-House/paper-qa-->⭐&nbsp;9.9k<!--/stars--> | [GitHub](https://github.com/Future-House/paper-qa) | - | - |
| OpenScholar | Retrieval-augmented scientific literature synthesis system for generating scholarly answers grounded in open corpora | agent/model | <!--stars:AkariAsai/OpenScholar-->⭐&nbsp;1.7k<!--/stars--> | [GitHub](https://github.com/AkariAsai/OpenScholar) | - | [arXiv 2024](https://arxiv.org/abs/2411.14199) |
| paper-search-mcp | MCP/CLI/Skill for agent-facing paper search across arXiv, PubMed, bioRxiv, Semantic Scholar, OpenAlex, and more | tool/skill | <!--stars:openags/paper-search-mcp-->⭐&nbsp;3.4k<!--/stars--> | [GitHub](https://github.com/openags/paper-search-mcp) | - | - |
| Academic Paper Search | Paper search Skill/MCP for Codex and Claude Code, with cross-source search and deduplication across Crossref, PubMed, arXiv, OpenAlex, and Europe PMC, DOI/PMID verification, and citation export | tool/skill | <!--stars:wp-a/nature-academic-search-->⭐&nbsp;464<!--/stars--> | [GitHub](https://github.com/wp-a/nature-academic-search) | [Topic-scoping walkthrough (Chinese)](https://www.wpironman.top/2026/07/academic-search-topic-scoping-workflow/) | - |
| Zotero-GPT | AI literature-reading plugin inside Zotero, supporting summarization, Q&A, tagging, and note assistance | plugin | <!--stars:MuiseDestiny/zotero-gpt-->⭐&nbsp;7.6k<!--/stars--> | [GitHub](https://github.com/MuiseDestiny/zotero-gpt) | - | - |

---

## 3 🗃️ Data Acquisition & Preparation

Collect raw materials from the web, documents, and open data sources, then parse, clean, structure, and provenance-track them reproducibly. Confirm site terms, robots.txt, data licenses, and privacy/ethics requirements before crawling.

| Project | Description | Type | Stars | Link | Demo | Paper |
|---|---|---|---|---|---|---|
| Crawl4AI | Open-source asynchronous web crawler and structured-extraction framework for LLMs/agents, with deep crawling, caching, and controllable sessions; suitable for turning public web materials into traceable research corpora | tool | <!--stars:unclecode/crawl4ai-->⭐&nbsp;89.7k<!--/stars--> | [GitHub](https://github.com/unclecode/crawl4ai) | [Docs](https://docs.crawl4ai.com/) | - |
| Docling | Local parser for PDFs, HTML, tables, and common research documents, exporting Markdown or JSON while preserving layout, tables, and formulas; suitable for batch preparation of raw materials for downstream analysis | python pkg | <!--stars:docling-project/docling-->⭐&nbsp;72.7k<!--/stars--> | [GitHub](https://github.com/docling-project/docling) | [Docs](https://docling-project.github.io/docling/) | [arXiv 2024](https://arxiv.org/abs/2408.09869) |
| Firecrawl | Open-source context API, MCP server, and Skills for AI agents that search, scrape, and crawl public web pages, converting web pages and documents such as PDFs into Markdown or structured JSON with source URLs preserved, suitable for batch research corpus preparation | tool | <!--stars:firecrawl/firecrawl-->⭐&nbsp;227.6k<!--/stars--> | [GitHub](https://github.com/firecrawl/firecrawl) · [MCP](https://github.com/firecrawl/firecrawl-mcp-server) · [Skills](https://github.com/firecrawl/skills) | [Website](https://www.firecrawl.dev/?utm_source=awesome-vibe-research&utm_medium=integration) · [Docs](https://docs.firecrawl.dev/introduction?utm_source=awesome-vibe-research&utm_medium=integration) | - |
| Jev Social | Browser-grounded forensics agent for social media research: Jev selects from bounded read-only search, detail, and comment operations on Instagram, TikTok, or LinkedIn, executed by a local `socai CLI` in the researcher's signed-in Chrome with source-linked evidence and reports retained | agent/tool | <!--stars:socai-io/jev-social-->⭐&nbsp;264<!--/stars--> | [GitHub](https://github.com/socai-io/jev-social) | [Recorded Instagram report](https://github.com/socai-io/jev-social/blob/c411ae1532dd37ab94f8164f13552ed05f4c9ecc/docs/example-report.md) | - |

---

## 4 🧩 Method Design

Experiment planning, evaluation metric design, ablation planning, protocol checking. Pure coding and experiment running go in Stage 5.

| Project | Description | Type | Stars | Link | Demo | Paper |
|---|---|---|---|---|---|---|
| Curie | Automated and rigorous scientific experimentation agent, spanning hypothesis clarification, execution, analysis, and reporting | agent/workflow | <!--stars:Just-Curieous/Curie-->⭐&nbsp;375<!--/stars--> | [GitHub](https://github.com/Just-Curieous/Curie) | - | [arXiv 2025](https://arxiv.org/abs/2502.16069) |

---

## 5 ⚗️ Experiment Execution & Analysis

Coding, experiment running, statistical analysis, failure analysis, robustness checking. Dataset collection, parsing, and preparation go in Stage 3; visualization in Stage 6.

| Project | Description | Type | Stars | Link | Demo | Paper |
|---|---|---|---|---|---|---|
| RD-Agent | Automates high-value R&D processes for data and models — letting AI drive data-driven AI | agent | <!--stars:microsoft/RD-Agent-->⭐&nbsp;16.1k<!--/stars--> | [GitHub](https://github.com/microsoft/RD-Agent) | - | [arXiv 2025](https://arxiv.org/abs/2505.14738) |
| EurekAgent | Execution environment for metric-driven research tasks, supporting Claude Code sessions for implementation, Docker-isolated evaluation, logging, and iterative optimization | agent | <!--stars:THU-Team-Eureka/EurekAgent-->⭐&nbsp;91<!--/stars--> | [GitHub](https://github.com/THU-Team-Eureka/EurekAgent) | - | [arXiv 2026](https://arxiv.org/abs/2606.13662) |
| Jacobian | MCP server, CLI, and Python library for exact computation and conjecture testing across polynomial maps, linear algebra, and graph algorithms | tool | <!--stars:morluto/jacobian-->⭐&nbsp;393<!--/stars--> | [GitHub](https://github.com/morluto/jacobian) | - | - |
| STEER | AI4R experiment framework for Cursor/Claude Code: connect existing training projects, let agents edit and train under a fixed task/scorer contract with ledgers and audit gates | agent | <!--stars:xieyulai/steer-->⭐&nbsp;31<!--/stars--> | [GitHub](https://github.com/xieyulai/steer) | - | - |
| AgentFEM | Finite-element tool for researchers and AI assistants to run structural, thermal and vibration analyses, preserving editable models, results and verification records; includes reusable teaching examples | tool | <!--stars:haoming-luo/agentfem-->⭐&nbsp;57<!--/stars--> | [GitHub](https://github.com/haoming-luo/agentfem) | [Six worked examples](https://lab.haoming-luo.com/learn/?lang=en) | - |
| Materials Simulation Skills | 24 reusable Agent Skills with deterministic Python calculators for computational materials science: numerical stability, solvers, meshing, convergence V&V, HPC workflows, and FAIR packaging (also covers Stages 4 and 8) | skill | <!--stars:HeshamFS/materials-simulation-skills-->⭐&nbsp;100<!--/stars--> | [GitHub](https://github.com/HeshamFS/materials-simulation-skills) | - | - |
| AgonAlpha | Alpha-mining system; 17 SPECTACULAR alphas from 60 WorldQuant BRAIN submissions, with Fitness up to 9.50 and Sharpe up to 3.48 | agent | <!--stars:AutoResearch-Factory/AgonAlpha-->⭐&nbsp;13<!--/stars--> | [GitHub](https://github.com/AutoResearch-Factory/AgonAlpha) | - | [arXiv 2026](https://arxiv.org/abs/2608.11250) |
| AutoSR | Symbolic regression agent (Claude Code plugin) that uses the Research State as its search unit; exactly recovers 3 cp3-bench problems that 12 published SR systems failed to solve, with MSE down to 1e-19 to 1e-32 | agent/plugin | <!--stars:AutoResearch-Factory/AutoSR-->⭐&nbsp;5<!--/stars--> | [GitHub](https://github.com/AutoResearch-Factory/AutoSR) | - | [arXiv 2026](https://modelscope.cn/papers/2608.16876/) |

---

## 6 📊 Scientific Visualization: Figures, Plots & Visual Communication

Publication-quality figures, schematic generation, data dashboards. Slides/posters go in Stage 9.

| Project | Description | Type | Stars | Link | Demo | Paper |
|---|---|---|---|---|---|---|
| PaperBanana | Multi-agent framework for automated academic illustration, generating publication-ready charts from text descriptions | agent | <!--stars:dwzhu-pku/PaperBanana-->⭐&nbsp;8.2k<!--/stars--> | [GitHub](https://github.com/dwzhu-pku/PaperBanana) | [Demo](https://dwzhu-pku.github.io/PaperBanana/) | [arXiv 2025](https://modelscope.cn/papers/2601.23265/) |
| codex-paper-figure-skill | Codex skill that turns paper sections, method descriptions, and figure concepts into editable draw.io academic figures | skill | <!--stars:pengqianhan/codex-paper-figure-skill-->⭐&nbsp;37<!--/stars--> | [GitHub](https://github.com/pengqianhan/codex-paper-figure-skill) | - | - |
| Origin MCP | Call licensed Origin/OriginPro from AI on Windows to perform weighted data fitting, export single- or double-column journal figures, and keep the Origin project editable | MCP | <!--stars:Ge-Shun/origin-mcp-->⭐&nbsp;200<!--/stars--> | [GitHub](https://github.com/Ge-Shun/origin-mcp) | [Journal figure example](https://github.com/Ge-Shun/origin-mcp/blob/main/docs/tools.md#journal-png-export) | - |

---

## 7 ✍️ Paper Writing, Submission & Peer Review

Drafting, polishing, citation verification, LaTeX assistance, rebuttal, reviewing. Survey generation goes in Stage 2.

| Project | Description | Type | Stars | Link | Demo | Paper |
|---|---|---|---|---|---|---|
| Academic Research Skills | Claude Code skill suite covering academic writing, polishing, submission checks, and publication workflow | skill | <!--stars:Imbad0202/academic-research-skills-->⭐&nbsp;62.3k<!--/stars--> | [GitHub](https://github.com/Imbad0202/academic-research-skills) | - | - |
| RefChecker | Academic reference validation tool for checking citation existence, metadata errors, and likely fabricated references | tool | <!--stars:markrussinovich/refchecker-->⭐&nbsp;609<!--/stars--> | [GitHub](https://github.com/markrussinovich/refchecker) | - | - |
| Research Paper Lifecycle Skills | Agent Skills package for literature review, citation verification, submission checks, rebuttals, artifacts, slides, and posters | skill | <!--stars:ShaishavMaisuria/research-paper-lifecycle-skills-->⭐&nbsp;136<!--/stars--> | [GitHub](https://github.com/ShaishavMaisuria/research-paper-lifecycle-skills) | [Website](https://shaishavmaisuria.github.io/research-paper-lifecycle-skills/) | - |
| ScholarCopilot | Open-source academic writing assistant that jointly performs text completion and context-aware paper retrieval to suggest and insert relevant citations while drafting | tool | <!--stars:TIGER-AI-Lab/ScholarCopilot-->⭐&nbsp;253<!--/stars--> | [GitHub](https://github.com/TIGER-AI-Lab/ScholarCopilot) | [Demo](https://huggingface.co/spaces/TIGER-Lab/ScholarCopilot) | [COLM 2025](https://arxiv.org/abs/2504.00824) |
| PaperPRISM | Codex-native research-to-paper workflow helping AI researchers organize existing research assets, plan paper structure, check claims against evidence, write LaTeX manuscripts, simulate reviews, and plan revisions | workflow | <!--stars:XueruiSu/Paper-PRISM-->⭐&nbsp;109<!--/stars--> | [GitHub](https://github.com/XueruiSu/Paper-PRISM) | [Quick Start](https://github.com/XueruiSu/Paper-PRISM#quick-start) | - |
| Oleafly | Local-first LaTeX, Typst and Markdown scientific writing editor with live PDF preview, Zotero citations, Git history and real-time collaboration, and direct invocation of agents such as Claude Code and Codex; also covers citation management in Stage 2 | tool | <!--stars:Oleafly/Oleafly-->⭐&nbsp;1.5k<!--/stars--> | [GitHub](https://github.com/Oleafly/Oleafly) | [Website](https://oleafly.com) | - |

---

## 8 📦 Reproduction, Release & Archiving

Code reproduction, demo experience, model & dataset publishing.

| Project | Description | Type | Link | Guide |
|---|---|---|---|---|
| ModelScope Studios | Host research demo reproduction, release, and hands-on experience | platform | [ModelScope Studio](https://modelscope.cn/studios) | [Docs](https://modelscope.cn/docs/studios/intro) |
| ModelScope Notebook | Free cloud Jupyter with GPU, persistent storage, and AI coding assistance | platform | [Gallery](https://modelscope.cn/gallery) | [Guide](https://modelscope.cn/learn/434367) |
| ModelScope AI for Science | Open-source AI4Science model hub covering life, earth, material, and social sciences | platform | [Nexa Models](https://modelscope.cn/nexa/models) | [Docs](https://modelscope.cn/docs/nexa/intro) |
| Paper2Code | Multi-agent system converting academic papers into runnable code repositories | agent | [GitHub](https://github.com/going-doer/Paper2Code) | [Quick Start](https://github.com/going-doer/Paper2Code#-quick-start) |
| data-to-paper | Multi-AI-agent system that autonomously produces verifiable papers from raw data | python pkg | [GitHub](https://github.com/Technion-Kishony-lab/data-to-paper) | - |
| Manage AI Research Projects | Agent Skill for Claude Code/Codex to scaffold reproducible research projects, audit metadata and result traceability, and record AI workflow assets | skill | [GitHub](https://github.com/Devin-jun/Manage-AI-Research) | [README](https://github.com/Devin-jun/Manage-AI-Research/blob/main/README.md) |
| OrcaReplay | Records AI agent model interactions and tool execution traces locally; during replay, model responses are served from the recording without consuming model tokens, enabling offline experiment reproduction without an API key or re-running from a chosen step with a different model | tool | [GitHub](https://github.com/Continuum-AI-Corp/OrcaReplay) | [Integrations](https://github.com/Continuum-AI-Corp/OrcaReplay/blob/main/docs/integrations.md) |

---

## 9 📡 Dissemination, Teaching & Impact Analysis

Slides, posters, blog posts, social media outreach, citation analysis, academic influence tools.

| Project | Description | Type | Stars | Link | Demo/Practice | Paper |
|---|---|---|---|---|---|---|
| CitationClaw | Agent-powered explainable citation impact mining for post-publication analysis | tool | <!--stars:VisionXLab/CitationClaw-->⭐&nbsp;314<!--/stars--> | [GitHub](https://github.com/VisionXLab/CitationClaw) | [ModelScope Studio](https://modelscope.cn/studios/fork?target=VisionXLab/CitationClaw) | - |
| ModelScope AI Super Resume | Build your research profile to showcase models, datasets, papers, demos, and academic influence | platform | - | [ModelScope](https://modelscope.cn/) | Examples: [VoyagerX](https://modelscope.cn/profile/VoyagerX) · [chenxie95](https://modelscope.cn/profile/chenxie95) | - |

---

## 🏆 Best Practices

| Title | Summary | Article | Demo |
|---|---|---|---|
| DIY Your Protein — AlphaFold3 Inference | Hands-on tutorial for protein structure prediction with AlphaFold3 on ModelScope | [Learn](https://modelscope.cn/learn/5526) | [Studio](https://modelscope.cn/studios/Z_biosketch/af3_infer_test/summary) |
| AI-Ready Remote Sensing: From Open Data to Open-Source Ecosystem | AI-Ready data intro and how ModelScope improves AI readiness for remote sensing research | [Learn](https://modelscope.cn/learn/434003) | - |
| Open Source GeoAI Practice with ModelScope | APGARSS tutorial collection: open-source GeoAI practice based on ModelScope | [Learn](https://modelscope.cn/learn/434198) | - |
| [PaperSeek - Literature Search with Natural Language](https://github.com/paperseek/paperseek) | A practical workflow for natural-language literature search, automatic query expansion, and candidate paper collection | [Learn](https://modelscope.cn/learn/434408) | [Studio](https://modelscope.cn/studios/HongMingfeng/PaperSeek) |

---

## 📋 Inclusion Criteria

What we look for:

- ✅ Clearly targets scientific research scenarios (not general-purpose AI assistants)
- ✅ Has runnable code or a reusable workflow
- ✅ Actively maintained (updated within the last 6 months)
- ✅ Clear documentation or README for onboarding
- ✅ Addresses real research pain points with demonstrated use cases
- ✅ Open source or has a free tier

Bonus points: backed by a paper · has a live demo · cited by the research community · validated in real projects

---

## 🤝 How to Contribute

Beyond recommending existing open-source projects, we **especially encourage** you to distill AI-assisted workflows you've actually run in your own research.

**Contribution types:**

- 🔗 **Recommend a Resource**: Suggest a tool/paper/agent/skill you've used — just add a row to the relevant stage table with a one-line description of your use case.
- 📝 **Share a Best Practice**: Share a reusable workflow you've built, for example:
  - A real research scenario ("I used it for literature review in XXX, saving ~X hours")
  - Failure cases & boundaries ("Doesn't work well in Y scenario because of Z")

**How to contribute:** Add a row at the end of the relevant stage table, and fill in a link in the "Demo/Practice" column. We recommend publishing on [ModelScope Learn](https://modelscope.cn/learn) with the `#vibe-research` tag for discoverability; external links are also welcome. If your practice spans multiple stages, place it in the most core stage and note "also covers stage X" in the description.

**About the Stars column:**
- Stars are automatically maintained by GitHub Action — **just add the marker on first submission**, and they will be updated automatically
- When adding a new project, fill the `Stars` column with:
  ```
  `<!--stars:OWNER/REPO-->⭐ updating<!--/stars-->`
  ```
  For example:
  ```
  | DeepScientist | Local-first autonomous research studio... | agent | <!--stars:ResearAI/DeepScientist-->⭐&nbsp;3.5k<!--/stars--> | [GitHub](...) | [Demo](...) | [arXiv 2025](...) |
  ```
- Update frequency:
  - **Scheduled**: Daily at 2:00 AM (UTC)
  - **Immediate**: Triggered right after a PR is merged to `main` if `README.md` is changed
- If the GitHub API is temporarily unavailable, the script automatically keeps the previous star count — no blank values

---

## 🙏 Acknowledgments

Thanks to all contributors for their participation and sharing!

<p align="center">
  <a href="https://github.com/modelscope/Awesome-Vibe-Research/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=modelscope/Awesome-Vibe-Research" />
  </a>
</p>

---

<p align="center">
  <a href="https://modelscope.cn">
    <img src="https://img.shields.io/badge/ModelScope-Community-blueviolet?style=flat-square" alt="ModelScope"/>
  </a>
  <a href="https://github.com/modelscope/Awesome-Vibe-Research">
    <img src="https://img.shields.io/github/stars/modelscope/Awesome-Vibe-Research?style=social" alt="GitHub stars"/>
  </a>
  <a href="https://github.com/modelscope/Awesome-Vibe-Research/issues">
    <img src="https://img.shields.io/github/issues/modelscope/Awesome-Vibe-Research?style=flat-square" alt="Issues"/>
  </a>
</p>
