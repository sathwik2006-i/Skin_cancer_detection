# Results and report figures

This folder separates **figures and values transcribed from the supplied project report** from **new results produced by the recreated ResNet50 notebook**.

## Report figures

The `report_figures/` directory contains the two accuracy/loss chart screenshots shown on page 23 of the submitted report. The chart footers show final validation accuracies of **80.36%** for the first chart and **75.00%** for the second chart.

## Reported metrics and an important caveat

`reported_metrics.csv` records values stated in the report and includes their page references. 


## New ResNet50 results

The notebook at `../notebooks/skin_cancer_detection.ipynb` now saves fresh run artifacts under `/content/results/resnet50_run/` in Google Colab:

- `training_accuracy_loss.png`
- `training_history.csv`
- `evaluation_metrics.json`
- `classification_report.txt` and `classification_report.json`
- `confusion_matrix.png` and `confusion_matrix.csv`
- `predictions.csv`


