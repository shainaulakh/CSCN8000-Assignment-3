# CSCN8000 Assignment 3

**Course:** CSCN8000 - Artificial Intelligence Algorithms and Mathematics

**Student:** Sukhchain Singh

**College:** Conestoga College

This assignment explores supervised and unsupervised machine learning techniques using three datasets. The main objectives are to classify heart disease, identify association rules from transaction data, and group Iris flowers using clustering algorithms.

## Datasets

| Dataset | Local path or access | Purpose and source |
| --- | --- | --- |
| Heart disease | `data/heart.csv` | Patient measurements and a heart disease target for classification. [Heart Failure Prediction Dataset on Kaggle](https://www.kaggle.com/fedesoriano/heart-failure-prediction) |
| Apriori transactions | `data/apriori_dataset.csv` | Products grouped by transaction, provided through the course resources. |
| Iris | `sklearn.datasets.load_iris` | Flower measurements for clustering in Part B. Available through scikit-learn. |

The two CSV files are provided separately through course resources. After cloning, create `data/` if it does not exist and place both original CSVs there before running the notebook.

## Setup and execution

Use Python 3.11. From a terminal with Conda available, run these commands from the repository root. If `cscn8000-a3` already exists, skip the first command.

```sh
conda create -n cscn8000-a3 python=3.11 pip
conda run -n cscn8000-a3 python -s -m pip install -r requirements.txt
conda run -n cscn8000-a3 python -s -m ipykernel install --user --name cscn8000-a3 --display-name "CSCN8000 Assignment 3 (Python 3.11)" --env PYTHONNOUSERSITE 1
conda run --no-capture-output -n cscn8000-a3 python -s -m jupyterlab
```

If Conda is unavailable by name in PowerShell, invoke the installed `conda.exe` by full path with the PowerShell call operator (`&`).

Open `Sukhchain_Singh_Assignment_3.ipynb`, select **CSCN8000 Assignment 3 (Python 3.11)**, and choose **Run All Cells**. If a CSV is missing, the notebook stops with an error that identifies the required path.

## Repository structure

```text
Sukhchain_Singh_Assignment_3.ipynb
Sukhchain_Singh_Assignment_3.html
README.md
requirements.txt
.gitignore
data/         Local course CSVs
```

## Heart disease preprocessing

The notebook treats zero resting blood pressure and cholesterol measurements as missing. It flags outliers in five continuous features using an absolute Z-score greater than 3, then fills the remaining missing measurements with medians from the retained rows. It one-hot encodes the five categorical predictors and keeps the target separate. These steps demonstrate preprocessing on the full dataset.

## Heart disease classification

I compared four models using accuracy on the same five stratified validation folds. I removed outliers only from the training rows and fitted each preprocessing pipeline on the retained training data. All validation observations were kept.

| Model | Mean accuracy |
| --- | ---: |
| Logistic Regression | 86.17% |
| Bagged Logistic Regression | 86.28% |
| Random Forest | 86.49% |
| Bagged Random Forest | 86.71% |

I selected Bagged Random Forest because it had the highest mean cross-validation accuracy.

## Association rule mining

I used Apriori through `apyori` to analyze 2,000 shopping transactions. I selected a minimum support of 1%, minimum confidence of 20%, and a lift threshold of 1.0. I kept rules with lift strictly above 1 and ranked them in descending order of lift.

The strongest rule was **bread, green grapes → butter**, with **1.55% support**, **40.79% confidence**, and **2.2787 lift**.

## Iris clustering

I used petal length and width in centimetres for all 150 flowers. The K-Means elbow supported three groups, with final inertia of **31.3714**. Ward hierarchical clustering also produced three groups at a dendrogram cut height of **7.6011**. The agglomerative assignments matched the dendrogram cut.

| Group by increasing mean petal length | K-Means flowers | Agglomerative flowers |
| --- | ---: | ---: |
| Small petals | 50 | 50 |
| Medium petals | 52 | 46 |
| Large petals | 48 | 54 |

## Main findings

Bagged Random Forest had the highest heart disease cross-validation accuracy at **86.71%**. The strongest shopping rule linked bread and green grapes to butter. Both Iris methods found the same small-petal group, while Ward assigned six flowers to the large-petal group that K-Means assigned to the medium group.

## Deliverables

- [Executed Jupyter notebook](Sukhchain_Singh_Assignment_3.ipynb)
- [HTML export](Sukhchain_Singh_Assignment_3.html)

Download the HTML file and open it in a browser to review the code, tables, and embedded charts. The export loads MathJax from a CDN for typeset equations.

## Assignment questions

| Part | Question | Topic |
| --- | --- | --- |
| A | 1 | Data preprocessing and outlier removal |
| A | 2 | Categorical feature encoding |
| A | 3 | Classification and bagging |
| A | 4 | Apriori association rule mining |
| B | 5 | K-means clustering |
| B | 6 | Hierarchical clustering |
