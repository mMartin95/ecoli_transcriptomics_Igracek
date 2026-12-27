# Transcriptomic analyses of E. coli strains repeatedly exposed to zinc (ZnO, ZnONPs) and strains with withdrawal after twentieth subculture.

The graphical project scheme is visualized in `igracek_scheme.png`.

Variant validation and structural variation (SV) pipeline revealed specific mutations in coding and intergenic regions for *Escherichia coli* strains subjected to long-term sub-inhibitory zinc stress up to the 40th subculture (ZnO40, ZnONPs40) and withdrawal lineages (ZnO20+20, ZnONPs20+20) in comparison to untreated control sample (C40):

#### ZnO40

| Gene symbol | Genomic impact / Mutation type | Protein / Functional Impact | log2FoldChange | padj | Functional Consequence |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **mltF** | c.154A>C | p.Thr52Pro | +0.079 | 0.718 | Membrane-bound lytic murein transglycosylase F disruption |
| **topA** | c.1392G>T | p.Leu464Leu (synonymous) | -1.150 | 1.76e-04 | Low functional impact on DNA topoisomerase 1 |
| **cpxA** | c.518T>C | p.Leu173Pro | +0.677 | 0.00554 | Sensor histidine kinase disruption |

| Region / Location | Variant Details | log2FoldChange | padj | Biological context |
| :--- | :--- | :---: | :---: | :--- |
| **Upstream yfiR** | c.-4818T>C | +1.089 | 0.00397 | Modification in a densely packed intergenic space (affecting overlapping transcripts like *yfiR*, *raiA*, and *bamD*) |
| **Upstream rpoB** | c.-279G>A | +2.599 | 8.86e-09 | Promoter/regulatory mutation upstream of the RNA polymerase subunit operon (*rpoB/rpoC*) |
| **Upstream gene-DR76_RS27940** (hypothetical protein) | c.-2097G>A | -0.692 | 0.0414 | Hypothetical protein encoding tail fiber assembly protein |

#### ZnONPs40

| Gene symbol | Genomic impact / Mutation type | Protein / Functional impact | log2FoldChange | padj | Functional consequence |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **cdsA** | c.686T>C | p.Leu229Ser | +0.085 | 0.807 | Phosphatidate cytidylyltransferase disruption |
| **cdsA** | c.82T>G | p.Phe28Val | +0.085 | 0.807 | Second missense mutation in Phosphatidate cytidylyltransferase leading to disruption |
| **gene-DR76_RS17725** (hypothetical protein) | c.669G>A | p.Ser223Ser | -1.859 | 6.40e-13 | Low impact on uncharacterized protein |
| **gene-DR76_RS06855** (hypothetical protein) | c.84A>C | p.Val28Val | -2.114 | 1.27e-04 | Low impact on uncharacterized protein |

| Structural event | Genomic coordinates | Size | Affected locus / genes | Functional consequence |
| :--- | :--- | :---: | :--- | :--- |
| **Large Deletion (MC)** | NZ_CP009072:3,613,985 – 3,619,728 | Δ 5,743 bp | partially DR76_RS17700, DR76_RS17705, DR76_RS17710, DR76_RS17715, DR76_RS17720, partially DR76_RS17725 (6 genes) | Complete loss of the Type VI secretion system (T6SS) Vgr family operon. |

| Identifier | Gene | log2FoldChange | padj |
| :--- | :--- | :---: | :---: |
| DR76_RS17700 | type VI secretion system Vgr family protein | -0.904 | 9.91e-03 |
| DR76_RS17705 | type VI secretion system PAAR protein | -8.392 | 2.34e-10 |
| DR76_RS17710 | hypothetical protein | -9.040 | 7.39e-16 |
| DR76_RS17715 | hypothetical protein | -11.776 | 2.43e-20 |
| DR76_RS17720 | DUF4123 domain-containing protein | -9.293 | 2.77e-13 |
| DR76_RS17725 | type VI secretion system Vgr family protein | -1.859 | 6.40e-13 |

#### ZnO20+20

| Gene symbol | Genomic impact / Mutation type | Protein / Functional Impact | log2FoldChange | padj | Functional Consequence |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **qorB** | c.541G>A | p.Val181Met | -0.496 | 0.238 | Quinone oxidoreductase disruption |
| **cysJ** | c.1636G>T | p.Gly546Cys | +0.407 | 0.385 | Sulfite reductase flavoprotein alpha-component modification |
| **deaD** | c.1535G>A | p.Gly512Asp | +1.562 | 0.00334 | DEAD-box RNA helicase disruption |

| Region / Location | Variant Details | log2FoldChange | padj | Biological context |
| :--- | :--- | :---: | :---: | :--- |
| **Upstream gene-DR76_RS03995** | c.-147G>A | -0.162 | 0.724 | Regulatory/promoter region modification near sugar acid transport/metabolism genes |

#### ZnONPs20+20

| Gene symbol | Genomic impact / Mutation type | Protein / Functional Impact | log2FoldChange | padj | Functional Consequence |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **hns** | c.19A>G | p.Ile7Val | -2.820 | 3.44e-09 | Missense mutation in the global transcriptional regulator and nucleoid-associated protein (NAP) H-NS |


---


## Project overview

This repository contains a comprehensive feature counts and DESEQ2 analysis for differential expression regarding each treated sample (ZnO40, ZnONPs40, ZnO20+20, ZnONPs20+20) to untreated control (C40) designed to uncover the **genetic drivers of zinc tolerance and cross-resistance to antibiotics** in *E. coli*.

By tracking genomic trajectories across prolonged heavy metal exposure and subsequent pressure withdrawal, this project investigates whether the observed antibiotic resistance phenotypes are underpinned by fixed genomic mutations (like hard selective sweeps in regulatory networks or efflux systems) or transient physiological adaptations.

A complete graphical scheme of the experimental evolution design is provided in `igracek_scheme.png`.

---

## Processing of the samples:

For transcriptomic analysis the samples of E. coli strains were in triplicates - **C40_1, C40_2, C40_3, ZnO40_1, ZnO40_2, ZnO40_3, ZnONPs40_1, ZnONPs40_2, ZnONPs40_3, ZnO20+20_1, ZnO20+20_2, ZnO20+20_3, ZnONPs20+20_1, ZnONPs20+20_2, ZnONPs20+20_3** were processed.

The sequencing datasets underwent the following processing pipeline:
- **Quality control**: Checked using `FastQC` (identifying adapter content and low-quality 3' ends).
- **Trimming**: Processed using `fastp` (minimum length 50 bp, minimum quality score Q20).
- **Quality control of trimmed reads**: Checked using `FastQC` and HTML reports of both raw and trimmed reads compiled using `MultiQC`.
- **Alignment**: Mapped against the *E. coli* ATCC 25922 reference genome using `Bowtie2`. Resulting SAM files were converted to BAM files, filtered, and indexed using `samtools`.
- **Alignment metrics**:
  - *Mapping efficiency* - Achieved a high overall read-mapping rate:
    - C40_1 **100%**, properly paired **94.68%**;
    - C40_2 **100%**, properly paired **94.27%**;
    - C40_3 **100%**, properly paired **91.29%**;
    - ZnO40_1 **100%**, properly paired **92.90%**;
    - ZnO40_2 **100%**, properly paired **91.53%**;
    - ZnO40_3 **100%**, properly paired **96.93%**;
    - ZnONPs40_1 **100%**, properly paired **92.94%**;
    - ZnONPs40_2 **100%**, properly paired **89.53%**;
    - ZnONPs40_3 **100%**, properly paired **89.85%**;
    - ZnO20+20_1 **100%**, properly paired **96.50%**;
    - ZnO20+20_2 **100%**, properly paired **96.50%**;
    - ZnO20+20_3 **100%**, properly paired **97.20%**;
    - ZnONPs20+20_1 **100%**, properly paired **74.16%**;
    - ZnONPs20+20_2 **100%**, properly paired **74.99%**;
    - ZnONPs20+20_3 **100%**, properly paired **78.86%**
  - *Mapping coverage & Depth* - Achieved near-complete genome coverage (**>99.89%**) with a stable mean sequencing depth ranging between **53× and 76×** across the circular reference chromosome (`NZ_CP009072`).
    - C40_1 **99.99%** coverage with mean sequencing depth **238.448x**;
    - C40_2 **99.99%** coverage with mean sequencing depth **210.573x**;
    - C40_3 **99.99%** coverage with mean sequencing depth **188.823x**;
    - ZnO40_1 **99.99%** coverage with mean sequencing depth **259.385x**;
    - ZnO40_2 **99.99%** coverage with mean sequencing depth **276.751x**;
    - ZnO40_3 **99.99%** coverage with mean sequencing depth **206.756x**;
    - ZnONPs40_1 **99.84%** coverage with mean sequencing depth **267.859x**;
    - ZnONPs40_2 **99.92%** coverage with mean sequencing depth **224.357x**;
    - ZnONPs40_3 **99.92%** coverage with mean sequencing depth **396.625x**;
    - ZnO20+20_1 **96.20%** coverage with mean sequencing depth **321.08x**;
    - ZnO20+20_2 **99.94%** coverage with mean sequencing depth **447.771x**;
    - ZnO20+20_3 **97.75%** coverage with mean sequencing depth **283.397x**;
    - ZnONPs20+20_1 **99.99%** coverage with mean sequencing depth **205.685x**;
    - ZnONPs20+20_2 **99.99%** coverage with mean sequencing depth **158.884x**;
    - ZnONPs20+20_3 **99.99%** coverage with mean sequencing depth **237.65x**
- **Counting of the reads**: The number of reads for each gene of each sample was calculated using `featureCounts`. Transcripts per million (TPM) values were calculated from counted gene reads (`gene_tpm.txt` in data directory).
- **Differential expression analysis**: The differential expression analysis was conducted for every treated sample (ZnO40, ZnONPs40, ZnO20+20, ZnONPs20+20) in comparison to control (C40) using `DESeq2` in RStudio.

---

## Post-DESeq2 processing, QC and differential expression:

- **TPM calculation:** Transcripts per million (TPM) were computed as an auxiliary expression metric and were not used for differential expression testing or downstream DEG selection.
- **Principal component analysis (PCA):** Prior to ordination, `DESeq2` count data (`dds`, normalized by internal size factors) were variance-stabilized using `vst(dds, blind = FALSE)`. PCA was computed via `plotPCA` (using the default top 500 most variable genes across samples) and extracted with `returnData = TRUE` to obtain sample coordinates (`PC1`, `PC2`) and explained variance percentages. Sample groups (`C40`, `ZnO20+20`, `ZnO40`, `ZnONPs20+20`, `ZnONPs40`) were mapped using a custom color palette.
- **Venn diagrams:** Significant up- and down-regulated DEGs (`padj <= 0.05` and `|log2FoldChange| >= 1.5`, extracted from `DESeq2` result tables) were used to generate four-way Venn diagrams in `ggvenn` separately for up- and down-regulated gene (`venn_up.tiff` and `venn_down.tiff` in figure_results directory) sets. Additionally, all the intersected genes among the samples are mentioned in the file `Intersection_significant_regulation.xlsx`.
- **STRING and GO:BP annotation:** Filtered DEG lists (`padj <= 0.05`, `|log2FoldChange| >= 1.5` from `DESeq2` results) were submitted to STRING per condition (and split by regulation and visualized as dot blot `ZnO40_string_down.png`, `ZnO40_string_up.png`, `ZnONPS40_String_up.png`, `ZnONPs40_String_down.png`, `ZnO20+20_string_down.png`, `ZnO20+20_string_up.png`, `ZnONPs20+20_sring_up.png`, `ZnONPs20+20_string_down.png`) to export Gene Ontology Biological Processes (GO:BP) enrichment tables (`ZnO40_up.xlsx`, `ZnO40_down.xlsx`, `ZnONPs40_up.xlsx`, `ZnONPs40_down.xlsx`, `ZnO20+20_up.xlsx`, `ZnO20+20_down.xlsx`, `ZnONPs20+20_down.xlsx` in data directory).
- **Picking ATB related GO:BP terms:** ATB related GO terms connected to Biological processes (BP) were selected (`FINAL_ZnO40_ATB_selected_genes.xlsx`, `FINAL_ZnONPs40_ATB_selected_genes.xlsx`, `FINAL_ZnO20+20_ATB_selected_genes.xlsx`, `FINAL_ZnONPs20+20_ATB_selected_genes.xlsx` in data directory) and connected with phenotype results from the Minimum inhibitory concentration determination to clinically used antibiotics and evaluated for the connection with the observed phenotype.


### DESeq2 Output Tables
Following `DESeq2` modeling, full un-filtered result tables (raw/complete `DESeq2` output per contrast) were exported as the source of truth for downstream filtering, visualization, and reproducibility. These raw result tables were saved as `res_ZnO40_vs_C40.csv`, `res_ZnONPs40_vs_C40.csv`, `res_ZnO20+20_vs_C40.csv` and `res_ZnONPs20+20_vs_C40.csv` containing columns - baseMean, log2FoldChange, lfcSE, stat, pvalue, padj and Geneid.
Furthermore, the tables were enriched for additional columns generated based on the information from the gff3 file used for the `DESeq2` analysis. These contained gene, gene_attr, name_attr, old_locus_tag, biotype, is_pseudo, seqid, start, end, strand, feature_types, product and protein_id and saved as file `Igracek_transcriptome_raw_DEF_data.xlsx` in data directory.

### PCA Analysis
Principal component analysis (PCA) of the *E. coli* transcriptomic dataset shows that the first two principal components explain 89% of the total variance (PC1: 69%, PC2: 20%). Biological triplicates cluster tightly together, indicating good replicate reproducibility and sample quality. Based on cluster proximity along the first two principal components, `ZnO40` and `ZnONPs40` appear closest to each other, suggesting a more similar expression profile, while `C40` and `ZnO20+20` show weaker proximity while remaining distinct groups.

- **Figure:** `PCA_plot.tiff` in figure_results directory.

---

## Differential Expression and Overlap Summary (vs. `C40`)

Differentially expressed genes (DEGs) were filtered from the `DESeq2` tables using `padj <= 0.05` and `|log2FoldChange| >= 1.5` (up-regulated: `log2FoldChange >= 1.5`, down-regulated: `log2FoldChange <= -1.5`). Overall expression distributions are visualized via Volcano plots (`-log10(padj)` on the Y-axis and `log2FoldChange` on the X-axis) for each treatment (`figure_results/volcano_ZnO40.tiff`, `figure_results/volcano_ZnONPs40.tiff`, `figure_results/volcano_ZnO20.20 .tiff`, and `figure_results/volcano_ZnONPs20.20.tiff`), and gene overlaps are shown in four-way Venn diagrams separated into up- and down-regulated sets (`figure_results/venn_up.tiff` and `figure_results/venn_down.tiff`).

The individual treatments differ markedly both in the total number of DEGs and in the balance between up- and down-regulated transcripts:

| Comparison | total_DEG | up | down |
| :--- | :---: | :---: | :---: |
| `ZnO40_vs_C40` | 546 | 465 | 81 |
| `ZnONPs40_vs_C40` | 359 | 211 | 148 |
| `ZnO20+20_vs_C40` | 214 | 194 | 20 |
| `ZnONPs20+20_vs_C40` | 464 | 4 | 460 |

`ZnO40` shows a strong shift toward up-regulation (465 up vs. 81 down), whereas `ZnONPs20+20` is dominated by down-regulated genes (4 up vs. 460 down).

### Shared Response and PCA Alignment

The largest overlap is observed between `ZnO40` and `ZnONPs40` (254 shared DEGs overall by `Geneid`, including 189 jointly up-regulated and 64 jointly down-regulated genes, plus 1 gene regulated in opposite directions), with 143 up-regulated genes shared exclusively by this pair in the four-way Venn diagram. This substantial overlap aligns with the proximity of `ZnO40` and `ZnONPs40` on the PCA plot, indicating a largely shared transcriptional response at the `40` treatment level.

Alongside shared genes, each condition retains a distinct set of unique DEGs (e.g., 237 up-regulated genes unique to `ZnO40` and 108 unique to `ZnO20+20` in the four-way Venn diagram), pointing to condition-specific effects of zinc form (`ZnO` vs. `ZnONPs`) and dosing scheme (`40` vs. `20+20`).

---

## Gene Ontology:Biological Process Functional Enrichment – Biological Interpretation (`ZnO40` vs. `ZnONPs40`)

Chronic exposure of *E. coli* to sub-inhibitory concentrations of zinc in bulk oxide (**ZnO40**) and nanoparticle (**ZnONPs40**) forms triggers distinct adaptive programs, even though both regimens converge on metabolic remodeling, stress responses, and adjustments to macromolecular turnover.

---

## GO:BP Functional Enrichment – Bubble Plot Overview (All Four Treatments)

All four bubble plots share the same visual encoding: **X-axis** = `Rich factor`, **Y-axis** = GO:BP term, **bubble color** = `-log10(FDR)` (statistical support), and **bubble size** = `GeneNumber` (observed genes). For `ZnONPs40`, negative X values reflect the mirror split between `down` (left) and `up` (right) regulation. The sample `ZnONPs20+20` contains only down-regulated genes.

### Cross-Sample Summary
- **`ZnO40` (`ZnO40_GO_BP_rf_FDR.tiff` in figure_results directory):** Dominated by high-significance core expression and biosynthetic terms (*Translation*, *Gene expression*, *Protein metabolic process*, *Macromolecule biosynthetic process*, *Biosynthetic process*), with high-`Rich factor` outliers such as *L-arginine catabolic process to succinate* and *DNA-templated transcription termination*.
- **`ZnONPs40` (`ZnONPs40_GO_BP_rf_FDR.tiff` in figure_results directory):** Clear directional split: respiratory/TCA terms sit on the **down** side with strong `-log10(FDR)`, while glycolytic, amino-acid catabolic, stress, and *Glycolipid transport* terms sit on the **up** side.
- **`ZnO20+20` (`ZnO20+20_GO_BP_rf_FDR.tiff` in figure_results directory):** Compact set of 9 terms led by *Translation* and *Gene expression* (highest `-log10(FDR)`), plus small high-ratio terms (*Protein transport by the Tat complex* at `Rich factor = 1.0`, arginine catabolism) that should be read cautiously.
- **`ZnONPs20+20` (`ZnONPs20+20_GO_BP_rf_FDR.tiff` in figure_results directory):** Broad enrichment (72 terms) heavily anchored in respiration, TCA, translation, protein turnover, and stress (*Aerobic respiration*, *Translation*, *Tricarboxylic acid cycle*, *Regulation of protein metabolic process*, *Response to stress*), alongside smaller high-ratio modules (e.g., *Phage shock*, *Malate metabolic process*). Reflects a predominantly down-regulated DEG set (`460 down` vs. `4 up`); note in the caption that directional mirroring was not applied.

### Cross-resistance to antibiotics
- The phenotypization (Minimal inhibitory concentration analysis to antibiotics) revealed increased (some increased above the clinical threshold, meaning at the edge of resistance) or decreased MIC to specific antibiotics of *E. coli* ATCC 25922 continuously exposed to sub-inhibitory doses of zinc oxide or zinc oxide nanoparticles for the 40th subculture, as mentioned below.


| ATB Group | ATB | EUCAST MIC breakpoint [mg/L] > R | C40 (mg/L) | ZnO40 [mg/L] | ZnONPs40 [mg/L] |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Cephalosporines | Cefazolin | 4 | 2 | **4** (↑) | 2 |
| Cephalosporines | Ceftazidim | 4 | 0.25 | **0.5** (↑) | 0.25 |
| Aminoglycosides | Gentamicin | 2 | 1 | **2** (↑) | **0.5** (↓) |
| Aminoglycosides | Amikacin | 8 | 2 | **8** (↑) | **1** (↓) |
| Aminoglycosides | Netilmicin | 2 | 0.25 | **1** (↑) | 0.25 |
| Aminoglycosides | Tobramycin | 2 | 0.5 | **1** (↑) | 0.5 |
| Sulfonamides | Trimetoprim/sulfamethoxazole | 4 | 0.03/0.6 | **0.06/1.19** (↑) | 0.03/0.6 |
| Amphenicols | Chloramphenicol | 8 | 0.5 | 0.5 | **1** (↑) |

Based on these results, the analysis focused on significantly up-regulated or down-regulated genes potentially linked to ATB resistance development. Candidate pathways were selected from GO Biological Process (GO:BP) annotations obtained by uploading the gene sets to UniProt, and specific genes from those terms were summarized in the table below.

### Summary of ATB-resistance–related DEGs (GO:BP-selected overview)

| Condition | Selected genes (n) | Regulation split (up / down) | log2FC range | Dominant functional themes & top shifts |
| :--- | :---: | :---: | :---: | :--- |
| **ZnO40** | 50 | 46 ↑ / 4 ↓ | -4.22 to +4.71 | Strong up-regulation of stress/envelope & ROS response (e.g., *yodD*, *ldtD*, *katE*); down-regulation in *focA*, *ftnA*, *sodB* |
| **ZnONPs40** | 29 | 21 ↑ / 8 ↓ | -3.82 to +4.44 | Mixed shift with acid/stress chaperones up (*hdeA*, *hdeB*, *bfr*) and metal/ROS handling down (*sodB*, *focA*, *ftnA*) |
| **ZnO20+20** | 16 | 15 ↑ / 1 ↓ | -3.16 to +3.49 | Predominantly up-regulated after withdrawal (*ymdF*, *yodD*, *acpP*), single strong down-regulated locus (`WP_000583482.1`) |
| **ZnONPs20+20** | 51 | 0 ↑ / 51 ↓ | -5.06 to -1.55 | Uniformly down-regulated in the selected set (reflecting the `down`-only input branch; strongest drops in *sodB*, *focA*, *nlpI*) |

### Phenotype–Transcriptome Commentary
- **ZnONPs40 vs. aminoglycosides (↓ MIC for gentamicin and amikacin):** `ZnONPs40` shows a marked suppression of respiration/TCA together with lower *sodB*/*ftnA* and concurrent increases in *bfr* and stress chaperones (*hdeA*, *hdeB*). Because aminoglycoside uptake strongly depends on membrane potential / proton-motive force (PMF) and active respiration, this shift could plausibly contribute to lower MICs (a different/reduced energetic drive for uptake), even though shared stress/ROS overlap across the 40th-subculture up- and down-regulated intersections (*hdeA*, *hdeB*, *bfr* up, n = 189; *sodB*, *ftnA*, *focA*, *ompC* down, n = 58) shows that mRNA levels alone cannot explain opposite aminoglycoside MICs and point instead to condition-specific factors (such as respiration/PMF state, efflux, or uncaptured locus differences).
- **ZnO40 vs. cephalosporins and aminoglycosides (↑ MIC for cefazolin, ceftazidime, gentamicin, amikacin, netilmicin, tobramycin):** Strong up-regulation of envelope/stress and ROS responses (e.g., *ldtD* as a peptidoglycan-remodeling L,D-transpeptidase, *katE*) alongside decreased *focA*/*sodB*/*ftnA* may have an additive or supportive effect on higher MICs (cell-wall reinforcement/remodeling and buffering of secondary antibiotic-induced oxidative stress). For aminoglycosides, however, a “more UP genes in GO:BP” signal in `ZnO40` is rather indirect—especially given the shared core overlap with `ZnONPs40`—so changes in membrane transport/PMF (not resolved in the summary table) would be more mechanistically direct than *katE* alone.
- **ZnONPs40 vs. chloramphenicol (↑ MIC):** The mixed shift (stress/envelope adjustments plus iron/ROS handling, partly overlapping with `ZnO40`) may partially relate to a modest MIC increase (e.g., via altered permeability or stress tolerance), though for chloramphenicol, specific efflux or target/ribosome modifications are typically decisive and are not visible in this summary.
- **Trimethoprim/sulfamethoxazole (↑ in `ZnO40`):** Here, the envelope/ROS-biased GO:BP selection provides only a weak explanation for the MIC change (at most non-specific stress tolerance), rather than a folate-pathway target mechanism.
- **Persistent baseline signature across subcultures/recovery:** The recurrence of *sodB*, *ftnA*, *focA*, and *ompC* in the down-regulated overlaps between `ZnO40` and `ZnONPs20+20` (n = 37, plus *ompF*) and between `ZnONPs40` and `ZnONPs20+20` (n = 78, with *soxS* and *ahpC*) supports a conserved baseline redox/porin down-regulation rather than an antibiotic-specific resistance determinant.

---
