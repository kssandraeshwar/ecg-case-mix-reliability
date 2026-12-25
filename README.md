# AUROC Cannot See Prevalence

Code and results for the manuscript

> **AUROC Cannot See Prevalence: Attributing Calibration, Coverage, and Selective-Risk Loss When ECG Classifiers Change Hospitals**
> Sandra K S and Kavitha P, Department of Mathematics, School of Physical Sciences, Amrita Vishwa Vidyapeetham, Coimbatore, India.
> Submitted to *IEEE Journal of Biomedical and Health Informatics*.

## Summary

A 12-lead ECG classifier trained on PTB-XL is applied, frozen, to three external hospitals from the PhysioNet/Computing in Cardiology Challenge 2021 (Chapman–Shaoxing, Ningbo, Georgia). The study measures how much calibration, label-conditional conformal coverage, and selective risk degrade, and attributes each loss by Shapley values to four shift factors. Label **prevalence** p(y) is kept separate from **case mix** (demographics and the within-class waveform distribution p(x|y)).

| Factor | Counterfactual used to switch it off |
|---|---|
| **P** – prevalence | importance reweighting to the PTB-XL label distribution (per label, and over the 8 joint NORM/STTC/CD patterns) |
| **A** – acquisition | label-free spectral equalisation: amplitude gain √(PSD_PTB-XL / PSD_hospital) on the 501 Fourier coefficients of each lead, clipped to [0.25, 4] |
| **L** – label definition | aligned SNOMED CT crosswalk instead of naive sinus-rhythm mapping |
| **D** – demographics | reweighting of age-band × sex strata |

The unexplained remainder (the within-class, waveform-morphology part of case mix) is reported as a residual. All 16 coalition values of the game are reported. The study also evaluates label-free prior repair (BBSE, EM), the number of locally labelled ECGs needed to restore coverage, and local recalibration of the accept/defer cut-offs.

**Main findings** (primary crosswalk, final run of 25 December 2026):

- Macro AUROC fell by only 0.035–0.062, whereas selective risk rose from 0.237 to 0.355–0.420 (+50–77%) and worst-cell coverage fell from 0.891 to 0.746–0.824.
- Prevalence and label definition, which interacted strongly, explained 86% and 81% of the selective-risk gap at Chapman–Shaoxing and Ningbo, but 50% at Georgia, where the residual explained 54%. Demographics and acquisition contributed almost nothing.
- In a three-factor game, prevalence received exactly zero share of the AUROC and worst-cell coverage change.
- Spectral gains stayed between 0.52 and 1.61 inside the pass-band; the acquisition share was unchanged under every clip setting.
- Label-free repair worsened calibration. Re-estimating thresholds from 50–100 labelled local ECGs restored worst-cell coverage to within 0.02 of the 0.90 target; with 400 labels, the error among accepted predictions fell for every label at the cost of more deferrals.

## Pipeline

- **Data:** PTB-XL v1.0.3 (patient-level split: train 14,955 / val 2,129 / temperature 1,076 / calibration 1,070 / test 2,158); Challenge 2021 v1.0.3 targets (Chapman–Shaoxing 10,236; Ningbo 34,868; Georgia 10,333; total 55,437).
- **Labels:** NORM, STTC, CD. Primary crosswalk treats sinus-family-only records (sinus rhythm, bradycardia, tachycardia, arrhythmia) as NORM; a strict crosswalk is a sensitivity analysis.
- **Preprocessing:** resample to 100 Hz, zero-phase band-pass 0.5–40 Hz, 10 s, per-record per-lead z-score.
- **Model:** 5-member 1D-ResNet deep ensemble, per-label temperature scaling.
- **Conformal:** Mondrian (label × class) split conformal prediction, α = 0.10; a record is accepted only when all three labels receive singleton sets.
- **Statistics:** 200 bootstrap resamples (patient-clustered on PTB-XL; record-level on targets).

## Repository contents

```
ecg_final_extended.ipynb        full analysis notebook (download, preprocessing, training,
                                evaluation, attribution, extension analyses, figures)
fig1_workflow_ieeejbhi.pdf      study workflow (Fig. 1)
results/
  T2_T3_main_metrics.csv                         discrimination, calibration, coverage, selective risk (est, 95% CI)
  T5_baselines.csv                               AURC/AUGRC, single-model and Bonferroni baselines
  T5b_frozen_threshold_baselines.csv             policies frozen on PTB-XL at matched acceptance
  T6_shapley_attribution.csv                     three-factor (P, A, L) attribution
  T6b_shapley_attribution_4players.csv           four-factor (P, A, L, D) attribution
  T7_label_free_repair.csv                       BBSE / EM prior repair
  T8_label_audit.csv                             labelled-audit simulation (n = 25–800, 50 repetitions)
  T9_sensitivity_strict_mapping.csv              strict-crosswalk sensitivity analysis
  T10_ptbxl_cell_coverage_check.csv              in-distribution per-cell coverage check
  T11_label_diagnostics.csv                      sinus-rhythm and rate-only code frequencies
  T12_label_patterns_and_prevalence_weights.csv  8 joint label patterns, shares, prevalence weights
  T13_coalition_values_4players.csv              all 16 coalition values Gap(S) with 95% CIs
  T14_importance_weight_diagnostics.csv          effective sample size, max weight, zero-weight share
  T15_spectral_gain_per_lead.csv                 spectral gains H(f) per lead and clipped coefficients
  T16_clipping_sensitivity.csv                   attribution under clip limits [0.5,2], [0.25,4], [0.1,10], none
  T17_local_recalibration_cutoffs_and_accepted_risk.csv  local cut-offs and accepted-prediction error (n = 400)
  T18_class_split_coverage.csv                   coverage of present vs absent records
  run_record.json                                configuration, temperatures, quantiles, software versions
  split_manifest.csv                             PTB-XL record-to-partition assignment
  figures/                                       F3–F16 (PDF and PNG)
```

## Reproducing the results

1. Open `ecg_final_extended.ipynb` in Kaggle or Google Colab with a GPU.
2. Set `SMOKE_TEST = False` in the configuration cell (`True` runs the whole pipeline on synthetic data in a few minutes, as a check).
3. Run all cells. The notebook downloads PTB-XL and the Challenge 2021 cohorts from PhysioNet, trains the ensemble, and writes every table and figure to `outputs/`.

A full run takes about 5 hours on a single Kaggle GPU. The global seed is 2026; GPU non-determinism and the set of records that download successfully can change results slightly between runs. The files in `results/` are from the run reported in the paper.

## Data

No ECG data are redistributed here. Download them from PhysioNet under their own licences:

- PTB-XL v1.0.3: <https://physionet.org/content/ptb-xl/1.0.3/>
- PhysioNet/Computing in Cardiology Challenge 2021 v1.0.3: <https://physionet.org/content/challenge-2021/1.0.3/>

Please cite the original dataset papers (Wagner et al., *Sci. Data* 2020; Zheng et al., *Sci. Data* 2020; Perez Alday et al., *Physiol. Meas.* 2020; Reyna et al., *CinC* 2021).

## Citation

If you use this code, please cite:

```bibtex
@article{ks2026aurocPrevalence,
  author  = {Sandra K S and Kavitha P},
  title   = {{AUROC} Cannot See Prevalence: Attributing Calibration, Coverage, and Selective-Risk Loss When {ECG} Classifiers Change Hospitals},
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
