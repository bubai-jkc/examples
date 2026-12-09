# Code for "Foreground prevalence shapes IoU in plant disease segmentation"

These notebooks produced every number, table and figure in the paper. They were run in Google Colab
(NVIDIA L4 or T4 GPU; PyTorch 2.14) and are numbered in run order. Outputs are kept, so each result can
be read without re-running anything.

**Data.** PlantSeg is available from its authors. The notebooks expect the archive at
`/content/drive/MyDrive/plantseg.zip` and write all results under `/content/drive/MyDrive`. The result
files they read back (per-image threshold sweeps in the .npz files, the JSON summaries and the per-run
`stage2/<run>/summary.json` files) are attached to the release of this repository. Model weights are not
included.

| Notebook | What it does | Paper |
|---|---|---|
| 01_dataset_audit_and_first_models | Dataset audit, official splits, strata cut-points and the 537-image labelled subset; source-URL and perceptual-hash duplicate screens and the clean_val / clean_test lists; 384 px cache; first supervised script (also trains the full-label reference, 50,000 steps), seed-42 UniMatch and Mean Teacher models; re-scoring on the full and decontaminated test split | Sections 2.1, 2.2, 3.3 |
| 02_supervised_cache_and_first_runs | 768 px cache; first runs of the supervised arms, including the single-seed crop arms | Table 2 |
| 03_validation_prevalence_and_thresholds | False-positive distance profile, per-stratum precision-recall curves, check of the relation, generalisation gap, per-image probability histograms, split-half and density threshold policies on validation | Sections 3.1, 3.4 |
| 04_supervised_replicates_and_determinism | Matched-build (-b2) replicates, plateau estimator, replicate noise, bit-reproducibility tests on one GPU and across GPU types | Section 2.6, Table 2 |
| 05_supervised_seed_sweep_and_table | Seeds 43 and 44 for the supervised arms; Stage 2 summary table | Table 2 |
| 06_checks_before_the_test_pass | Read-only checks before the single clean_test pass: the clean_test list (1,242 images) against every stored count; masks of the 59 clean_test images outside the polygon list, checked against the metadata; audit of which stored files pair the arms within seed | Sections 2.1, 2.2, 2.6 |
| 07_final_supervised_runs_and_test_scoring | Remaining seeds; clean_test cache; the single clean_test inference pass storing 1,000-bin per-image curves (stage5_test.npz); paired test comparison | Sections 2.5, 3.2 |
| 08_test_tables_and_density_thresholds | Test tables; validation per-stratum profile; declared rule for the Figure 4 panels; oracle and deployable density thresholding on clean_test | Section 3.4, Table 4 |
| 09_semi_supervised_runs_and_scoring | Cache for these runs; supervised and UniMatch-based runs at seeds 42-44 (25,000 steps each); matched-recall scoring; full-label reference | Section 3.3, Table 3 |
| 10_final_analyses_and_figures | Supervised effects under the matched-build rule, overall and by stratum; two-channel decomposition; replicate conventions; information ladder and shuffle controls; selection and screening of the Figure 4 panels; Figures 1-5; uniform-reduction numbers | Sections 3.1, 3.2, 3.4, 3.5, Tables 2 and 4, Figures 1-5 |

**Notes**

- Training cells have their settings at the top (`INPUT_MODE`, `FG_LOSS`, `JITTER`, `TRAIN_SEED`).
  Notebooks 02, 04, 05 and 07 contain the same training cell several times with different settings; the
  output under each copy is the log of that run.
- Run names: S-384 (baseline), S-384-bal (image-balanced), S-384-cb (class-balanced), S-768c (768 px
  crops), S-768c-cb, S-768c-jit (crop-size jitter), S-768up (768 px image downsampled to 384 px and back).
  The suffix -b2 marks the matched software build.
- The labelled subset is fixed (`LABEL_SEED = 42`); training seeds are 42, 43 and 44.
- The last cell of notebook 10 was added for this release. It recomputes the uniform-reduction numbers in
  Section 3.1 from Table 1 and the per-stratum gains printed above it (plain arithmetic, no Drive access).
- Not included: exploratory notebooks for a pseudo-labelling method that was not pursued, licence checks
  for figure images, and Drive housekeeping cells.
