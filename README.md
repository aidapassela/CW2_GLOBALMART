# GlobalMart Omnichannel Intelligence Platform: 6DATA006W.1 CW2

## Student and track
- **Student ID:** <W2120549> (D0 = 9)
- **Allocated track:** ODD (Consumer Electronics Sales & Purchase Intention)

## Dataset provenance
- **Dataset:** Predict Consumer Electronics Sales Dataset
- **URL:** https://www.kaggle.com/datasets/rabieelkharoua/consumer-electronics-sales-dataset
- **Publisher:** rabieelkharoua
- **Date accessed:** 25 December 2026
- **File name:** consumer_electronics_sales_data.csv
- **Rows / columns:** 9,000 rows, 9 columns
- **Columns:** ProductID, ProductCategory, ProductBrand, ProductPrice, CustomerAge, CustomerGender, PurchaseFrequency, CustomerSatisfaction, PurchaseIntent
- **Observed facts:** no null values; ProductID unique (9,000 of 9,000); PurchaseIntent 5,098 yes / 3,902 no
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Licence link:** https://creativecommons.org/licenses/by/4.0/
- **Licence checked on:** 25 December 2026
- **Attribution:** "Predict Consumer Electronics Sales Dataset" by rabieelkharoua, Kaggle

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
