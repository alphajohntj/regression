# California Housing Regression

This assignment compares Linear Regression, Decision Tree, Random Forest, Gradient Boosting, and Support Vector Regression on the scikit-learn California Housing dataset.

## Run the notebook

Use Python 3.11 or later. Install the dependencies and open Jupyter.

```bash
python -m pip install -r requirements.txt
python -m notebook California_Housing_Regression.ipynb
```

Select **Run All**. The first successful dataset fetch requires network access, after which scikit-learn reuses its local cache. The notebook also includes the saved results.

## Evaluation

All models use the same 80/20 split with random seed 42. The notebook compares test MSE, MAE, and R². Random Forest had the lowest test MSE (0.2554), while Linear Regression had the highest (0.5559). The notebook explains preprocessing, model selection, results, and the limits of the evaluation.
