# Practical: breast cancer genomics before and after preoperative treatment

English adaptation for MMCE2027, the EMBO Practical Course on Mathematical modeling and artificial intelligence in cancer evolution, Valparaíso, Chile, 3–8 January 2027.

Originally developed by Luis Zapata Ortiz for the Genetics MSc at the University of Chile, as a guided 90-minute R Markdown session.

## Getting started

1. Open this folder as your working directory in RStudio.
2. Install R ≥4.2 and the packages `ggplot2`, `ggsci`, `patchwork`, `nnls` and `rmarkdown`.
3. Open `Practica_GenomicaCancer.Rmd` and run its chunks in order, or select Knit.
4. The rendered walkthrough is `Practica_GenomicaCancer.html`. The copy in `soluciones/` contains the same executed results. Figures are generated in `figuras/`.

## Files

| Path | Purpose |
|---|---|
| `Practica_GenomicaCancer.Rmd` | Student guide with objectives, schedule, code and discussion questions |
| `scripts/funciones_practica.R` | VCF parsing, CCF, detection power, SBS96, NNLS, bootstrap and TCR functions |
| `data/` | Teaching datasets using PAC01–PAC08 identifiers |
| `preparacion/01_preparar_datos.R` | Instructor extraction script requiring authorised private source data |
| `soluciones/` | Executed HTML walkthrough |
| `figuras/` | Figures regenerated with English labels |

## Data provenance and permitted use

These are real PRADA trial cohort data from the Institute of Cancer Research, provided for teaching use only. Do not redistribute the data or upload them to public repositories. The GNU GPL v3 licence supplied by the original repository applies to the code; it does not establish permission to redistribute clinical data.

- Cohort: eight patients with a verified germline normal (Somalier), diagnostic biopsies (D) and mastectomy specimens after preoperative chemotherapy and radiotherapy (M). WES uses GRCh38.
- Variants: high-confidence nextNEOpi calls, Mutect2 PASS confirmed by Strelka or VarScan, annotated with VEP. The most severe consequence in a coding transcript is selected.
- Forced counts: `samtools mpileup -Q20 -q20 -B` on tumour BAMs from D and M at the union of the patient's SNVs.
- Trinucleotide context: `samtools faidx` against GRCh38.
- Copy number and purity: Sequenza maximum-likelihood `confints_CP` estimate, ASCAT3 and pathological tumour area divided by 100.
- Structural variants and fusions: Manta somatic PASS calls and Arriba RNA fusions.
- Expression: RSEM TPM for 52 genes. Paired D/M RNA is available for six of eight patients.
- TCRβ: productive Decombinator/AIRR clonotypes from TRBRERAD data.
- Signatures: COSMIC SBS v3.4 GRCh38.

The original anonymisation replaced patient IDs with PAC01–PAC08 and removed laboratory and sequencing-provider IDs, private paths, age and survival. The translated preparation script reads the private mapping from `PRADA_ID_MAP` and the source directory from `PRADA_ROOT`; keep those inputs outside the teaching repository.

## Original identifiers retained for reproducibility

File names, R function names, variable names and table column names are retained so existing data and callers continue to work. Teaching prose, code comments, plot labels, VCF metadata descriptions and the Spanish treatment value have been translated.

Common columns: `paciente` = patient, `momento` = time point, `muestra` = sample, `subtipo` = subtype, `respuesta` = response, `pureza_patologia` = pathological purity, `gen` = gene, `consecuencia` = consequence, `impacto` = impact, `conteo` = count, `inicio` = start, `fin` = end, `CN_mayor` = major copy number, `CN_menor` = minor copy number.

## Known limitations

- M samples have approximately 0–5% purity. Many M calls are low-VAF C>T FFPE artefacts.
- ASCAT purity is unreliable in M, and ASCAT failed in PAC05D.
- MSI was not assessed.
- TCR repertoires are shallow (43–10,576 molecules), with little observed T0/T3 clonotype overlap.
- Clinical statements are translated from the original teaching session. They require contextual interpretation and are not individual treatment recommendations.

## Attribution

Source: https://github.com/u-genoma/BioinfinvRepro/tree/master/Unidad3/Sesion2

Source commit: `190b90101738374e1c5952b005ac4fc14714f28b`.

Original author: Luis Zapata Ortiz. English translation and private-input parameterisation prepared for MMCE2027 on 8 December 2026. The original source is unchanged.
