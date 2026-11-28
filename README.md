# Used Car Price Analysis for an Online Marketplace

A data analytics project that studies 37,813 real used-car listings from India to find what drives price, which brands and body types hold their value, how prices differ by city, and which listings look mispriced. It ends with a price-estimation model and clear recommendations for a marketplace.

Course project for Data Analytics using Python, MSc in Data and Business Analytics, Jaypee Institute of Information Technology (JIIT), Noida.

## Why this project
An online used-car marketplace earns money when cars sell quickly at a fair price. A car priced too high stays unsold, and a car priced too low loses money for the seller and the platform. This project turns the listing data into pricing intelligence: what moves price, where prices differ, and which listings are out of line with similar cars.

## How it works

| Step | Idea |
|---|---|
| Data inspection | Load the file, check structure, types and summary statistics |
| Column selection | Keep 16 of 66 columns related to the business questions |
| Cleaning | Remove duplicates and impossible values, standardise text, document every decision |
| Missing-data recovery | Fill power, weight, top speed and drive type from the median of the same model, then similar cars |
| Feature engineering | Vehicle age, age bands, power-to-weight ratio, price per km, price relative to similar cars |
| Exploratory analysis | Price by brand, fuel, transmission, owners, body type, city and state |
| Mispricing analysis | Compare each listing with the median price of similar cars |
| Price model | Random forest on log price, evaluated with R², MAE and RMSE |

Mispricing rule: for each listing, the comparison group is the same model, age band and fuel (groups with at least 5 listings).

```
price_ratio = listed price / median price of the group
overpriced   if price_ratio > 1.5
underpriced  if price_ratio < 0.6
```

## Results

| Question | Finding |
|---|---|
| Main price drivers | Engine power (correlation 0.71), weight (0.61), top speed (0.52). Age (-0.66) and kilometres (-0.31) reduce price |
| Best value retention (7 to 10 yrs vs 0 to 3 yrs) | Toyota about 67%, Maruti about 62%, Renault about 58% |
| Weakest value retention | Tata about 32%, Mahindra about 40%, luxury vehicles about 9% |
| Higher-priced cities | Coimbatore, Bengaluru, Chennai, Hyderabad (about 8% to 17% above comparable cars) |
| Lower-priced cities | Agra, Ghaziabad, Kolkata, Kanpur (about 10% to 12% below comparable cars) |
| Mispriced listings | 94.3% fair, 3.5% overpriced, 2.2% underpriced |
| Missing data recovered | Top Speed (about 41% missing), Kerb Weight (about 35%), Drive Type (about 12%) filled to 0% missing |

**Price model (test set, 20% of the data):**

| Metric | Value |
|---|---|
| R² (log price) | 0.935 |
| MAE | ₹110,875 |
| RMSE | ₹338,256 |

- Engine power (about 54% of importance) and age (about 35%) matter far more than any other factor.
- Automatic cars have a median price of about ₹11 lakh against about ₹4.5 lakh for manual cars.
- Price falls with every extra owner.
- See the `figures/` folder for all charts.

## Recommendations
- Show sellers a suggested price range based on similar cars.
- Flag listings above 1.5x or below 0.6x the similar-car median.
- Use city-adjusted price guidance instead of one national guide.
- Promote Toyota and Maruti for resale value, and warn luxury-car sellers about fast depreciation.
- Collect power, weight and drive type when a listing is created.

## Dataset
Used Cars Dataset (CarDekho) from Kaggle: 37,813 listings, 66 columns, 46 makers, 382 models, 33 states and model years from 1983 to 2023.

Source: https://www.kaggle.com/datasets/sukritchatterjee/used-cars-dataset-cardekho

The raw file is not included in this repository. Download `cars_data_clean.csv` from Kaggle and place it in the `data/` folder. The cleaned dataset (`cars_clean_final.csv`, 37,773 rows) is included.

## Project structure
```
.
├── notebooks/
│   └── DAuPyProject.ipynb              # full workflow: cleaning, EDA, mispricing, model
├── data/
│   └── cars_clean_final.csv            # cleaned dataset                          
├── report/
│   └── Used_Car_Price_Analysis_Report_Final.docx
├── presentation/
│   └── Used_Car_Price_Analysis.pptx
├── synopsis/
│   └── Data_Analytics_using_Python_Synopsis.pdf
├── requirements.txt
└── README.md
```

## How to run
1. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
2. Add the data: download `cars_data_clean.csv` from Kaggle into the `data/` folder.
3. Open `notebooks/DAuPyProject.ipynb` and run it from top to bottom. It cleans the data, builds the features, creates all charts and saves `cars_clean_final.csv`.

## Method notes
- Duplicates were checked on all columns except the listing ID.
- Real extremes (vintage cars from 1983, supercars, the Bajaj RE60) were kept because they are genuine; only impossible values were removed.
- Value retention is the median price of 7 to 10 year-old cars as a percentage of the median price of 0 to 3 year-old cars of the same brand or body type.
- City and state prices are compared against similar cars (same model, age band and fuel), so a value of 1.0 means the market price.
- The model predicts log price, which handles the wide range of prices, and is converted back to rupees for MAE and RMSE.
- Metrics used: R², MAE and RMSE.

## Limitations
- Prices are asking prices, not final selling prices.
- The data comes from a single platform at one point in time and may not represent the whole market.
- Many specifications were estimated from other listings of the same model.
- Some extreme values may still be data-entry errors, so cleaning rules involve judgement.
- Groups with few listings (for example pickup trucks and coupes) give only indicative retention figures.
- The analysis shows associations, not causes.

## Tech stack
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter.

## Author
Rahul Bisht

## References
1. Used Cars Dataset (CarDekho), Kaggle: https://www.kaggle.com/datasets/sukritchatterjee/used-cars-dataset-cardekho
2. F. Pedregosa et al., "Scikit-learn: Machine Learning in Python", JMLR, 2011.
