# AI Financial Analysis with Gemini

A sequential role-based LLM workflow built in Python, using Gemini and historical daily financial statistics. Three roles interpret performance, assess historical risk and consolidate a report. This is not an autonomous agent or investment recommendation.

## Run
- Dataset: [S&P 500 Stock Data](https://www.kaggle.com/datasets/camnugent/sandp500). Download or attach `all_stocks_5yr.csv`. Full data is not included.
- Install: `pip install -r requirements.txt`
- Open the English notebook. Default `RUN_LIVE=False` means no API key or model calls are needed. Archived reports from the original successful Colab run are included.
- For live execution set `RUN_LIVE=True`, enable internet and provide your own `GEMINI_API_KEY` via Colab/Kaggle Secrets or environment. The model consumes API quota; free access depends on account eligibility.

## Validation and limitations
Historical analysis of AAPL, AMZN and MSFT, 2013–2018. Pandas calculations are the quantitative source, LLMs interpret them. Outputs require validation. Price returns omit separately accounted dividends, fees and taxes; adjustments and corporate actions may affect comparisons. No new model is trained.
