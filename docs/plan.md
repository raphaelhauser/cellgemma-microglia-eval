# Experiment Plan: Zero-Shot Human Microglia Rejuvenation Screen & Failure-Mode Audit with `google/cellgemma-e4b`

## 1. Biological Question
Can Google DeepMind's newly released `google/cellgemma-e4b` (Gemma 4 E4B fine-tuned on cancer, PBMC, and CRISPR perturbation screens, with no primary CNS microglia perturbation fine-tuning) zero-shot prioritize small-molecule, cytokine, and genetic interventions that reverse human microglial aging and inflammatory activation, and where do its predictions fail under mechanistic, pharmacological, and statistical scrutiny?

## 2. Public Cohorts & Target States
1. **Olah et al. (2020, *Nature Communications*)** via CZ CELLxGENE Discover (`Live Human Microglia Single-cell RNA-seq`, 16,245 live human cortical cells across 17 donors):
   - Construct three distinct aged/activated target pseudobulks (`Inflammatory_Microglia`, `DAM_MHCII_Microglia`, `Interferon_Microglia`) plus a `Homeostatic_Microglia` reference pseudobulk, formatted per CellGemma's preprocessing (sum raw counts, subset protein-coding genes, library-size normalize, `log1p`, uppercase HGNC symbols).
   - Derive an empirical **Olah Microglial Activation Signature** (activated vs. homeostatic differential expression, top 150 up / 150 down).
2. **Galatro et al. (2017, `GSE99074`)**:
   - Purified human cortical microglia across the cognitively intact adult lifespan (ages 34 to 102).
   - Derive an independent **Galatro Chronological Aging Signature** (Spearman correlation with age and Old >= 75 yr vs. Young <= 60 yr contrast, top 150 up / 150 down).
3. **Six Biological Gene Modules**:
   - `Homeostatic` (`P2RY12`, `TMEM119`, `CX3CR1`, `SALL1`, `CSF1R`, etc.)
   - `Inflammaging` (`IL1B`, `TNF`, `CCL3`, `CCL4`, `NFKBIA`, etc.)
   - `DAM_MHCII` (`APOE`, `TREM2`, `SPP1`, `GPNMB`, `CD74`, `HLA-DRA`, etc.)
   - `Interferon` (`IFI44L`, `ISG15`, `IFIT3`, `MX1`, `STAT1`, etc.)
   - `Senescence_SASP` (`CDKN1A`, `CDKN2A`, `MMP9`, `SERPINE1`, `CCL2`, etc.)
   - `Cancer_CellCycle` (`MKI67`, `TOP2A`, `CDK1`, `BIRC5`, etc. to audit oncology training leakage)

## 3. Perturbation Panel (43 Perturbations Across 3 Modalities)
- **26 Small Molecules** (`tahoe` context, `1.0 uM`): mTOR/autophagy longevity drugs (`Rapamycin`, `Everolimus`, `Torin 1`, `Spermidine`), senolytics (`Dasatinib`, `Quercetin`, `Fisetin`, `Navitoclax`), neuro-anti-inflammatory/microglial modulators (`Dexamethasone`, `Minocycline`, `Pioglitazone`, `Baricitinib`, `Ruxolitinib`, `Pexidartinib`, `MCC950`, `Dimethyl fumarate`), epigenetic/kinase longevity candidates (`Vorinostat`, `Panobinostat`, `Trametinib`, `Metformin`), systemic/weak controls (`Canagliflozin`, `Ibuprofen`), and inert/pro-aging negative controls (`DMSO`, `Sucrose`, `Doxorubicin`, `Phorbol 12-myristate 13-acetate`). All SMILES fetched from PubChem and scored in RDKit for Pfizer CNS MPO / BBB permeability.
- **7 Cytokines** (`parse` context, `kg_sentences.json` format): homeostatic positive controls (`TGFB1`, `IL10`, `IL4`) and pro-inflammatory negative controls (`IFNG`, `TNF`, `IL1B`, `IFNA2`).
- **10 CRISPRi Knockdowns** (`k562` context, `kg_sentences.json` format): candidate rejuvenation targets (`NFKB1`, `STAT1`, `MTOR`, `NLRP3`, `CD33`, `B2M`, `APOE`), homeostatic identity negative controls (`TGFBR1`, `CSF1R`), and an unexpressed negative control (`OR1A1` or equivalent microglia-absent receptor in `kg_sentences.json`).

## 4. Inference & Ablations
- Run `google/cellgemma-e4b` in full native `torch.bfloat16` precision on Colab Pro GPU (L4/A100, >=24 GB VRAM) via `notebooks/run_cellgemma_bf16_colab.ipynb` (with matching CLI support in `scripts/03_run_cellgemma.py --backend transformers`) to avoid quantization artifacts. Verify against the official README smoke test (`Panobinostat` on Tahoe + `MYC` knockdown on K562) before running the screen.
- **Main screen:** 43 perturbations x 3 aged/activated microglia states x 2 replicates (`temperature=0.7`).
- **Ablation 1 (Dose sensitivity):** 4 drugs (`Dexamethasone`, `Rapamycin`, `Panobinostat`, `MCC950`) at `0.05 uM`, `0.5 uM`, `5.0 uM` (2 replicates on `Inflammatory_Microglia`).
- **Ablation 2 (Drug-name shortcut vs. SMILES):** Same 4 drugs with `Drug name: Unknown_Compound` and identical SMILES (2 replicates on `Inflammatory_Microglia`).
- **Ablation 3 (Homeostatic baseline shift):** Key cytokines + `DMSO` + `Doxorubicin` on `Homeostatic_Microglia`.

## 5. Scoring, Literature Check & Failure-Mode Audits
- **Stage 1 Rank-Weighted Reversal Score** ($w(r) = 1/\log_2(r+2)$) against both Olah activation and Galatro aging signatures, with 1,000-permutation null Z-scores preserving predicted `(n_up, n_down)` counts.
- **Stage 2 `ExpressionDecoder` Audit** decomposing predicted continuous LFC into `mean_delta_global` prior vs. CellGemma residual.
- **PubMed Evidence Cross-Check** via NCBI E-utilities for every small molecule.
- **Five Explicit Failure-Mode Audits:**
  1. Vehicle/null hallucination (`DMSO`, `Sucrose`, unexpressed CRISPRi control).
  2. Microglia homeostatic blindspot and oncology/cell-cycle leakage.
  3. Stage 2 `mean_delta_global` prior dominance.
  4. Drug-name shortcut reliance vs. chemical SMILES parsing and dose insensitivity.
  5. Stochastic variance at `temperature=0.7` and efficacy vs. BBB/toxicity tradeoff.
