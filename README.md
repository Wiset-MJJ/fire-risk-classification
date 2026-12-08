# fire-risk-classification

Fault classification on appliance voltage data, from the WISET 2024 project on fire-risk management with home-appliance power patterns.

## What the script does

1. Loads the measurement files (`Testfile*.xlsx`, `generated_data_*.xlsx`) with readings `VOLT 1`–`VOLT 9` over `Time(s)`.
2. Computes the step-to-step change of each channel (`DIFF VOLT 1`–`9`) and labels a row as a **fault** when any change reaches 0.8 or more.
3. Handles the class imbalance with SMOTE followed by random under-sampling.
4. Trains and compares classifiers: Gradient Boosting (grid search), Random Forest (randomized search), SVM (grid search), a stacking ensemble (RF + GBM with an SVM meta-model), and small LSTM / 1D-CNN models.
5. Reports precision, recall, F1, ROC-AUC and accuracy for each model.

## Running it

```bash
pip install pandas openpyxl scikit-learn imbalanced-learn scipy tensorflow
python fire_risk_classification.py
```

The measurement files are not included in this repository; place them next to the script.

## Notes

- Exported from a Colab notebook and kept as written at the time; it has not been re-run for this upload.
- The LSTM and CNN blocks report scores on the resampled training data, so treat those numbers as a training check, not test performance.
- My part of the project also covered real-time pattern processing (Cached Transformer vs Emformer), presented at KSII 2024 (“실시간 데이터의 패턴 처리 기법”).
