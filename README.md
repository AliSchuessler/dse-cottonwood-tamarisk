# dse-cottonwood-tamarisk
R code for the manuscript *Fungal Endophyte Communities are Similar in Composition but have Different Effects on a Native and an Invasive Plant Species*.

The analyses compare dark septate endophyte (DSE) communities in the roots of *Populus fremontii* and *Tamarix* sp. and evaluate plant trait responses to fungal inoculation.

## Analyses

- Align fungal ITS sequences from FASTA files, build a phylogenetic tree, and visualize isolate counts by host.
- Compare DSE isolation frequency, Shannon diversity, and community composition between hosts.
- Run separate principal component analyses of root and leaf traits for each host to visualize differences among inoculum treatments.
- Plot plant-level log response ratios and compare inoculated plants with controls using Welch’s t-tests, with Benjamini–Hochberg-adjusted p-values.

## Software

Analyses were performed in R version 4.4.3.

