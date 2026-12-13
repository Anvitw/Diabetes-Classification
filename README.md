# Predicting Diabetes from CDC Health Survey Data

Can answers to a health survey predict who has diabetes/prediabetes well
enough to help decide who gets screened?

**Data:** CDC Diabetes Health Indicators (UCI ML Repository, id 891), from the
2015 BRFSS survey. 253,680 respondents, 21 features, about 14% positive.

**Approach:** Stratified 60/20/20 train/validation/test split. Compared a
majority-class baseline, logistic regression, KNN, random forest and an MLP.
Hyperparameters and per-model decision thresholds were chosen on the
validation set by F1, and the test set was used once.

**Result:** Random forest was best. Test F1 0.465, recall 0.613, precision 0.374.
It catches about 61% of real cases, but about 63% of the people it flags do not
have diabetes. Most important features: general health, BMI, high blood
pressure and age.

**Limitations:** Self-reported 2015 phone survey data, prediabetes and diabetes
combined into one class, low precision, and feature importances are not causal.

## Run it
`pip install -r requirements.txt`, then open the notebook.
