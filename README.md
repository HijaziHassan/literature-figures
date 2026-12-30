# Figures from the literature

Reproductions of selected figures from the scientific literature, related to my research themes, written in R and Quarto. Each page gives the context, the equations and the code.

**Website:** https://HijaziHassan.github.io/literature-figures/

## Figures

| Figure | Topic | Source |
|---|---|---|
| [Protein concentration and affinity measurements](figures/bui2025-titration-curves/index.qmd) | Theoretical GBP–glycan titration curves | Bui *et al.*, [doi:10.1002/mas.21943](https://doi.org/10.1002/mas.21943), Figure 2 |

## Run locally

Requires R (4.1 or later), [Quarto](https://quarto.org) and the R packages `tidyverse`, `knitr` and `rmarkdown`.

```r
install.packages(c("tidyverse", "knitr", "rmarkdown"))
```

```bash
quarto preview
```

## Adding a figure

Create `figures/<author><year>-<topic>/index.qmd` with a title, description, date and categories. The gallery picks it up automatically.

## Licence

Code: MIT (see `LICENSE`). Text and figures I created: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The original publications remain the property of their rights holders.
