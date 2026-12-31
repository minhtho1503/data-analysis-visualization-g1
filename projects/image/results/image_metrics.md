# Image (30VNFoods): kết quả trên tập test

Sinh ra bởi `image.ipynb`. Tập test: 5,040 ảnh. `final = True` là mô hình chọn theo macro-F1 validation.

## Các mô hình

| model                                                       | final   |   test_acc |   test_macro_f1 |   test_top3 |   test_top5 |
|:------------------------------------------------------------|:--------|-----------:|----------------:|------------:|------------:|
| Handcrafted (colour histogram + SIFT) + Logistic Regression | False   |     0.2516 |          0.2411 |      0.4534 |      0.5776 |
| ResNet50 frozen + Logistic Regression                       | False   |     0.6966 |          0.6958 |      0.8768 |      0.9306 |
| ResNet50 fine-tune                                          | True    |     0.829  |          0.8319 |      0.9462 |      0.9712 |

## Làm sạch dữ liệu

| split   |   raw |   corrupt |   small |   duplicate |   final |
|:--------|------:|----------:|--------:|------------:|--------:|
| train   | 17581 |         0 |       5 |         360 |   17216 |
| val     |  2515 |         0 |       0 |           0 |    2515 |
| test    |  5040 |         0 |       0 |           0 |    5040 |
| total   | 25136 |         0 |       5 |         360 |   24771 |

## Các cặp món bị nhầm nhiều nhất

| true_dish   | predicted_as   |   share_of_true |   n_images |   reverse_share |
|:------------|:---------------|----------------:|-----------:|----------------:|
| Hu tieu     | Banh canh      |          0.1523 |         30 |          0.0777 |
| Bun rieu    | Bun bo Hue     |          0.1429 |         33 |          0.0261 |
| Pho         | Banh canh      |          0.142  |         23 |          0.0104 |
| Pho         | Hu tieu        |          0.0864 |         14 |          0.0305 |
| Pho         | Bun bo Hue     |          0.0802 |         13 |          0.049  |