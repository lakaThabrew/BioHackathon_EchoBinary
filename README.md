# BioFusion

Short project README for the BioFusion workspace contains notebooks, datasets, and model outputs used for echo binary classification and regression experiments.

## Project Structure
- **EchoBinary_notebook_1.ipynb**: exploratory notebook for the EchoBinary dataset.
- **EchoBinary_notebook_ClassifierModel.ipynb**: classifier model training and evaluation notebooks.
- **EchoBinary_notebook_RegressionModel.ipynb**: regressor model training and evaluation notebooks.
- **mental_health_and_technology_usage_2024.csv**, **smmh.csv**: example CSV datasets included in the workspace.
- **catboost_info/**: CatBoost training metadata and logs.
- **Model_01/**, **Model_02_Classifier/**, **Model_03_regressor/**: saved model artifacts and outputs.

## Description
This repository gathers experiments and artifacts for biomedical signal classification/regression tasks (notebooks, datasets, and model outputs). Notebooks are the primary entry point for reproducing analysis and model training.

## Requirements
- Python 3.8+
- Jupyter (Notebook or Lab)
- Common ML libraries: `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`, `catboost`

You can install typical dependencies with:

```
python -m pip install jupyter numpy pandas scikit-learn matplotlib seaborn catboost
```

If you plan to run heavy training, ensure you have a suitable GPU-enabled CatBoost build.

## Usage
1. Open a terminal in the project root and start Jupyter:

```
jupyter lab
```

2. Open one of the notebooks (for example `EchoBinary_notebook_ClassifierModel.ipynb`) and run cells to reproduce preprocessing, training, and evaluation steps.

## Notes on Models and Data
- Model outputs and logs are stored under `Model_01`, `Model_02_Classifier`, `Model_03_regressor` and `catboost_info`.
- The notebooks assume CSV data files are present in the project root (see the CSV filenames listed above).

## Contributing
If you'd like to contribute, please:
- Add a short description of any new dataset or notebook.
- Include a `requirements.txt` if your work needs extra packages.

## Contact
If you need help reproducing experiments or want features added to this repo, open an issue or contact the maintainer.
