# Turbofan Engine Predictive Maintenance: From RUL Prediction to Cost-Based Replacement Decisions

## Problem
In industrial operations, unexpected equipment failures can cause production downtime, maintenance expenses, and disruptions to production schedules. However, replacing equipment components too early can also increase costs by discarding useful operating life and carrying out unnecessary maintenance. The challenge is to determine when equipment should be replaced to balance the cost of preventive maintenance against the risk and cost of unexpected failure. This project investigates how Remaining Useful Life (RUL) predictions from machine learning can support predictive maintenance decisions. It also evaluates whether using predicted RUL to guide replacement timing can reduce maintenance costs compared with run-to-failure and fixed-age replacement strategies.

## Data
NASA C-MAPSS turbofan engine degradation dataset, subset FD001 (100 training engines run to failure, 100 test engines, 21 sensors, one operating condition, one fault mode). This is **simulated** data. It is not included in this repository; download it from the NASA Prognostics Center of Excellence repository or Kaggle ("NASA Turbofan Jet Engine Data Set") and place the `CMaps` folder in `data/`.

Citation: A. Saxena and K. Goebel (2008), "Turbofan Engine Degradation Simulation Data Set," NASA Ames Prognostics Data Repository.

## Method
- Target: remaining useful life (RUL), capped at 125 cycles
- Features: 14 informative sensors, plus rolling mean and standard deviation over the last 30 cycles (past data only)
- Validation: 5-fold cross-validation grouped by engine, so no engine appears in both training and validation
- Models: ridge regression, random forest, LightGBM
- Decision layer: three maintenance policies (run-to-failure, age-based, predictive) compared by cost per cycle, at failure-to-replacement cost ratios of 2:1, 5:1 and 20:1. Thresholds were chosen on 80 engines and measured on 20 unseen engines.

## Results

### Prediction (cross-validated RMSE, in cycles)
| Model | RMSE |
|---|---|
| Guess the mean | 41.67 |
| Ridge, raw sensors | 21.57 |
| Ridge + rolling features | 20.29 |
| Random forest | 18.04 |
| LightGBM | 17.05 |

On the official test set, LightGBM scored RMSE 16.52, MAE 11.75 and NASA score 634 (ridge: 17.72, 14.35, 621).

![Turbofan-RUL-Maintenance](https://github.com/AdekunleOjo/Turbofan-RUL-Maintenance/blob/main/rul-upload/results/predicted_vs_true.png)

### Maintenance decisions (cost per cycle, assumed costs)
| Failure cost | Run-to-failure | Age-based | Predictive |
|---|---|---|---|
| 2:1 | 0.00969 | 0.00730 | 0.00509 |
| 5:1 | 0.02424 | 0.00854 | 0.00524 |
| 20:1 | 0.09694 | 0.00945 | 0.00599 |

The predictive policy cost roughly 30% to 39% less than the best age-based rule and had 1 failure in 100 engines.

![Turbofan-RUL-Maintenance](https://github.com/AdekunleOjo/Turbofan-RUL-Maintenance/blob/main/rul-upload/results/policy_comparison.png)

### Which sensors matter
The three most influential sensors identified were s9 (physical core speed), s3 (total temperature at the high-pressure compressor outlet), and s14 (corrected core speed). These measurements capture changes in engine operating speed and compressor outlet temperature, which are relevant to monitoring engine performance as degradation progresses. Their importance suggests that changes in core speed and compressor temperature provide useful signals for estimating the remaining useful life of the engine.

![Turbofan-RUL-Maintenance](https://github.com/AdekunleOjo/Turbofan-RUL-Maintenance/blob/main/rul-upload/results/sensor_importance.png)

## Limitations
- The data is simulated, with one operating condition and one fault mode.
- The costs are assumptions, replacement is instant, and an engine is restored to as-new.
- Predictions are assumed available at every cycle.
- The sensor-importance ranking comes from one validation fold, so the order of the middle sensors is unstable.
- RUL values were capped at 125 cycles during modelling. Consequently, the model cannot distinguish between engines with actual remaining useful lives exceeding 125 cycles, limiting its prediction range.

## How to run
1. Download the C-MAPSS data and place it in `data/CMaps/`.
2. Install the packages: `pip install -r requirements.txt`
3. Open `rul_predictive_maintenance.ipynb` and run all cells.
