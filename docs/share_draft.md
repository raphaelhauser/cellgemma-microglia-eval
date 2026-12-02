Google DeepMind recently released `google/cellgemma-e4b`, an open Gemma 4 E4B model fine-tuned to predict cellular transcriptional responses to drugs, cytokines, and CRISPR perturbations.

Because CellGemma was trained mainly on cancer lines (`tahoe`), PBMCs (`parse`), and K562 (`k562`), I wanted to test an out-of-distribution neuro-longevity question in full native `bfloat16`: can it zero-shot identify interventions that rejuvenate aged and inflammatory primary human microglia, and where does it break?

**Setup:**
- **Real human cohorts:** Pseudobulks from `16,099` live human cortical microglia across `17` donors (Olah et al., 2020: inflammatory, DAM/MHC-II, interferon, and homeostatic states) plus an independent chronological aging signature across ages `34` to `102` (Galatro et al., 2017, `GSE99074`, `n=38`).
- **43 perturbations (`298` prompts on NVIDIA L4 via `vLLM`):** `26` small molecules (PubChem SMILES + RDKit CNS MPO / BBB filtering), `7` cytokines, and `10` CRISPRi knockdowns, plus dose-response, drug-name masking, and unexpressed-gene controls.

**What worked:**
1. CellGemma followed the expected syntax (`98.6%` valid HGNC gene symbols) and recovered the **JAK/STAT interferon axis** at the top: `STAT1_KD` (`+1.69` composite Z, `+4.65` Olah activation reversal) and `Baricitinib` (`+1.41`, `+2.92` Olah) ranked #1 and #2 overall.
2. Known anti-inflammatory positive controls (`Minocycline` `+0.84`, `Dexamethasone` `+0.64`, `MCC950` `+0.38`) beat pro-inflammatory triggers (`IFNA2` `-3.43`, `IFNG` `-1.89`, `IL1B` `-1.78`, `TNF` `-1.06`) and essential microglial survival loss (`CSF1R_KD` `-3.14`).
3. On unperturbed homeostatic microglia, `IFNG` shifted the interferon module by `+0.53` while suppressing homeostatic identity (`-0.16`).

**Five failure modes that matter before trusting zero-shot virtual screens:**
1. **Null-control hallucination:** Inert `DMSO` (`758.7` DEGs, `Z = -1.42`), `Sucrose` (`913.5` DEGs, `Z = -2.52`), and knocking down microglia-unexpressed `OR1A1` (`0` reads, `709.0` DEGs, `Z = -1.27`) still emitted massive DEG lists.
2. **Lineage leakage & homeostatic blindspot:** `10.6%` of predicted DEGs had zero expression in the target microglia state (such as T-cell `TCF7`/`LCK` under `Panobinostat` or B-cell `CD79B` under `Vorinostat`), and `34.9%` of runs missed all `15` canonical microglial homeostatic genes (`P2RY12`, `TMEM119`, `CX3CR1`, `SALL1`).
3. **Acute activation vs. chronological aging split:** Scores reversing acute/AD activation correlated negatively with reversing chronological aging (`Spearman r = -0.34, p = 0.026`).
4. **Drug-name shortcut over SMILES:** Replacing `Drug name:` with `Unknown_Compound` while keeping identical SMILES dropped signed DEG Jaccard overlap to `0.03` (`Rapamycin`) and `0.07` (`MCC950`, flipping its Z from `+0.18` to `-2.89`), and dose responses (`0.05` to `5.0 uM`) were non-monotonic.
5. **Sampling noise & BBB mismatch:** At the recommended `temperature=0.7`, identical prompts shared only `0.124` signed DEG Jaccard across replicates (Z-score SD `1.72`), and the top four small molecules (`Baricitinib`, `Navitoclax`, `Minocycline`, `Fisetin`) all failed passive BBB permeability rules.

**Phase 2 follow-up (`72` extra prompts, greedy/consensus decoding + wet-lab RNA-seq benchmark):**
- **Vehicle calibration:** Subtracting genes predicted under state-matched inert controls (`DMSO` / `OR1A1_KD`) removed `23.1%` of predicted DEGs on average, preserved rank order (`Spearman r = 0.87, p = 6.1e-12`), and snapped `Sucrose` from `-5.14` back to `-0.51`.
- **Decoding (`T=0.0` vs. `n=5` consensus):** Greedy (`T=0.0`) stabilized positive hits (`STAT1_KD +5.68`, `Baricitinib +3.17`, `Dexamethasone +2.96`) but still emitted `1,004.7` DEGs on `DMSO`; `n=5` consensus shrunk `DMSO` down to `127` DEGs (`Z = -1.27`) and raised `Baricitinib` to `+5.61`.
- **Wet-lab ground truth (`GSE255658` iPSC-microglia & `GSE301269` HMC3):** Stage 1 strongly matched wet-lab `IFNG` response in human iPSC-microglia (`Z = +27.37`, `83.8%` directional accuracy; `85.3%` greedy) and HMC3 (`Z = +5.05`, `68.2%`), while OOD `CDDO-Im` (`30 nM`, `Z = +1.57`) and `PILRA_KD` (`Z = -0.99`) exposed that Stage 2 continuous LFC reconstruction remains tied to each dataset's global mean-shift baseline (`Spearman ~0.10-0.12` vs `0.10-0.11` mean-shift alone).

**Takeaway:** CellGemma captures real immune-signaling priors (`IFNG` / `STAT1` / JAK inhibition) zero-shot and paired vehicle subtraction removes baseline OOD drift, while brain-native fine-tuning + a brain `ExpressionDecoder` are needed to generalize to OOD genetic knockouts and small molecules.

Code, prompts, and diagnostics: https://github.com/raphaelhauser/cellgemma-microglia-eval
