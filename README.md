# AUROC Cannot See Case Mix

Code and results for the manuscript

> **AUROC Cannot See Case Mix: Attributing Calibration, Coverage, and Selective-Risk Loss When ECG Classifiers Change Hospitals**
> Sandra K S and Kavitha P, Department of Mathematics, School of Physical Sciences, Amrita Vishwa Vidyapeetham, Coimbatore, India.
> Submitted to *IEEE Journal of Biomedical and Health Informatics*.

## Summary

A 12-lead ECG classifier trained on PTB-XL is applied, frozen, to three external hospitals from the PhysioNet/Computing in Cardiology Challenge 2021 (Chapman–Shaoxing, Ningbo, Georgia). The study measures how much calibration, label-conditional conformal coverage, and selective risk degrade, and attributes each loss by Shapley values to four shift factors:

| Factor | Counterfactual used to switch it off |
|---|---|
| **P** – prevalence | importance reweighting to the PTB-XL label distribution |
| **A** – acquisition | label-free per-lead spectral (PSD) equalisation |
| **L** – label definition | aligned SNOMED CT crosswalk instead of naive sinus-rhythm mapping |
| **D** – demographics | reweighting of age-band × sex strata |

The unexplained remainder is reported as a residual. The study also evaluates label-free prior repair (BBSE, EM) and the number of locally labelled ECGs needed to restore coverage.

**Main findings** (primary crosswalk): macro AUROC fell by only 0.038–0.063, whereas selective risk rose from 0.237 to 0.367–0.422 and worst-cell coverage fell from 0.881 to 0.742–0.810. Prevalence and label definition explained 81% and 76% of the selective-risk gap at Chapman–Shaoxing and Ningbo, but 44% at Georgia. Label-free repair worsened calibration; 100–400 labelled local ECGs restored worst-cell coverage to within 0.02 of the 0.90 target.

## Pipeline

- **Data:** PTB-XL v1.0.3 (patient-level split: train 14,955 / val 2,129 / temperature 1,076 / calibration 1,070 / test 2,158); Challenge 2021 v1.0.3 targets (Chapman–Shaoxing 10,210; Ningbo 34,757; Georgia 10,288).
- **Labels:** NORM, STTC, CD. Primary crosswalk treats sinus-family-only records (sinus rhythm, bradycardia, tachycardia, arrhythmia) as NORM; a strict crosswalk is a sensitivity analysis.
- **Preprocessing:** resample to 100 Hz, band-pass 0.5–40 Hz, 10 s, per-record per-lead z-score.
- **Model:** 5-member 1D-ResNet deep ensemble, per-label temperature scaling.
- **Conformal:** Mondrian (label × class) split conformal prediction, α = 0.10; a record is accepted only when all three labels receive singleton sets.
- **Statistics:** 200 bootstrap resamples (patient-clustered on PTB-XL; record-level on targets).

## Repository contents

```
ecg_case_mix_reliability.ipynb   full analysis notebook (download, preprocessing, training, evaluation, figures)
results/
  tables/
    T2_T3_main_metrics.csv                 discrimination, calibration, coverage, selective risk (est, 95% CI)
    T5_baselines.csv                       AURC/AUGRC, single-model and Bonferroni baselines
    T5b_frozen_threshold_baselines.csv     policies frozen on PTB-XL at matched acceptance
    T6_shapley_attribution.csv             three-factor (P, A, L) attribution
    T6b_shapley_attribution_4players.csv   four-factor (P, A, L, D) attribution
    T7_label_free_repair.csv               BBSE / EM prior repair
    T8_label_audit.csv                     labelled-audit simulation (n = 25–800, 50 repetitions)
    T9_sensitivity_strict_mapping.csv      strict-crosswalk sensitivity analysis
    T10_ptbxl_cell_coverage_check.csv      in-distribution per-cell coverage check
    T11_label_diagnostics.csv              sinus-rhythm and rate-only code frequencies
    run_record.json                        configuration, temperatures, quantiles, software versions
    split_manifest.csv                     PTB-XL record-to-partition assignment
  figures/                                 F3–F8 (PDF and PNG)
manuscript_figures/
  fig1_workflow.pdf                        study workflow (Fig. 1)
```

## Reproducing the results

1. Open `ecg_case_mix_reliability.ipynb` in Kaggle or Google Colab with a GPU.
2. Set `SMOKE_TEST = False` in the configuration cell.
3. Run all cells. The notebook downloads PTB-XL and the Challenge 2021 cohorts from PhysioNet, trains the ensemble, and writes every table and figure to `outputs/`.

A full run takes about 5 hours on a single Kaggle GPU. The global seed is 2026; GPU non-determinism can change results in the third decimal place.

## Data

No ECG data are redistributed here. Download them from PhysioNet under their own licences:

- PTB-XL v1.0.3: <https://physionet.org/content/ptb-xl/1.0.3/>
- PhysioNet/Computing in Cardiology Challenge 2021 v1.0.3: <https://physionet.org/content/challenge-2021/1.0.3/>

Please cite the original dataset papers (Wagner et al., *Sci. Data* 2020; Zheng et al., *Sci. Data* 2020; Perez Alday et al., *Physiol. Meas.* 2020; Reyna et al., *CinC* 2021).

## Citation

If you use this code, please cite:

```bibtex
@article{ks2026aurocCaseMix,
  author  = {Sandra K S and Kavitha P},
  title   = {{AUROC} Cannot See Case Mix: Attributing Calibration, Coverage, and Selective-Risk Loss When {ECG} Classifiers Change Hospitals},
  journal = {IEEE Journal of Biomedical and Health Informatics},
  note    = {Under review},
  year    = {2026}
}
```

## License

Code is released under the MIT License (see `LICENSE`). Results tables and figures are released under CC BY 4.0.

## Contact

Sandra K S – sandrakaveesher@gmail.com
Kavitha P – p_kavitha@cb.amrita.edu
