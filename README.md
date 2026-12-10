# Credit default risk: ML evaluation report

Team: Jacopo Saporetti and Alessandro Fioretti

## Business question
Which credit applicants should a lender approve, and which send to review, to minimise the cost of wrong decisions?

## Data
[Kaggle Give Me Some Credit](https://www.kaggle.com/c/GiveMeSomeCredit). The notebook downloads its [OpenML copy](https://openml.org/datasets/0004/45577/dataset_45577.pq) to `data/give_me_some_credit.parquet` (or save it there manually).

## Install and run (Python 3.12)
```
python -m venv .venv
.venv\Scripts\activate    # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook evaluation_report.ipynb
```

## Commit history (`git log --oneline -n 6`)
```
bd28a7a feat: add age fairness check, model card and summary
427c704 feat: compare models on cost, McNemar and bootstrap
b8697a5 feat: explain the final model with SHAP on the test set
91c7f87 docs: clarify sections 1-5 and add calibration check
0e1c2d9 build: add Jupyter Notebook to requirements
a19de34 feat: compare class_weight and SMOTE by cost
```
