# Statistical learning lab

A collection of Python notebooks from data mining coursework. Start with the question you want to investigate. Each link opens a lab, with group assignments kept separately in [Assignments](Assignments/).

| Question | Notebook |
|---|---|
| How do I prepare a dataset for modelling? | [Credit approval and exploratory analysis](Labs/Credit_Approval/Lab_Credit_Approval.ipynb) |
| How do I estimate a binary outcome? | [Logistic regression](Labs/Logistic_Regression/Logistic_Regression_exercises.ipynb) |
| How do classification methods compare? | [Classification](Labs/Chapter_4_Classification/ISLP_Chapter4_Classification_Lab.ipynb) |
| How stable are the estimates? | [Cross-validation and bootstrap](Labs/Chapter_5_Resampling/ISLP_Chapter5_CrossValidation_Bootstrap_Lab.ipynb) |
| What happens when predictors compete? | [Regularised linear models](Labs/Chapter_6_Linear_Models_Regularization/ISLP_Chapter6_Linear_Models_Regularization_Lab.ipynb) |
| Can a tree capture nonlinear effects? | [Tree-based methods](Labs/Chapter_8_Tree_Based_Methods/ISLP_Chapter8_Tree_Based_Methods_Lab.ipynb) |
| What structure emerges without labels? | [Unsupervised learning](Labs/Chapter_12_Unsupervised_Learning/ISLP_Chapter12_Unsupervised_Learning_Lab.ipynb) |

## Getting started

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
jupyter lab
```

Run each notebook from its own directory so that relative dataset paths resolve. Individual labs may import additional packages.

The chapter labs follow *An Introduction to Statistical Learning with Applications in Python*. Group exercises are collaborative academic work.
