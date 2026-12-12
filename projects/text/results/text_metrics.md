# Text (UIT-VSFC): kết quả trên tập test

Sinh ra bởi `text.ipynb`. Tập test: 3,166 câu. `final = True` là mô hình cuối cùng (macro-F1 validation cao nhất).

## sentiment

| task      | features   | model               | final   |   val_macro_f1 |   test_acc |   test_macro_f1 |   test_weighted_f1 |
|:----------|:-----------|:--------------------|:--------|---------------:|-----------:|----------------:|-------------------:|
| sentiment | TF-IDF     | Majority            | False   |         0.2247 |     0.5022 |          0.2229 |             0.3358 |
| sentiment | TF-IDF     | Naive Bayes         | False   |         0.6046 |     0.8699 |          0.5955 |             0.8466 |
| sentiment | TF-IDF     | Logistic Regression | False   |         0.7525 |     0.8692 |          0.7201 |             0.8748 |
| sentiment | TF-IDF     | LinearSVC           | False   |         0.7729 |     0.8961 |          0.7388 |             0.8917 |
| sentiment | Embedding  | Logistic Regression | False   |         0.7728 |     0.8793 |          0.7643 |             0.8944 |
| sentiment | Embedding  | LinearSVC           | True    |         0.8244 |     0.9169 |          0.8007 |             0.9173 |

## topic

| task   | features   | model               | final   |   val_macro_f1 |   test_acc |   test_macro_f1 |   test_weighted_f1 |
|:-------|:-----------|:--------------------|:--------|---------------:|-----------:|----------------:|-------------------:|
| topic  | TF-IDF     | Majority            | False   |         0.2105 |     0.7233 |          0.2099 |             0.6072 |
| topic  | TF-IDF     | Naive Bayes         | False   |         0.4803 |     0.8184 |          0.544  |             0.7809 |
| topic  | TF-IDF     | Logistic Regression | False   |         0.7271 |     0.8143 |          0.7283 |             0.8282 |
| topic  | TF-IDF     | LinearSVC           | False   |         0.7484 |     0.8547 |          0.7516 |             0.8562 |
| topic  | Embedding  | Logistic Regression | False   |         0.7049 |     0.7896 |          0.7119 |             0.8129 |
| topic  | Embedding  | LinearSVC           | True    |         0.7503 |     0.85   |          0.7522 |             0.8574 |