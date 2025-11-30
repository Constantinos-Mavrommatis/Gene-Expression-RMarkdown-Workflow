# RDS Assignment — Gene Expression Analysis (R Markdown)

This repository contains the **original R Markdown analysis** for my RDS class assignment. The project processes gene-expression data and produces a clear, reproducible report with **two heatmaps**, a **scatter plot**, and **box plots**—implemented with tidyverse tools and **defensive programming** (e.g., `tryCatch`, duplicate checks, positivity checks). The Report was awarded a grade of 80% (High Distinction)

---

## Project goals

- Build a **reproducible analysis** that loads, validates, and transforms gene-expression data, then renders an HTML/Word report from a single Rmd.
- Apply **defensive programming** so the script fails early with helpful messages (file existence, duplicate keys, positivity check before log transforms).
- Generate **insightful visualizations** (clustered heatmaps, scatter and distribution plots) that communicate differences across treatment groups.

---

## What’s included

- **`Report.Rmd`** — original analysis (unchanged).
- **`docs/Assignment_Spec.pdf`** — brief/marking scheme (if present).
- **`docs/Student_Report.docx`** — submitted write-up (if present).
- **`.gitignore`** (ignores knitted outputs and RStudio files), **LICENSE** (MIT).

> This repo intentionally keeps the script as submitted, with minimal scaffolding so a reviewer can knit and inspect quickly.

---

## How to run

### Option A — RStudio (easiest)
1. Open `Report.Rmd`.
2. Click **Knit** → choose **HTML** or **Word**.

### Option B — Command line
```bash
# HTML output
Rscript -e "rmarkdown::render('Report.Rmd', output_format = 'html_document')"

# Word output
Rscript -e 'rmarkdown::render("Report.Rmd", output_format = "word_document")'
```

If R asks for packages, install once:
```r
install.packages(c("rmarkdown","readr","dplyr","tidyr","ggplot2","pheatmap"))
```

---

## Data expectations

The analysis assumes four input tables (names may differ depending on the assignment pack):

- **`data_all.csv`** — expression matrix (rows = genes, columns = samples). Values must be **positive** (needed for `log2(x + 1)`).
- **`gene_annotation.csv`** — gene metadata (e.g., `Gene`, `LongName`, `Type`).
- **`sample_annotation.csv`** — sample metadata (e.g., `SampleName`, `TreatmentGroup`).
- **`genelist_XX.txt`** — curated list of genes to focus on.

> If your filenames or delimiters differ, adjust the read paths and `read_*` calls at the top of the Rmd.

---

## Methods & techniques

### Defensive programming (why it’s robust)
- **Safe I/O with `tryCatch`**: reading functions are wrapped so missing or malformed inputs produce clear, actionable errors (not cryptic traces).
- **Duplicate checks**: key IDs (e.g., `Gene`, `SampleName`) are checked, and duplicates are removed with a message to prevent inflated joins.
- **Positivity assertion**: we assert all expression values are **> 0** before applying `log2(x + 1)`, avoiding undefined values and misleading plots.
- **Explicit assumptions**: when focusing on the gene list, we keep only the intersection and **relabel rows** with `LongName` for more readable figures.

### Tidy pipeline
- **`readr`/`dplyr`/`tidyr`** for fast, pipe-based transformations that are easy to review.
- **Long format** for plotting with ggplot, enabling consistent aesthetics and optional facetting.

### Visualizations
- **Heatmaps** (`pheatmap`):
  - a **bi-clustered** heatmap (rows & columns) with row/column annotations (`Type`, `TreatmentGroup`);
  - a **rows-clustered-only** heatmap to emphasize gene patterns across treatments.
- **Scatter plot**: log2 expression by gene, colored/shaped by treatment group, with median overlays.
- **Box plots**: distribution of log2 expression by treatment group, with jittered points to show spread.

### Reproducibility & transparency
- Entire workflow in a **single Rmd**, so the analysis is fully visible and re-runnable.
- Ends with `sessionInfo()` to record package versions and platform details.
- Deterministic outputs (no random seeds required for these plots).

---

## Repository structure

```
.
├─ Report.Rmd                 # original analysis (unchanged)
├─ docs/
│  ├─ Assignment_Spec.pdf     # brief/marking scheme (optional)
│  └─ Report.docx             # submitted write-up (optional)
├─ .gitignore                 # ignores knitted outputs and RStudio caches
├─ LICENSE (MIT)
└─ README.md
```

---

## Limitations & future improvements

- **Filenames & delimiters**: code expects specific names; update read paths if your pack differs.

---

## License

MIT
