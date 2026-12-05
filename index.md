# JIANG YONGJIE · Data Science Portfolio

**University of Macau · CISC7204 Data Science and Data Visualization**
**Class L — Team 01 · Student ID: MC653910**

## About me

I am an undergraduate student at the University of Macau. In CISC7204 I was the Project
Developer Lead for Team 01. I build reproducible data pipelines, document them so someone
else can run them, and turn the results into clear static and interactive visuals.

## Skills

- **Python**: pandas, NumPy, matplotlib, Plotly, Dash
- **Data work**: cleaning, joining, provenance checks, quality tables
- **Reproducibility**: numbered pipelines, README/codebook, environment files
- **Visualisation**: static figures with stated denominators, interactive dashboards
- **Tools**: Git / GitHub, Jupyter Notebook

## Semester Project — Mapping the World's Languages

**Question.** How are the world's documented languages distributed across macro-areas, and
where do endangered languages concentrate when the count is expressed as a share of each
area's own languages?

**What I built.** The numbered pipeline (`01_integrate.py` → `02_figures.py` →
`03_dashboard.py`), the quality table that prints every filter and exclusion, the
README/codebook, and the dashboard that reads the same processed table as the static figures.

![Figure 1 — the 8,296 documented languages with a macro-area](https://raw.githubusercontent.com/WingchikKong/cisc7204-language-project/main/images/fig1_world_languages.png)

![Figure 2 — word order across 1,375 languages](https://raw.githubusercontent.com/WingchikKong/cisc7204-language-project/main/images/fig2_word_order.png)

![Figure 3 — endangerment share by macro-area](https://raw.githubusercontent.com/WingchikKong/cisc7204-language-project/main/images/fig3_endangerment_share.png)

**Finding.** Endangerment is not distributed like language count. South America has the highest
share (56%, 373 of 671), while Eurasia has the largest raw count (750 of 1,965). The denominator
is each area's own documented languages, not the world total.

**Limitation.** The endangerment source is a community mirror of the UNESCO Atlas; word order
covers 16.6% of the mapped languages; and there is no speaker-level data, so severity cannot be
ranked.

**Data and licences.** Glottolog CLDF (CC BY 4.0), WALS Online (CC BY 4.0), and a community
mirror of the UNESCO Atlas (cited as a mirror).

**Quality table.** Printed by [`pipeline/01_integrate.py`](https://github.com/WingchikKong/cisc7204-language-project/blob/main/pipeline/01_integrate.py) —
27,177 Glottolog rows in, 8,296 languages with a macro-area out.

**Repository.** [cisc7204-language-project](https://github.com/WingchikKong/cisc7204-language-project)
**Status.** Complete — December 2026.

## Earlier Project — Education, Salary and Working Hours

**Question.** Does education level influence annual salary and weekly working hours?

![Salary and working hours](https://raw.githubusercontent.com/WingchikKong/data-science-project/main/violin_plot.png)

**Finding.** Higher education is associated with higher annual salary, while weekly working hours
remain relatively stable across education groups.

**Repository.** [data-science-project](https://github.com/WingchikKong/data-science-project)
**Status.** Complete — 2026.

## Contact

- University of Macau
- GitHub: [WingchikKong](https://github.com/WingchikKong)
