# Predicting London Fire Brigade First Engine Response Time

LDS7003M Artificial Intelligence and Machine Learning, group project.

A regression project that predicts how many seconds the first fire engine takes to reach an incident in London.

Method: data cleaning, exploratory analysis, feature engineering, and four models (Ridge, SVR, Random Forest, XGBoost) compared with 5-fold cross-validation, feature selection, tuning and a final test on unseen months.

## Files

| File | Purpose |
|---|---|
| `LFB_Response_Time_Prediction.ipynb` | All code, results and plots |
| `LFB_results.zip` | 27 figures and 34 result tables made by the notebook |
| `requirements.txt` | Python packages |

## Dataset

London Fire Brigade Incident Records, London Datastore (Open Government Licence v2):
https://data.london.gov.uk/dataset/london-fire-brigade-incident-records-em8xy

Download `LFB Incident data from 2024 onwards.xlsx`. The file is not stored here because of its size (86 MB).

## Run online (Google Colab)

1. Open https://colab.research.google.com and choose **File → Upload notebook**. Select `LFB_Response_Time_Prediction.ipynb`.
2. Click the folder icon on the left and upload `LFB Incident data from 2024 onwards.xlsx`.
3. Choose **Runtime → Run all**.
4. When the run ends, the results download as `LFB_results.zip`.

## Run locally

1. Install Python 3.10 or newer.
2. Put the data file in the same folder as the notebook.
3. Open a terminal in that folder and run:

   ```
   pip install -r requirements.txt notebook
   jupyter notebook LFB_Response_Time_Prediction.ipynb
   ```

4. Choose **Run → Run All Cells**. The results are saved as `LFB_results.zip` in the same folder.
