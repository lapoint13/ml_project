# Credit default risk: ML evaluation report

Team: Jacopo Saporetti and Ale (full name to add)

## Business question
A lender wants to know whether an applicant will have a serious payment delay (90+ days) in the next two years.

## Data
Source: [Kaggle Give Me Some Credit](https://www.kaggle.com/c/GiveMeSomeCredit), file `cs-training.csv`.
The notebook automatically downloads the OpenML copy (ID 45577, same 150,000 rows) into `data/`, which git ignores.
Manual option: download the [OpenML parquet](https://openml.org/datasets/0004/45577/dataset_45577.pq) and save it as `data/give_me_some_credit.parquet`.

## Install and run
With Python 3.12, create and activate a virtual environment, then install:
```
python -m venv .venv
source .venv/bin/activate      # macOS/Linux
.venv\Scripts\activate         # Windows
pip install -r requirements.txt
```
Open `evaluation_report.ipynb` and run all cells.

## Commit history
To be added at the end (git log --oneline).
