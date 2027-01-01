---
name: agentic-skills
description: "Workflow and scientific-writing Agent Skills (17 skills) for bioinformatics and R analysis projects, R package development, Quarto and Markdown authoring, git hygiene, file naming, Hugo blogs, recommendation letters, metadata column reports, lab archive entries, READMEs, resource-watched runs, tailored applications, and key-points reports. Use when a task involves analysis project setup, scientific writing or Quarto rendering, R code or package maintenance, repository hygiene, or application and lab documentation workflows."
---

# Agentic Skills — Router

This bundle contains the complete wolf5996 **agentic-skills** collection (17 skills).
`$SKILLS_ROOT` is the directory containing this `SKILL.md` (for example
`~/.cc-switch/skills/agentic-skills`, or whichever path the host reports as this
skill's base directory).

Each sub-skill lives at `$SKILLS_ROOT/<skill-name>/SKILL.md`, with any bundled
`assets/`, `references/`, `scripts/`, or templates in that sub-skill's directory.

## Skills in this bundle

- **`agent-report-style`** — Use for every reply that reports on work — proposing changes before editing, reporting what was changed, summarising findings, or asking the user to decide something. Enforces short, key-points-only reports and a propose-then-wait workflow before any file edits.
- **`creating-analysis-projects`** — Use when setting up a new R or bioinformatics analysis project, scaffolding directory structures, refactoring messy scripts into clean pipelines, or establishing project conventions. Use when the user says "init", "set up a project", "refactor these scripts", or "create a pipeline".
- **`developing-r-packages`** — Use when creating, modifying, or maintaining R packages. Use when editing R/ source files, DESCRIPTION, NAMESPACE, roxygen2 documentation, tests, or CI workflows in an R package context. Use when adding functions, bumping versions, managing dependencies, or preparing releases.
- **`git-hygiene`** — Use when making git commits, writing commit messages, creating branches, or managing version control history. Use when the user asks to commit, when a task is complete and needs committing, or when reviewing commit message style. Also use when rebasing, squashing, or rewriting commit history.
- **`hugo-blog`** — Use when adding, editing, or publishing blog posts on the Hugo personal site at badran-elshenawy.netlify.app. Use when creating new series posts, rendering R Markdown to markdown, updating the README, or committing and pushing content. Applies to all work in the my_website repository.
- **`md-format`** — Use when writing or editing .md, .rmd, or .qmd files. Apply when authoring lists, headings, or structured content rendered by pandoc — including Hugo (via hugodown), Quarto, or plain markdown pipelines.
- **`md-to-html`** — Use when converting a markdown file produced by Claude into a rendered self-contained HTML document via Quarto. Triggers include requests to render md to html, convert markdown output to a polished document, or produce a shareable HTML from a markdown draft.
- **`naming-conventions`** — Use when renaming files, organising media assets, or establishing file naming standards for any project. Applies to images, documents, data files, and outputs. Enforces kebab-case with descriptive names, ISO 8601 dates, and zero-padded sequential numbering.
- **`qmd-runner`** — Use when debugging Quarto (`.qmd`) notebooks chunk-by-chunk via auto-generated tryCatch runners. Triggers when a `quarto render` fails opaquely, when you need to surface every failing chunk in one pass rather than stop at the first error, when iteratively fixing analysis pipelines (Seurat / Bioconductor / GSEA / biomaR…
- **`recommendation-letter-workflow`** — Use when creating or maintaining a repository of recommendation letters for applications, especially Quarto-based .qmd letters rendered to PDF. Use for bootstrapping a new repo, adding a new institution folder, editing an existing letter, or rendering final PDFs from application-specific materials.
- **`reporting-metadata-columns`** — Use when documenting, describing, auditing or presenting the metadata columns of a Seurat object (or SingleCellExperiment, AnnData obs, or any per-cell table) as a reference report.
- **`resource-watched-run`** — Use when launching any heavy local job (R, Python or shell; Seurat conversions, cellranger, multi-GB rds or h5 writes, long loops over many files) that could exhaust RAM, swap or disk on the local machine.
- **`tailoring-applications`** — Use when tailoring CVs and cover letters for job applications (academic or industry). Use when parsing job adverts, scaffolding application directories, drafting cover letters, or tailoring CVs to specific roles. Use when the user shares a job advert (text, URL, or PDF) and wants application documents produced.
- **`write-readme`** — Use when creating or rewriting a root README.md for a GitHub repository, especially analysis projects (Seurat, Bioconductor, Quarto pipelines), R packages, or research code. Use when the user asks for a README, asks to "document the repo", or creates a GitHub repo and needs a front page.
- **`writing-labarchive-entries`** — Use when creating lab notebook documentation, LabArchive entries, or detailed records for datasets, analysis pipelines, tools, packages, or educational content. Use when documenting a completed workflow, evaluating a new tool, recording literature notes, or creating reference documentation for a project.
- **`writing-qmd-scientific`** — Use when creating or editing Quarto (.qmd) documents for scientific analysis. Use when writing analysis pipelines, bioinformatics workflows, or scientific notebooks. Use when structuring code chunks with surrounding documentation, rationale, or methodology descriptions.
- **`writing-r-code`** — Use when writing, editing, or reviewing R code in any project. Use when working with Seurat, Bioconductor, tidyverse, scRNA-seq pipelines, or any R-based analysis. Use when generating code chunks for QMD documents, R scripts, or interactive sessions.

## How to use a skill

1. Match the user's request against the descriptions above. If none is an obvious
   match, list the directories under `$SKILLS_ROOT` and read the frontmatter of
   each `$SKILLS_ROOT/*/SKILL.md` to choose.
2. Read the selected `$SKILLS_ROOT/<skill-name>/SKILL.md` in full before acting.
3. Resolve any `assets/`, `references/`, `scripts/`, or relative paths in that
   skill against its own directory (`$SKILLS_ROOT/<skill-name>`).
