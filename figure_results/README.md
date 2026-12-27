# Figure results directory

This directory contains final visualizations generated from the transcriptomics and differential expression analysis of *Escherichia coli* ATCC 25922 across four treatment conditions (`ZnO40`, `ZnONPs40`, `ZnO20+20`, `ZnONPs20+20`) compared to the control (`C40`).

- **Global sample structure**
  - `PCA_plot.tiff` – principal component analysis (PCA) plot of samples.
    
- **Differential expression (volcano plots)**
  - `volcano_ZnO40.tiff` – volcano plot for `ZnO40` vs. `C40`.
  - `volcano_ZnONPs40.tiff` – volcano plot for `ZnONPs40` vs. `C40`.
  - `volcano_ZnO20.20 .tiff` – volcano plot for `ZnO20+20` vs. `C40` *(note: filename contains a space before `.tiff`)*.
  - `volcano_ZnONPs20.20.tiff` – volcano plot for `ZnONPs20+20` vs. `C40`.
    
- **Overlap across conditions (Venn diagrams)**
  - `venn_up.tiff` – overlap of significantly up-regulated genes across conditions.
  - `venn_down.tiff` – overlap of significantly down-regulated genes across conditions.
    
- **Gene Ontology (GO) enrichment – Biological Process**
  - `ZnO40_GO_BP_rf_FDR.tiff` – GO Biological Process enrichment plot for `ZnO40`.
  - `ZnONPs40_GO_BP_rf_FDR.tiff` – GO Biological Process enrichment plot for `ZnONPs40`.
  - `ZnO20+20_GO_BP_rf_FDR.tiff` – GO Biological Process enrichment plot for `ZnO20+20`.
  - `ZnONPs20+20_GO_BP_rf_FDR.tiff` – GO Biological Process enrichment plot for `ZnONPs20+20`.
  
- **Protein–protein interaction networks (STRING)**
  - `ZnO40_string_up.png` / `ZnO40_string_down.png` – STRING networks for up- and down-regulated genes in `ZnO40`.
  - `ZnONPS40_String_up.png` / `ZnONPS40_String_down.png` – STRING network for upregulated and down-regulated genes in `ZnONPs40`.
  - `ZnO20+20_string_up.png` / `ZnO20+20_string_down.png` – STRING networks for up- and down-regulated genes in `ZnO20+20`.
  - `ZnONPs20+20_sring_up.png` / `ZnONPs20+20_string_down.png` – STRING networks for up- and downregulated genes in `ZnONPs20+20`.
