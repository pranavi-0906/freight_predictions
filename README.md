# Freight rate prediction

This [Google Colab notebook](freight_rate_prediction.ipynb) estimates the total posted rate in US dollars for each shipment. It trains on 48,000 loads from January through October 2025 and generates predictions for 12,000 November and December loads and 31 dates on a fixed Lexington to Fort Wayne route.

## Run the notebook

1. Download the notebook and open it in Google Colab with a standard CPU runtime.
2. Select **Runtime → Run all**. The notebook installs the packages listed in [requirements.txt](requirements.txt).
3. When prompted, select the four original CSVs supplied with the assessment together. The notebook accepts either naming convention below.
4. The final cells run the supplied [scorer](score.py), display the December chart and download the results in `freight_predictions.zip`.

| File | Alternate name |
| --- | --- |
| `train-test.csv` | `train_test.csv` |
| `validation.csv` | Same |
| `validation-predictions-template.csv` | `validation_predictions_template.csv` |
| `december-chart-inputs.csv` | `december_chart_inputs.csv` |

For local Jupyter, put the four input files beside the notebook or in a `data/` subdirectory. Run all cells from the top. Results are saved to `freight_outputs/` by default.

## Model and evaluation

The model uses robust ridge regression with distance, weight, equipment, route, geography and calendar features. The quote signal was excluded because its relationship with price per mile changed across months. Missing market indexes and the December scenario use the mean index for other loads observed on the same date.

Each test covers two later months. The baseline multiplies mileage by the historical median rate per mile for the equipment type.

| Training period | Test period | Baseline MAE | Model MAE | Model MAPE |
| --- | --- | ---: | ---: | ---: |
| January–June | July–August | $222.73 | $90.22 | 4.01% |
| January–August | September–October | $229.10 | $89.40 | 3.94% |

MAE measures the average absolute error in dollars per load. MAPE measures the average absolute percentage error. Both are calculated on held-out development data. Spotter has the final November and December labels.

## Verify the output files

The notebook runs these checks automatically. To repeat them from the repository root after a local run, use the following commands.

```sh
python -m pip install -r requirements.txt
python score.py --predictions freight_outputs/validation_predictions.csv --december-predictions freight_outputs/data/december_chart_inputs.csv --output-dir freight_outputs/scorer_results
```

The scorer checks all 12,000 IDs, both CSV schemas, positive prices and the 31 fixed December rows. It writes the chart to `freight_outputs/scorer_results/candidate_december.png`.
