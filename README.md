# Covariance Alignment for Fingerprint Projection Transfer Across Databases

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25441622.svg)](https://doi.org/10.5281/zenodo.25441622)

Code and results for the paper *Covariance Alignment for Fingerprint Projection Transfer Across Databases*
(Department of Computer Engineering, Islamic University of Gaza).

The study measures how much closed-set identification accuracy a PCA or shrinkage-LDA projection loses when
it is fitted on one fingerprint database and applied to another. It then tests whether correlation alignment (CORAL) in
the reduced space recovers that loss. Five FVC2002/FVC2004 databases (eight transfer directions) are used, plus a
pre-specified replication on three FVC2000 databases. The NIST NBIS minutiae matcher is included as a reference.

**Main result.** Standard CORAL reduces the covariance discrepancy by 97–99 % but produces no statistically
significant improvement in Rank-1 in 16 runs. On the unseen FVC2000 data its pooled effect is −0.64 percentage points
(95 % CI [−0.99, −0.30]). Matching second-order statistics is not sufficient to transfer discriminant fingerprint subspaces
across acquisition databases.

## Contents

```
notebook/fingerprint_projection_transfer.ipynb      complete pipeline and every experiment, with saved outputs
results/                                            per-split and per-probe results (CSV), manifest.json
figures/                                            figures as PNG and PDF
requirements.txt
CITATION.cff
LICENSE
```

The notebook keeps all of its printed outputs, tables and result figures, so it can be read without running it.
The only outputs removed are the preprocessing check grids, because they show FVC fingerprint images.

## Data

The fingerprint databases are **not redistributed** here. They remain subject to the licensing and access conditions
of their distributor, the Biometric System Laboratory (BioLab), University of Bologna:

| Competition | Databases used | Source |
|---|---|---|
| FVC2000 | DB1_A, DB2_A, DB3_A (B sets for checks) | http://bias.csr.unibo.it/fvc2000/ |
| FVC2002 | DB1_A, DB2_A, DB3_A (B sets for settings selection) | http://bias.csr.unibo.it/fvc2002/ |
| FVC2004 | DB1_A, DB2_A (B sets for checks) | http://bias.csr.unibo.it/fvc2004/ |

The public B sets are downloaded automatically (Part 1.1). The A sets come in the archives distributed by BioLab.
`results/manifest.json` records the SHA-256 of the FVC2002 and FVC2004 archives and of each of their image sets (Part 1.3).
You can check a fresh download against it. The FVC2000 data are not included in the manifest; Part 20.2 reports their
image counts.

## Running the notebook (Google Colab)

1. Create the project folder `MyDrive/fp_project/` on Google Drive and put the archives there:
   ```
   fp_project/
     FVC2000.zip
     FVC2002.zip
     FVC2004.zip
     nbis_v5_0_0.zip      (optional; Part 12.1 tries to download it from NIST)
   ```
   The notebook creates `data/`, `cache/`, `results/` and `figures/` inside this folder.
2. Open the notebook in Colab and run Part 0 (settings, Drive, imports). To run on your own computer instead,
   set `USE_DRIVE = False` and point `BASE` to a local folder.
3. Run the parts in order. Feature extraction is cached in `cache/` and results in `results/`. A second run therefore loads
   them instead of recomputing, and finishes in minutes.

On a first run, feature extraction takes a few minutes per database. Building NBIS takes 5–10 minutes. The NBIS evaluation
and the bootstrap analyses (10 000 resamples) are the slowest steps.

### NBIS

NBIS 5.0.0 is NIST software and is not included here. Part 12.1 downloads the source from NIST and builds it
(`setup.sh --without-X11 --64`, then `make` with `-fcommon` for gcc ≥ 10). If the download fails, get `nbis_v5_0_0.zip`
from https://www.nist.gov/services-resources/software/nist-biometric-image-software-nbis and put it in the project folder.

## Frozen settings and pre-specification

All pipeline settings were chosen on the FVC2002 B sets before any A-set result was seen (Part 10). No hyperparameter was
retuned after observing the A-set results:

- FingerCode-style sector Gabor features, 640 dimensions;
- 160 × 160 crop around the core at 500 dpi;
- PCA at 95 % variance and Ledoit–Wolf shrinkage LDA;
- Euclidean nearest neighbour;
- covariance ridge ε = 0.01;
- 3 enrollment and 5 probe impressions per finger, 10 splits, seed 0.

The protocols of the two extension experiments are written in the notebook before their runs:
Part 18.1 (FVC2002 DB3_A) and Part 20.1 (FVC2000). Each recorded-results cell is dated. Table IV of the paper gives the
evidential status (confirmatory, planned, exploratory) of every analysis.

## Where each result in the paper comes from

| Paper | Notebook part |
|---|---|
| Table V — within-database Rank-1 | Part 11 (FVC2002/2004), 18.3 (FVC2002 DB3_A), 20.8 (FVC2000); NBIS column: Part 12, 18.4 |
| Table VI — direct transfer vs local fit | Part 13 (FVC2002), Part 14 (FVC2004), Part 16.2 (data-matched source) |
| Table VII — standard CORAL | Part 15 |
| Table VIII — key contrasts with 95 % CIs | Part 17.1, Part 18.6 |
| Table IX — target-to-source alignment and whitening | Part 13.2 (FVC2002), Part 14 (FVC2004); also in the full tables of Part 17.2 |
| Table X — Holm correction, four families of 80 | Parts 18.7 and 18.8 |
| Table XI — FVC2000 hypotheses H9a–H9f | Part 20.6 (protocol in 20.1) |
| Table XII — covariance discrepancy, d′, margins | Part 17.2 (FVC2002 DB1 ↔ DB2, FVC2004), Part 18.6 (FVC2002 DB3 directions) |
| Table XIII — fixed and broken probes | Part 19.4 |
| Sensitivity (ε, 4 enrollment impressions) | Part 16.1 |
| Fig. 2 | Part 19.3, `figures/fig1_within_database` |
| Fig. 3 | Part 19.3, `figures/fig2_gap_vs_coral` |
| Fig. 4 | Part 19.3, `figures/fig3_alignment_strength` |
| Fig. 5 | Part 19.3, `figures/fig8_discrepancy_vs_gain` |
| Fig. 6 | Part 19.4, `figures/fig9_margin_distribution` |

Fig. 1 of the paper (pipeline diagram) was drawn separately. Part 19.3 also saves the files `fig4_…` to `fig7_…`, which
are not used in the paper.

## Software

The notebook was run on Google Colab with Python 3.13; the exact library versions are in `results/manifest.json` and in
`requirements.txt`.

## Citation

See `CITATION.cff`. If you use this code, please cite the paper.

## License

The code is released under the MIT License (see `LICENSE`). The license does not cover the FVC databases or NBIS.
