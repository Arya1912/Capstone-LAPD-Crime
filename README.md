# LAPD Dynamic Urban Safety Analytics
## Proactive Crime Prediction & Resource Optimization (2020–2024)

### Project Overview
This project addresses the operational challenge of Reactive Policing in Los Angeles. Using a dataset of over 1,000,000 records from the LAPD, we developed an end-to-end analytics framework to shift law enforcement toward a Proactive Model.

By predicting where crime is likely to occur using Machine Learning and then mathematically optimizing where to send patrol cars, this project aims to reduce response times and improve public safety efficiency.

### E2E Process

- Descriptive: Visualizing 1M+ rows of crime data using Tableau to find geographic hotspots.
- Diagnostic: Using Python to find correlations between crime spikes, time of day, and location types.
- Predictive: Training a Deep Learning (LSTM) model to forecast crime volumes for the next 14 days.
- Prescriptive: Using Linear Programming to calculate the best patrol routes to cover high-risk areas.

### Tech Stack
* Language: Python 3.x
* Data API: Socrata (sodapy)
* Database: MySQL
* Libraries: Pandas, NumPy, Scikit-learn, TensorFlow/Keras, PuLP
* Visualization: Tableau, Seaborn

### Project Structure
```
Capstone-LAPD-Crime/
├── data/               # Local data storage
│   ├── raw/            # Original API exports (unmodified)
│   └── cleaned/        # Processed data ready for modeling
│
├── notebooks/          # Step-by-step development
│   ├── 01_data_understanding.ipynb
│   ├── 02_spatiotemporal_eda.ipynb
│   ├── 03_time_series_modeling.ipynb
│   └── 04_dashboard_prep.ipynb
│
├── src/                # Modular Python scripts
│   ├── data_cleaning.py
│   ├── feature_engineering.py
│   └── forecasting.py
│
├── dashboard/          # Visualization layer
│   └── app.py          # Streamlit or dashboard configuration
│
├── reports/            # Documentation
│   ├── proposal_final.docx
│   └── final_report.docx
│
├── README.md           # Project overview and instructions
└── requirements.txt    # List of required Python libraries
```

### Data Source
We use live data from the City of Los Angeles Open Data Portal.
* Dataset: Crime Data from 2020 to Present
* API Endpoint: https://data.lacity.org/api/v3/views/2nrs-mtv8/query.json
