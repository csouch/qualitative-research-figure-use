# Figure Use in Qualitative Research Papers

**My section of QUIVR**, a team research project at the University of Washington Bothell that studied how qualitative research papers use visualizations.

📄 **Published paper:** Jaylo, Chastain, Nemec, **Ouch**, Asefa, Li, Ung & Trujillo (2026). *Visualization use in Qualitative Research Reports: Evolving media types and competing epistemologies.* ACM CHI 2026 Data Literacy Workshop. [arXiv:2603.27849](https://arxiv.org/abs/2603.27849)

## My question

How often do qualitative research papers use figures at all, and does that differ by **epistemology** (how the researchers believe knowledge is created)?

## Results

![Figure use results](figures/results.png)

*Real results from 120 coded papers (2020–2022). These correspond to Figures 1A and 1C in the paper.*

- **Over half of the papers had no figures.**
- **Constructivist papers used figures the most:** more than 12% had 5 or more.
- **Over 60% of objectivist and subjectivist papers had no figures.**

## What I did (R)

- Grouped papers into figure-use buckets with `case_when()`
- Reshaped the epistemology columns from wide to long with `pivot_longer()`
- Calculated **percentages within each epistemology**, since raw counts would be skewed by how common constructivist papers are
- Built the charts in `ggplot2`

## About the data

The team's coded dataset is not public. So that the code can still be run, `data/sample_coded_papers_SYNTHETIC.csv` is a **fake dataset** with the same columns. Charts generated from it are **not** the real results.

**Run it:** open `figure_use_analysis.Rmd` in RStudio and click **Knit**. Requires `dplyr`, `tidyr`, `ggplot2`, `readr`, and `rmarkdown`.

## Team & credit

Research team: Jayrylle R. Jaylo, Mia Chastain, Alli Nemec, Christina S. Ouch, Yared Asefa, Marcus Li, Andrew Ung. Faculty lead: Dr. Caleb M. Trujillo. This repository contains only my section of the analysis.
