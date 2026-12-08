# Real Estate Price Prediction Platform

A team project that estimates property prices from housing data, scores each property as an investment, and presents the market in Power BI and Streamlit dashboards.

## What it does

- Cleans and merges the property data, then adds location and size features.
- Trains regression models to predict sale price, with every run tracked in MLflow.
- Scores properties as investments and ranks neighborhoods by return.
- Presents the market in a Power BI dashboard and a Streamlit valuation dashboard.

## Pipeline

1. Load `train.csv` and `test.csv`, merge them, drop duplicates and clean missing values.
2. Add features: average and median price per neighborhood, neighborhood price rank, relative price to the neighborhood, `total_area` (living area plus basement plus garage), `age_of_house` and `quality_score` (overall quality times overall condition).
3. Train three models on 14 features: Linear Regression, Random Forest and Gradient Boosting.
4. Log parameters, metrics and artifacts to MLflow under the experiment `Property_Price_Prediction`, register the best model as `Property_Price_Model` and promote the best version to Production.
5. Investment score per property: 0.4 times the ratio of predicted price to neighborhood average, plus 0.3 times normalized quality, plus 0.3 times normalized age, scaled to 100. Bands: 80 to 100 excellent, 60 to 79 good, 40 to 59 moderate, below 40 high risk.
6. Dynamic pricing helper: raise the price 10 percent when the demand index is above 1.2, cut it 10 percent below 0.8.
7. Streamlit dashboard for single property valuation, Power BI dashboards for the market view.

## Model results from the notebook

The notebook splits the cleaned data with `train_test_split` and reports these numbers on the test part:

| Model | MAE | RMSE | R2 |
| --- | --- | --- | --- |
| Linear Regression | 18,023 | 29,041 | 0.890 |
| Random Forest | 8,075 | 16,750 | 0.963 |
| Gradient Boosting | 5,430 | 10,169 | 0.987 |

Gradient Boosting came out best in that run, and it is the version the notebook registers in MLflow and promotes to Production. These numbers come from one split of the data, so they say how the pipeline behaves, not how it would score on a fresh dataset.

Top features from the Random Forest: `total_area` 0.51, `overallqual` 0.23, `relative_price_to_neighborhood` 0.11, `neighborhood_price_rank` 0.09.

Market findings from the two reports:

- Average sale price rose to about 174,000 dollars by 2007, fell to about 170,000 in 2008 and recovered to about 172,000 in 2009.
- Sales averaged about 600 a year from 2006 to 2009, then dropped to about 350 in 2010.
- NAmes had the most sales, about 300. Blueste had the highest price per square meter, about 220 dollars.
- 1Story homes are about half of all sales, 2Story about 30 percent.
- Low density residential zoning accounts for about 402 million dollars of sales value, medium density about 67 million.

## What is in the repo

| Path | What it is |
| --- | --- |
| `RealEstate_Price_Prediction.ipynb` | Cleaning, feature engineering, the three models, MLflow tracking, investment scoring and the Streamlit dashboard |
| `Real_State_Dashboards.pbix` | The Power BI dashboard file |
| `docs/RealEstate_Presentation.pptx` | The investor presentation |
| `docs/Market_Intelligence_Report.docx` | Market report: price trends, sales activity, neighborhood density, housing types, price per square meter |
| `docs/Investment_Opportunity_and_Comparative_Market_Report.docx` | Investment report: size against price, ROI per neighborhood, zoning, housing styles |
| `images/Market_Intelligence_Report_Screen.png` | The market report as a dashboard screen |
| `images/Investment_Opportunity_and_Comparative_Market_Screen.png` | The investment report as a dashboard screen |
| `images/Image_1_in_BI.png`, `images/Image_2_in_BI.png` | Power BI dashboard screenshots |

## How to run it

Open `RealEstate_Price_Prediction.ipynb` in Colab or Jupyter, install MLflow (`pip install mlflow`), put `train.csv` and `test.csv` next to the notebook or fix the paths in the load cell, and run the cells in order. The Streamlit dashboard is the last cell of the notebook: save that cell as `app.py` and run `streamlit run app.py`.

## Credits

Team project. Market intelligence dashboard, ROI analysis and the investor deck: Badr Ahmed and Hazem Mahmoud. Data cleaning, feature engineering and the Power BI market overview: Mahmoud Khamis and Ahmed Omar. Regression models, MLflow tracking, investment scoring and the Streamlit valuation tool: Rahaf Ehab and Rana Yasser.

A teammate's copy of the same project is at [Haz3m-m7hmoud/Real-Estate-Price-Prediction](https://github.com/Haz3m-m7hmoud/Real-Estate-Price-Prediction).
