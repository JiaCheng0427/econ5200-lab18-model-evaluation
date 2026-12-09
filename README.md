# Model Evaluation: A Metric That Chose Itself

## Objective

In this lab, I compared three machine learning models to see how different evaluation methods can lead to different results.

## Methodology

- I tested logistic regression, random forest, and gradient boosting on 3,000 test observations.
- I compared the models using accuracy, ROC AUC, average precision, and expected cost.
- I used bootstrap methods to calculate 95% confidence intervals.
- I used decision curve analysis to compare the models at different thresholds.
- I also used a paired bootstrap to compare the difference between two models.

## Key Findings

I found that no single model was the best in every metric.

Gradient boosting had the highest accuracy (0.8920) and average precision (0.7188). Random forest had the highest ROC AUC (0.8980), while logistic regression had the lowest expected cost (0.4347).

The forest's ROC AUC confidence interval was 0.8837 to 0.9120. Its ROC AUC was 0.0077 higher than boosting, with a paired interval from 0.0019 to 0.0136.

At the 1/11 threshold, logistic regression had a net benefit of 0.1339, compared with 0.0954 for treating everyone.

Overall, I learned that choosing a metric matters because different metrics can favor different models. I also learned that confidence intervals are important when the differences between models are small.
