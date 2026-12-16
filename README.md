# Tesla-Lucid Project

Do fatal Tesla crashes move Tesla's stock price, and how does Lucid's time on the market compare? This team project combines stock prices with crash records, then explores them in R, Python, and Power BI.

- **Tools:** R (tidyverse, zoo), Python (pandas, scikit-learn, TensorFlow), Power BI
- **Team:** Megan McKenzie, Elizabeth Chin, and ChiChi Illoh
- **Course:** QBS 181, Dartmouth, fall 2023

## Data

| Source | What it covers |
|---|---|
| [Nasdaq: TSLA](https://www.nasdaq.com/market-activity/stocks/tsla/historical) | 2,517 trading days, November 2013 to November 2023 |
| [Nasdaq: LCID](https://www.nasdaq.com/market-activity/stocks/lcid/historical) | 788 trading days, September 2020 to November 2023 |
| [Tesla Deaths](https://www.tesladeaths.com/) | 290 fatal crash records, 2013 to 2023 |

## Method

1. **Clean (R).** Removed dollar signs, converted dates and prices, and handled missing values.
2. **Combine (R).** Joined the Tesla, Lucid, and crash tables by date.
3. **Explore (R and Python).** Plotted prices, volumes, crash dates, and 10, 50, and 200-day moving averages.
4. **Model (Python).** Tried three approaches: LSTM neural networks, random price simulations, and a linear regression on the previous day's price.
5. **Present (Power BI).** Built a three-page dashboard covering crashes, crash locations, and both stocks.

## Findings

**We did not find a strong link between fatal crashes and Tesla's stock price.** We expected crash news to hurt the stock. Crashes became more frequent as more Teslas were on the road, but they fall on both rising and falling stretches of the price.

![Tesla closing price, with fatal crash dates highlighted in yellow](images/tesla-price-and-crash-dates.png)

**The two stocks took different paths.** Tesla's closing price peaked at $409.97 in November 2021 and stood at $219.96 in November 2023. Lucid's peaked at $58.05 in February 2021 and had fallen to $4.62.

## Limitations

This was a class project, and the models are exercises, not forecasts to rely on.

- **Most crashes are missing from the combined table.** The two sources wrote dates differently (`10/4/2023` and `10/04/2023`), so only crashes from October 10 to December 31 could match, and 14 of the 290 records made it in. The chart above uses all the crash records, but `combined_stocks_death.csv` and the dashboard's crash pages do not.
- **The LSTM models, simulations, and moving averages used prices sorted newest to oldest.** The LSTM tests therefore measure how well the models fit older prices, not how well they predict future ones, and the simulations start from the oldest price.
- **The Tesla LSTM was scored with the Lucid model by mistake,** so the Tesla error in `Tesla-Lucid_Code_V1.ipynb` is not valid.

## Next steps

- Fix the date matching and rerun the crash comparison.
- Sort prices oldest to newest and test the models on the most recent data.
- Add other variables that may explain the stock price, such as interest rates and inflation.

## Files

| File | What it is |
|---|---|
| `Final Project V1.Rmd`, `V2.Rmd`, `V3.Rmd` | R cleaning and exploration |
| `Tesla-Lucid_Code_V1.ipynb` | LSTM models and price simulations for both stocks |
| `Tesla-Lucid_Code_V2.ipynb` | A deeper LSTM for Tesla |
| `Tesla-Lucid_Code_V3.ipynb` | Crash dates, moving averages, and linear regression |
| `Tesla-Lucid Dashboard.pbix` | Power BI dashboard |
| `PowerPoint Slides.pdf` | Presentation |
| `tesla_stock.csv`, `lucid_stock.csv` | Original price data |
| `combine_stocks.csv`, `combined_stocks_death.csv` | Combined tables |

The notebooks also read `combine_stocks3.csv` and `CleanTesla_Deaths.csv`, which are not in this repository, so they won't run from start to finish as they are. Their saved charts and results can still be viewed on GitHub.

## Credits

As noted in our slides, the simulation and moving average code was adapted from Kaggle, and parts of the exploratory analysis and missing-value code came from Carly.
