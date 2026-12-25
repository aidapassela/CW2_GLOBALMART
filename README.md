# Dataset URL: https://www.kaggle.com/datasets/rabieelkharoua/consumer-electronics-sales-dataset
Publisher: rabieelkharoua
Date accessed: 25 Dec 2026
File name: consumer_electronics_sales_data.csv
Rows: 9,000, columns: 9
Licence: Creative Commons Attribution 4.0 International (CC BY 4.0)
Licence Link: https://creativecommons.org/licenses/by/4.0/
Attribution: "Predict Consumer Electronics Sales Dataset" by rabieelkharoua
Student ID: D0 = 9
Track: ODD (Consumer Electronics Sales & Purchase Intention)
Columns (9): ProductID, ProductCategory, ProductBrand, ProductPrice, CustomerAge,
CustomerGender, PurchaseFrequency, CustomerSatisfaction, PurchaseIntent

## Dataset download (reproducible)

The original data is in `data/raw/`. To download it again from Kaggle:

1. Create a Kaggle account and an API token (Kaggle → Settings → API → Create New Token). This downloads `kaggle.json`.
2. Put `kaggle.json` in `~/.kaggle/` (on Windows: `C:\Users\<you>\.kaggle\`). Never commit this file.
3. Install the CLI and download:

```
pip install kaggle
kaggle datasets download -d rabieelkharoua/consumer-electronics-sales-dataset --unzip -p data/raw
```

The `-p data/raw` part saves the files into `data/raw/`. The original CSV must stay unmodified.

## Derived and synthetic data
(event_timestamp, summary_context, SCD price changes and streamed events are generated, seed = 42)

## Business key and dedup rule
product_id = ProductID, unique in the source (9,000 of 9,000). Defensive rule: keep first occurrence by row order.

## Setup instructions
## Video link
