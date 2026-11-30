# ISE-291 Project: Predicting Hotel Booking Cancellations

Term 261 course project for **ISE-291: Introduction to Data Science**.
The project follows the full data analytics lifecycle (discovery → data quality → preparation → EDA → modelling → communication) on the *Hotel Booking Demand* dataset (Antonio et al., 2019).

## Repository structure
```
ISE291-Hotel-Cancellation/
├── ISE291_Project_Report.ipynb        # the report (course template)
├── data/
│   ├── raw/hotel_bookings.csv         # original data, 119,390 x 32
│   └── processed/
│       ├── hotel_bookings_clean.csv        # cleaned, readable, for EDA (84,832 x 41)
│       └── hotel_bookings_model_ready.csv  # encoded, unscaled, for modelling (84,832 x 75)
├── ISE291_Project_Report.html       # executed report (backup view)
├── WORK_SPLIT.md                      # who does what
├── requirements.txt
└── README.md
```

## How to run
```bash
pip install -r requirements.txt
jupyter notebook ISE291_Project_Report.ipynb   # then Kernel -> Restart & Run All
```
All paths are relative and the random seed is fixed (`SEED = 42`).

## Team
| Member | Part |
|---|---|
| Dalya Maqbool Alalyani | Part A: Sections 1, 3, 4, 5, 6, 7.1–7.2 |
| Lara Alamri | Part B: Sections 7.3–7.5, 8, 9, 10, 11 |

## Results
Final model: **Random Forest** (tuned by grid search, balanced class weights) — test recall 75.7%, F1 0.584, ROC-AUC 0.790.
An HTML copy of the executed report is in `ISE291_Project_Report.html`.

## Data source
Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief, 22*, 41–49. https://doi.org/10.1016/j.dib.2018.11.126
