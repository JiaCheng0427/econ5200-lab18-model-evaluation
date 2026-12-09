I need help writing a project description for my data science lab.

**Important Rule:** Do NOT generate any Python code for me.

**What I did in this lab:**
* Scored three models (logistic regression, random forest, gradient boosting) four ways on one test set of 3,000 rows. Three different models came out best: boosting on accuracy (0.8920) and average precision (0.7188), the forest on ROC AUC (0.8980), and logistic regression on expected cost (0.4347) with a missed case costing 10 times a false alarm.
* Put a bootstrap interval on every score: the forest's ROC AUC interval was 0.8837 to 0.9120.
* Used decision curve analysis, where the threshold 1/11 stands for the 10:1 cost ratio: net benefit 0.1339 for logistic regression and 0.0954 for treating everyone.
* Wrote my own paired bootstrap for the gap between two models: the forest's ROC AUC lead over boosting was 0.0077, with an interval of 0.0019 to 0.0136.
* Shipped a module in which every comparison of two models comes with a paired interval.
