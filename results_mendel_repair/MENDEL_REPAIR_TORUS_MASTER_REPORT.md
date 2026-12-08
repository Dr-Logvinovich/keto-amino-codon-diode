# Mendel–Repair Torus Master Report (v1.2.0)

> `2026-12-08T10:44:50Z` · `Zero-RNG = true` · `Zero-NMF = true` · `p = 0` · Algebraic Proofs: **22/22 PASS** · Full Human T2T Exome: **20,201 genes** · Script SHA-256: `3083f31107870270`.

## 1. Track M0 — Exact Genetic-Code Laws (Zero-Parameter Algebra)
- **Pos-2 Hydropathy Linear Law (Thm M1):** Across all 176 Pos-2 missense transitions, $(\Delta SW, \Delta RY, \Delta KM)$ explains **$R^2 = 83.04\%$** of Kyte–Doolittle shifts ($93.53\%$ strand-odd Walsh–Hadamard dipole).
- **Keto–Amino Structural Dichotomy (Thm M2):** Double-keto codons $\{G,T\}^2$ encode `CFGLVW` (100% of Cys, Trp, Gly; 7/7 codons), whereas double-amino codons $\{A,C\}^2$ encode `HKNPQT` (0% Cys/Trp/Gly).
- **Unique Safe Harbor Theorem (Thm M3):** **`A>G`** ($+1, 0, +1$) is the unique substitution (`1/12`) with `0` stop-gains, `0` core-breaks (`0:6`), `0` proline-gains (`0:0`), and `0` `Gly->Asp/Glu`. Its mirror **`T>C`** ($+1, 0, -1$) has `0` stop-gains but `14:0` core-breaks, `8:0` proline-gains, and `Pos-2 dKD = -4.11`.
- **16 Dark Self-Complementary Channels (Thm M5 / O0B):** `ACT>G, ATT>A, CCG>G, CTG>A, GCC>G, GTC>A, TCA>G, TTA>A` (+ 8 purine mirrors).

## 2. Tracks M1 & M2 — Full NCBI ClinVar (5,234 Disease Genes, 150,367 Pathogenic vs 865,707 Benign SNVs)
- **Chiral ABE Bystander Law (`T>C` vs `A>G` Pure Missense):** ALL ClinVar `47.5%` vs `20.9%` (**OR = 3.422, $z = 61.4$, $p = 0.00e+00$**); **Gold 2-Star+ expert/multi-submitter only**: `54.4%` vs `27.6%` (**OR = 3.121, $p = 3.80e-213$**); **Pos-2**: OR = `2.245` ($p = 4.87e-210$).
- **Within-Gene Paired Control (Zero Gene-Composition Bias):** Across `452` genes with $\ge 5$ `T>C` and $\ge 5$ `A>G` missense SNVs, `T>C > A>G` inside the exact same gene in **`391/452` (`86.5%`)** genes (median $\Delta = +0.171$, Wilcoxon $p = 8.56e-58$, Sign $p = 5.30e-60$).
- **Strict Red-Team Control (`Mis_NoCol_NoGlyAny`, stripping ALL stops, ALL `COL*`, ALL `Gly`, $n=60,384/134,974$):** Pos-2 `dKM` flips from **`+0.0992` (Ben)** to **`-0.0759` (Path)** ($p = 5.98e-161$); `dKD = -0.006` vs `+0.633`.
- **Silent Killers (`Path_Syn` $n=837$ vs `Ben_Syn` $n=718,138$):** `dKM = -0.3286` vs `+0.1092` ($p = 6.04e-42$); `G>A/C>T = 449/144` (`3.12x`, $p = 1.15e-73$); `70.8%` ABE-reversible (`53.6%` Sense-Safe).
- **Mendelian 1-Bit Proton Law:** LoF (20) vs Collagen/ECM (10): All-SNV **AUC = 0.9950** ($p = 1.33e-07$); Missense-ONLY **AUC = 0.9350** ($p = 2.44e-05$).

## 3. Track M3 — 6 Live Human Cell Functional Assays (MaveDB)
- **Stouffer Meta-Analysis (3 Strictly Independent Globular Genes: `MSH2`, `PTEN`, `TP53_null_Nut`):** `T>C > A>G` **$Z = +7.83$ ($p = 4.75e-15$)**; Pos-2 `dKM` Dead < Alive **$Z = -7.30$ ($p = 2.84e-13$)**.

## 4. Track M4 — 173 Live Human iPSC DNA-Repair KOs (Zou 2021, Full 20,201-Gene Human T2T Exome)
- **Lynch Syndrome Penetrance Shield (`PMS2` vs `MLH1/MSH2/MSH6`):** Purified `PMS2` signature yields **`16.80` stops/1000** vs `36.38` (`MLH1`, **`2.17x`** code shield). Clone-level `TableS3` ($n=4$ vs $15$): `26.27` vs `40.47` (**AUC = 1.0000**, exact DP $p = 5.16e-04$). Per-division `TableS4` ($n=2$ vs $8$): **`2.33x`** (`1.51x` rate $\times$ `1.54x` code, AUC = `1.0000`, exact DP $p = 4.44e-02$). Full `TableS2` all-clone per-doubling ($n=4$ vs $15$): **`1.80x`** (AUC = `0.7833`, exact DP $p = 1.00e-01$).
- **Live 16-Dark-Channel Detection:** `RNF168 + EXO1` ($n=7$) vs all other 166 iPSC clones: **AUC = 0.9966 ($p = 8.94e-06$)** (`6.97%` vs `2.62%`).

## 5. Track M5 — 86 COSMIC v3.4 Signatures & Full 5,234-Gene Chiral ABE Safety Atlas
- **COSMIC v3.4 3-Bit Stop-Gain Law:** $R^2 = 51.63\%$ ($r(\Delta SW, \mathrm{Stops}) = -0.4488$); lowest stops = `SBS17b/26/21`; peak Dark-16 = `SBS34/90/13/22a/b`.
- **COSMIC dMMR Lynch Bridge:** Classic dMMR `SBS6/15/44` (`39.90` stops/1k) vs `PMS2`-linked `SBS26` (`5.56` stops/1k) gives **`7.18x`** 1-hit shield and **`51.6x`** 2-hit Knudson quadratic shield.
- **4-Tier Chiral ABE Safety Hierarchy (`193,645` Coding+Splice Path SNVs):** Splice `99.84%` (`610.5x`) > Syn `75.72%` > Mis `63.66%` > Stop `25.14%` | Total `79,790` (`51.36%` Sense-Safe).
- **Chiral ABE Atlas (`clinvar_chiral_abe_safety_atlas.csv`):** `43.3%` of all `150,367` pathogenic ClinVar SNVs are ABE-reversible: **`17.5%` Sense-Safe (`G>A -> A>G`)** vs **`25.8%` Template-Risk (`C>T -> T>C`)**.

## 6. Anti-Overclaim Firewall (8 Explicit Boundary Controls)
1. **ClinVar Missense `dSW` Inversion:** `Path_All` melts more than `Ben_All` (`79.7%` vs `68.5%`, driven by stops), whereas `Path_Mis` melts *less* than `Ben_Mis` (`62.2%` vs `67.0%`) because transversions (`dSW=0/+1`) are biochemically harsher than transitions.
2. **BRCA1 RING Negative Control:** `BRCA1_E3` (`n=1,222` 1-nt missense) shows no `T>C > A>G` gap (`AUC = 0.495`, $p = 0.91$) because RING-domain lethality is dominated by zinc-coordinating Cys/His motifs rather than generic hydrophobic-core/proline rules.
3. **Lynch Paradox Scope:** Clinical Lynch penetrance also depends on indel rates (`69.0` vs `115.7/div`) and `MLH1/PMS2` heterodimer stability; the genetic-code `T>C/A>G` shield is an exact *multiplicative* factor, not the sole cause.
4. **Non-Orthogonal Pyrimidine-Folded Basis:** $M_{12}^T M_{12} = 8I_3$ holds on strand-oriented coding sequences; pyrimidine-folded 96-channel COSMIC tables lose strand orientation ($M_6^T M_6$ has `-2` off-diagonal between `dSW` and `dKM`).
5. **Mendelian 1-Bit `dKM` Scope on GoF/Channels:** `dKM` separates LoF from Collagen/ECM even on missense-only (`AUC = 0.935`), whereas LoF vs GoF/Channels (`AUC = 0.800` all-SNV) relies primarily on stop-codon fraction.
6. **ABE Bystander & 1:1 `ATG` Boundary:** All ABE safety rankings are *in silico* genetic-code calculations; both strands still carry an exact `1:1` initiator `ATG` start-loss risk (`ATG->GTG/ACG`) if an initiation codon lies in the editing window.
7. **Synonymous `A>G` Splice-Donor Boundary:** Within rare synonymous pathogens (`n=837`), `A>G` is enriched `5.38x` over `T>C` ($p = 2.70e-10$, abs `0.079%` vs `0.014%`) via cryptic `AT->GT` splice donors.
8. **Dark-16 Conditional-on-TV Scope & C-Terminal `TAA` Immunity:** In Zou `RNF168/EXO1`, Dark-16 (`9.05%/8.02%`) reflects a flat transversion spectrum (`16.8%/14.6%` of TV vs `12.5%` uniform), whereas COSMIC `SBS34/90/13` show true 3x-5x motif-specific enrichment (`64%/40%/34%` of TV). At native stops, `T>C` disrupts `3/3` stops whereas `A>G` leaves `TAA` invariant (`2/3`).

