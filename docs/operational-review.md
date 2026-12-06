# Operational review — December 6, 2026

Scheduled updates are healthy. All three models scored every day in the four retained weeks, November 2–29. The LSTM needs closer performance review, but the available results do not yet justify replacing a production model.

This review replaces the [November 9 assessment](reviews/2026-11-09.md). It describes the artifacts available on December 6, not a continuous drift-monitoring service.

## Deployment and freshness

The latest five GitHub Actions runs passed. The [latest run](https://github.com/sejennings/air_quality_tracker/actions/runs/42939336075), created November 10 at 8:29 p.m. Eastern for commit `37a58fe39013fba1e021dda7ba98d526452c8419`, passed its test, Terraform, and deployment jobs.

The latest weekly execution, `air-quality-weekly-8zhlq`, completed November 30 at 8:01 a.m. Eastern. The preceding three weekly executions also succeeded. The latest cleanup, `air-quality-cleanup-c5qjl`, completed December 6 at 5:00 a.m. Both Scheduler jobs are enabled: scoring Monday at 8:00 a.m. and cleanup daily at 5:00 a.m., America/New_York.

The newest score period is November 23–29. That is expected on Sunday, December 6: observations for November 30–December 6 are due in the December 7 scheduled run. No scoring rerun is needed for freshness today.

All four retained weekly reports show complete coverage, with no missing daily inputs and seven scores per model. The score files independently contain 28 distinct dates per model. Historical score exports are absent from the current retained snapshot; operational artifacts expire after 30 days. Their expiry does not remove model bundles or training metadata.

## Active models

| Model | Active run |
| --- | --- |
| Dense | `20261005T225047Z-b9711751` |
| LSTM | `20261031T010143Z-2f6dad5e` |
| CNN | `20261031T010055Z-d4687d2b` |

The active pointers and versions in the weekly reports agree. None has changed since November 9. Bundle creation dates do not describe training-data freshness: these models were trained on 2021–2023 observations.

## Performance: November 2–29

Metrics below were recomputed from observed and reconstructed concentrations in the retained live Parquet files. Each model covers the same 28 dates. MAE is mean absolute error, RMSE is root mean squared error, and bias is mean reconstructed minus observed concentration. Positive bias means over-reconstruction. Aggregate RMSE is calculated from all daily squared errors, not averaged from weekly RMSEs.

| Model | Days | PM2.5 MAE | PM2.5 RMSE | PM2.5 bias | Ozone MAE | Ozone RMSE | Ozone bias | Flags |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Dense | 28 | 1.302 | 1.481 | +0.228 | 3.167 | 3.796 | -1.440 | 0 |
| LSTM | 28 | 2.438 | 3.110 | +0.038 | 5.614 | 6.826 | +2.193 | 0 |
| CNN | 28 | 0.495 | 0.628 | +0.264 | 1.007 | 1.239 | +0.407 | 0 |

PM2.5 values are in ug/m3 and ozone values are in ppb. These are reconstruction metrics, not forecast errors or event-detection accuracy. CNN reconstruction metrics refer to the end day; CNN flags refer to the entire 28-day window. Adjacent windows overlap, so these results are not 28 independent window experiments.

### Weekly MAE

| Week starting | Model | Days | PM2.5 MAE | Ozone MAE | Flags |
| --- | --- | ---: | ---: | ---: | ---: |
| November 2 | Dense | 7 | 1.334 | 3.686 | 0 |
| November 9 | Dense | 7 | 1.399 | 3.724 | 0 |
| November 16 | Dense | 7 | 1.014 | 2.404 | 0 |
| November 23 | Dense | 7 | 1.462 | 2.854 | 0 |
| November 2 | LSTM | 7 | 0.873 | 3.781 | 0 |
| November 9 | LSTM | 7 | 4.642 | 7.230 | 0 |
| November 16 | LSTM | 7 | 1.385 | 6.556 | 0 |
| November 23 | LSTM | 7 | 2.851 | 4.888 | 0 |
| November 2 | CNN | 7 | 0.340 | 0.569 | 0 |
| November 9 | CNN | 7 | 0.609 | 0.667 | 0 |
| November 16 | CNN | 7 | 0.413 | 1.555 | 0 |
| November 23 | CNN | 7 | 0.618 | 1.236 | 0 |

The [metric snapshot](performance-metrics.csv) includes weekly MAE, RMSE, bias, flags, sample counts, and model versions at six decimal places.

No observed daily concentrations met the dashboard's default comparison limits of PM2.5 >=35.5 ug/m3 or ozone >=71 ppb. The CNN's observed window maxima also had no exceedances. With no reference positives and no flags, precision and recall are undefined. A nominal 100% agreement on this negative-only period would not establish detection quality. Verified event labels remain unavailable.

## Retraining assessment

Keep the active models while investigating the LSTM's variable errors. Its PM2.5 MAE rose to 4.642 during November 9–15, fell to 1.385, then rose to 2.851. Ozone MAE rose for two weeks before declining. This is weaker evidence of stability than the earlier three-week snapshot, but it is not a consistent upward trend or a seasonally controlled drift test.

Dense reconstruction errors remain fairly steady. CNN errors are low in concentration units, although its ozone error rose in the latter half of the period. Lower reconstruction error alone does not establish better anomaly detection. The prior review recorded a CNN 2025 test flag rate of 12.9% versus 1.47% on calibration; that historical difference remains unresolved and is not measured by the current all-negative live period.

Before a retrain, check monitor counts, regional aggregation, units, and seasonal concentration changes against a comparable baseline. Review the LSTM's daily errors and flag thresholds in particular. If degradation persists after those checks, train a candidate on newer quality-controlled data and evaluate candidate and active models on the same later untouched dates. Keep threshold calibration separate from evaluation and preserve the active bundle for rollback. Do not reuse the 2025 test set for training while continuing to call its metrics held out.

There is no automated drift test or retraining trigger. No production model was trained, promoted, or replaced during this review.

## Evidence and reproduction

Read-only checks used GitHub CLI for CI, Google Cloud CLI for execution and Scheduler state, the three active pointers, and the operational bucket's `reports/` and `scores/` objects. The downloaded snapshot was staged under ignored `runtime/review-dec06/`.

To reproduce the metrics from a fresh download, group live score files by model and week. For each pollutant, subtract observed concentration from its reconstruction, then compute mean absolute error, square-root mean squared error, and mean error. Count anomaly flags and distinct scored dates; compare coverage and versions with the corresponding weekly report. Exclude historical exports and keep each model version separate if promotion occurred during the period.

Cloud configuration and active pointers were left unchanged. Documentation and metric snapshots are local changes until committed through the usual workflow.

Docker Desktop was stopped at the start of this review and was successfully restarted. A fresh dashboard image build and both dashboard tests passed. All 12 weekly CSV rows were checked against source files for dates, coverage, active versions, and metric calculations; the documentation whitespace check passed. The unchanged training pipeline was not rerun for these documentation and metric updates.
