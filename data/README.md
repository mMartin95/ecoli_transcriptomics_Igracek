# Data directory

This directory contains reference files, intermediate tables, and processed results used for annotation, differential expression analysis, and downstream interpretation.

- **Reference and annotation files** (used for annotation and DESeq2 analysis):
  - `ATCC25922.fasta` – reference genome FASTA sequence.
  - `ATCC25922.gb` – GenBank annotation file.
  - `ATCC25922.gff3` – original GFF3 annotation file.
  - `ATCC25922_clean.gff3` – modified version of `ATCC25922.gff3` with the whole-chromosome `region` record (`NZ_CP009072.1`, `gbkey=Src`, `1..5130767`) removed.
- **Count-derived and DESeq2 outputs** (generated in RStudio):
  - `gene_tpm.txt` – calculated TPM values.
  - `Igracek_transcriptome_raw_DEF_data.xlsx` – DESeq2 differential expression results for all four conditions (`ZnO40`, `ZnONPs40`, `ZnO20+20`, `ZnONPs20+20`) relative to the control (`C40`).
- **Intersected DEGs** (`padj <= 0.05` and `|log2FoldChange| >= 1.5` across all four conditions: `ZnO40`, `ZnONPs40`, `ZnO20+20`, `ZnONPs20+20`):
  - `Intersection_significant_regulation.xlsx` – names of genes shared across the intersection.
- **GO enrichment tables** (Biological Process, Cellular Component, and Molecular Function for significant DEGs with `padj <= 0.05` and `|log2FoldChange| >= 1.5`):
  - `ZnO40_up.xlsx`
  - `ZnO40_down.xlsx`
  - `ZnONPs40_up.xlsx`
  - `ZnONPs40_down.xlsx`
  - `ZnO20+20_up.xlsx`
  - `ZnO20+20_down.xlsx`
  - `ZnONPs20+20_down.xlsx` *(`ZnONPs20+20_up.xlsx` is absent because no GO were observed for only 4 DEGs)*
- **Antibiotic resistance gene subsets** (significant DEGs with `padj <= 0.05` and `|log2FoldChange| >= 1.5` related to antibiotic resistance):
  - `FINAL_ZnO40_ATB_selected_genes.xlsx`
  - `FINAL_ZnONPs40_ATB_selected_genes.xlsx`
  - `FINAL_ZnO20+20_ATB_selected_genes.xlsx`
  - `FINAL_ZnONPs20+20_ATB_selected_genes.xlsx`


    
