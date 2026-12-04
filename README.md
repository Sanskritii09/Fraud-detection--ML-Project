# Credit Card Fraud Detection - Why 3 Models Gave 3 Different Answers?

I started this project thinking it would be simple. Train a model, check accuracy, done.

On my first try, I got 95% precision and I thought I had built something amazing.

I was wrong. That 95% was fake. It was because of data leakage.

This repo is my journey from that fake 95% to a real, honest result.

### The Dataset

Credit Card Fraud dataset from Kaggle - 284,807 transactions, only 492 are fraud. That is just 0.17%.

So this is like finding 492 needles in a haystack of 284,807.

### The Mistake I Made

I applied SMOTE on the whole dataset BEFORE splitting it.

That means the model had already seen the test data during training. Of course it showed 95%. It had already seen the answers.

### What I Fixed

1. First, I split the data - 75% train, 25% test
2. Applied SMOTE only on the train data, never on test data
3. Tested on the original imbalanced data, because in a real bank, fraud is rare too

### Why I Did Not Use Accuracy

If I build a dumb model that always says "No fraud, everything is normal", it will still get 99.8% accuracy. Because 99.8% of the data is normal.

So accuracy is useless here.

I used Precision, Recall and PR-AUC instead.

- Precision: When the model said "This is fraud", how many times was it actually right?
- Recall: Out of all the real frauds, how many did we catch?
- PR-AUC: The overall balance between Precision and Recall

### Results

<img width="691" height="450" alt="output" src="https://github.com/user-attachments/assets/39e4cc18-575f-44b3-9d16-b4947883b102" />


| Model | Precision | Recall | PR-AUC |
| :--- | :--- | :--- | :--- |
| Logistic Regression | 0.05 | 0.88 | 0.71 |
| Random Forest | 0.94 | 0.76 | 0.847 |
| XGBoost | 0.89 | 0.79 | 0.8477 |

Winner: XGBoost

Logistic Regression caught the most frauds (88%) but it also flagged 1900 normal people as fraud. In a real bank, the call center would go crazy with that many false alarms.

Random Forest was very precise. When it said fraud, it was right 94% of the time.

XGBoost gave the best balance. It caught 79% frauds and was right 89% of the time.

### What I Learned

1. High accuracy does not mean a good model
2. Always split before applying SMOTE
3. For imbalanced data, PR-AUC matters more than ROC-AUC
4. A model with lower recall can still be better if its precision is much higher

Still learning. Feedback is welcome.
