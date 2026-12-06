# Gdańsk Apartment Prices — Web Scraper and Pricing Model

I wanted to see how much location really adds to an apartment's price in Gdańsk, so I scraped listings from OLX myself, cleaned them and built an interpretable regression model. At the end I wrapped the model in a small Streamlit app that gives a rough price estimate.

## Data
- **Source:** apartment-for-sale listings in Gdańsk scraped from [OLX](https://www.olx.pl/nieruchomosci/mieszkania/sprzedaz/gdansk/) (`01_scraper_olx.py`, 15 result pages).
- **Fields:** asking price, floor area and district.
- **Size:** 636 raw listings → 376 after removing duplicates, listings without a district and obvious errors (e.g. price per m² above 30,000 PLN or total price below 150,000 PLN) → **361** used in the final model (a few small districts weren't assigned to any macro-region).
- The raw data is in `OLX_Mieszkania_Gdansk2.xlsx`.

## Approach
1. **Scraping** — Requests + BeautifulSoup with pagination; price, area and district pulled out of listing text with regular expressions.
2. **Cleaning** — fixing district names (OLX and map names don't always match), duplicates, outliers.
3. **First models** — OLS of price on area and district dummies. With ~30 districts and a few hundred listings, many district coefficients were not significant, so I grouped districts into **4 macro-regions** (city centre, southern residential areas, port/east, western outskirts; the port/east area is the reference category).
4. **Log-lin model** — `log(price)` instead of price, which made the residual variance more stable and lets coefficients be read as percentage effects.
5. **Validation** — 5-fold cross-validation repeated 10 times (50 train/test splits) with scikit-learn.
6. **Diagnostics** — VIF for multicollinearity, residuals vs. fitted plot.
7. **App** — Streamlit interface (`app2.py`): choose floor area and macro-region, get an estimate.

## Results
- **Cross-validated R² ≈ 0.67** (standard deviation ≈ 0.08 across the 50 splits).
- **Area:** each extra m² raises the expected price by about **1.5%**, holding location fixed.
- **Location:** apartments in the central belt (e.g. Śródmieście, Wrzeszcz, Oliwa) are about **41% more expensive** than comparable ones in the port/east districts.
- All VIF values are below 5, so the grouped dummies don't cause serious multicollinearity problems.

## Limitations
- These are **asking prices**, not transaction prices, from a single scrape at one point in time.
- **361 listings** is still a modest sample, and the macro-region grouping was chosen by hand.
- The model uses only area and location — no floor, year of construction, condition or number of rooms, which explains much of the remaining variance.
- The app converts the log prediction back with `exp()`, which gives roughly the median rather than the mean price (retransformation bias).

## How to run
```bash
pip install -r requirements.txt
python 01_scraper_olx.py                 # optional: scrape fresh data
jupyter notebook 02_03_data_engineering_and_modeling.ipynb   # run all cells; the last one saves model_wyceny_gdansk.pkl
streamlit run app2.py                    # needs model_wyceny_gdansk.pkl
```

## Demo

https://github.com/user-attachments/assets/36f74620-f0a6-4db2-a48a-160caec85678

## Tech stack
Python · pandas · NumPy · Requests · BeautifulSoup · geopy · statsmodels · scikit-learn · Matplotlib · Streamlit · joblib
