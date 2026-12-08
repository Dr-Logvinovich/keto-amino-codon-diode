# The Keto-Amino Structural Diode of the Genetic Code

**Authors:** Victor Logvinovich (ORCID: 0009-0007-2040-6955), Jean-Claude Perez (ORCID: 0000-0001-6446-2042)

## Overview
Autonomous, zero-free-parameter, zero-random-number-generator (`Zero-RNG`) algebraic and empirical engine proving the **Keto-Amino Structural Diode** of the standard genetic code on the discrete codon torus $T_4^3 \cong (V_4)^3$.

* **Exact Algebra (Track M0):** 20 formal proofs establishing Klein $V_4$ Gram orthogonality ($M_{12}^\top M_{12} = 8I_3$), the 93.53% odd Walsh-Hadamard position-2 hydropathy dipole ($R^2 = 83.04\%$), the Unique Safe Harbor Theorem (`A>G` 1/12 vs. mirror `T>C` structural destruction diode), and 16 self-complementary dark channels.
* **Clinical Genetics (Tracks M1-M2):** Full single-pass audit of **NCBI ClinVar GRCh38** (193,645 coding + canonical splice-site pathogenic SNVs vs. 865,988 benign SNVs across **5,234 human hereditary disease genes**): `T>C` vs. `A>G` missense $\text{OR} = 3.422$ ($p < 10^{-300}$), within-gene paired excess in $391/452$ genes ($86.5\%$, $p = 8.56 \times 10^{-58}$), and $99.84\%$ sense-safe ABE reversibility at canonical splice sites.
* **Live Human Cells (Track M3):** Wet-lab verification across 6 **MaveDB** deep mutational scanning assays (*MSH2*, *PTEN*, *TP53* x3, and *BRCA1* RING negative control; Stouffer $Z = +7.83$, $p = 4.75 \times 10^{-15}$).
* **DNA-Repair Knockouts (Track M4):** 173 live human iPSC CRISPR knockouts (Zou et al., *Nature Cancer* 2021) projected onto the full 20,201-gene **Human T2T-CHM13v2.0** exome, resolving the *PMS2* Lynch syndrome penetrance shield ($\text{AUC} = 1.000$) and detecting the 16 dark channels in *RNF168*/*EXO1* ($\text{AUC} = 0.9966$).
* **Cancer Signatures & Therapeutic Atlas (Track M5):** All 86 **COSMIC v3.4** signatures ($R^2 = 51.63\%$) and the complete 5,234-gene Chiral ABE Bystander Safety Atlas (`results_mendel_repair/clinvar_chiral_abe_safety_atlas.csv`).

## Quick Clean-Start Reproduction

    pip install numpy matplotlib
    python3 mendel_repair_torus.py

On a clean start, the script autonomously downloads all official public datasets from NCBI RefSeq (T2T-CHM13v2.0), NCBI ClinVar, MaveDB, EuropePMC (`PMC7611045`), and COSMIC v3.4, verifies all 20 algebraic theorems, exports the 5,234-gene CSV safety atlas, renders all four 300-DPI figures, and writes a SHA-256 verification receipt in ~3.5 minutes.
