# Telco Customer Churn Prediction

Predicting which telecom customers are likely to leave, and what the company can do about it.

## About this project

This is a beginner machine learning project. I used the public Telco Customer Churn dataset from Kaggle (7,043 customers, 21 columns) to build a model that flags customers who are likely to churn (leave the company), and I turned the results into a short business memo.

**Tools:** Python, pandas, scikit-learn, SQL (sqlite3), Excel, Power BI, Google Colab

> The dataset is not included in this repository. It can be downloaded from Kaggle: search for "Telco Customer Churn" (file: `WA_Fn-UseC_-Telco-Customer-Churn.csv`).

## What I did

1. **Loaded and explored the data** and found that 27% of customers churn (1,869 of 7,043).
2. **Cleaned the data:** fixed blank values in `TotalCharges` (new customers who had not been billed yet) and converted the column to numbers.
3. **Prepared the data:** converted text columns into numbers (one-hot encoding), removed `customerID`, and split the data into 80% training and 20% test sets.
4. **Trained and compared four models** (see results below).
5. **Checked what drives churn** using the model's coefficients, then confirmed the main patterns directly in the data.
6. **Wrote a business memo** with findings and recommendations (below).
7. **Rebuilt the main results in Excel and Power BI**, and the numbers matched (see below).

## Model results (churners only)

Accuracy alone is misleading here, because 73% of customers stay. A model that always guessed "stays" would be 73% accurate and useless. So I compared **recall** (how many of the real churners the model finds) and **precision** (how many of the customers it flags really churn).

| Model | Accuracy | Recall | Precision |
|---|---|---|---|
| Logistic Regression | 0.82 | 0.60 | 0.68 |
| Random Forest | 0.79 | 0.46 | 0.66 |
| Logistic Regression (balanced) | 0.75 | **0.82** | 0.51 |
| XGBoost (weighted) | 0.77 | 0.72 | 0.55 |

The simple Logistic Regression beat the Random Forest, so a more complex model was not automatically better. Telling Logistic Regression to give extra weight to churners (`class_weight='balanced'`) raised recall from 0.60 to 0.82, at the cost of more false alarms. XGBoost (with extra weight on churners) landed in the middle: recall 0.72, with fewer false alarms than the balanced Logistic Regression. The F1 scores of the three weighted or tuned models are almost tied (about 0.63), so which model is best depends on what a missed churner costs the business compared with an unnecessary retention offer.

## SQL analysis

I also answered follow-up questions with SQL (using Python's built-in `sqlite3`), to find where churn is highest and to check my findings.

- Month-to-month customers with fiber optic churn the most: about 54.6% (2,128 customers), against 32.2% for month-to-month customers with DSL.
- Price alone does not explain it. Fiber customers on two-year contracts pay the most (an average of about 104.57) and churn at only about 7.2%.
- Among month-to-month fiber customers, those without tech support churn at about 57.5%, against about 38.9% with it. For one-year contracts there was no benefit, and for two-year contracts the groups were too small to read much into.
- The first comparison (49.4% without tech support against 22.6% with it) looked bigger than it is, because it mixed contract types. Checking inside each contract separates the effects.
- New customers (under 12 months) churn at 48.3%, against 12.1% for customers with 36 months or more. Almost all new customers are on month-to-month contracts, so the contract type matters even more than tenure.
- Customers paying 80 or more churn at 34%, against 22% for the rest, and the pattern holds inside every contract type (for example 52.0% against 37.0% on month-to-month). But high-paying two-year customers churn at only 5.2%, so the contract matters more than the price.
- The data cannot measure how good the tech support is, and it cannot show cause and effect. I would recommend testing a free tech support trial and checking whether churn falls.

## Excel and Power BI

I rebuilt the main results in Excel (pivot tables and charts) and in a Power BI dashboard with a slicer. The numbers matched my Python and SQL results.

- Month-to-month customers are the biggest group (55% of customers) and churn the most: 42.7%, against 11.3% for one-year and 2.8% for two-year contracts.
- Churn falls as customers stay longer: 48.3% in the first year (0-11 months), and 6.7% after five years (60-72 months).
- The average monthly charge differs little (66.40, 65.05 and 60.77), but the churn gap is big. So price alone does not explain churn.
- These are patterns in the data, not proof of cause.

### Power BI dashboard

![Customer Churn Analysis Dashboard](images/churn_dashboard_updated.png)

The dashboard has:

- **KPI cards:** Total Customers 7,043, Churned Customers 1,869, Churn Rate 27% (26.5% before rounding).
- **Charts:**
  - Customers by Contract Type: 3,875 month-to-month, 1,473 one-year and 1,695 two-year customers.
  - Churn Rate by Contract Type: 42.7%, 11.3% and 2.8%.
  - Churn Rate by Internet Service: Fiber optic 41.9%, DSL 19.0%, No internet 7.4%.
  - Churn Rate by Tenure (Months): 48.3% (0-11), 29.5% (12-23), 22.0% (24-35), 19.5% (36-47), 15.0% (48-59), 6.7% (60-72).
- **Interactive features:** an Internet Service slicer, data labels on all charts, and red used to highlight the highest bar in each chart.
- **Source note:** Kaggle Telco Customer Churn, 7,043 customers.

**DAX measures and columns:**

```dax
Churn Count =
CALCULATE(
    COUNTROWS('WA_Fn-UseC_-Telco-Customer-Churn'),
    'WA_Fn-UseC_-Telco-Customer-Churn'[Churn] = "Yes"
)

Churn Rate by Internet =
DIVIDE(
    CALCULATE(
        COUNTROWS('WA_Fn-UseC_-Telco-Customer-Churn'),
        'WA_Fn-UseC_-Telco-Customer-Churn'[Churn] = "Yes"
    ),
    COUNTROWS('WA_Fn-UseC_-Telco-Customer-Churn')
)
```

The churn rate is a **measure**, not a calculated column. A measure is calculated for each bar's own group when the chart is drawn, while a column is calculated row by row, so it cannot give the right rate for each group. (My first version used a column, and the chart showed values such as 82,158%.)

`Tenure Group` is a calculated column that puts each customer's tenure into a band (0-11, 12-23, 24-35, 36-47, 48-59, 60-72).

### Power BI dashboard, earlier version

All customers: 3,875 month-to-month, 1,695 two-year and 1,473 one-year customers. Churn is 42.7%, 2.8% and 11.3%.

![Power BI dashboard, all customers](images/dashboard_all_customers.png)

Slicer set to Fiber optic: month-to-month churn is 54.6%.

![Power BI dashboard, Fiber optic only](images/dashboard_fiber_optic.png)

### Excel charts

![Churn rate by contract (Excel)](images/churn_rate_by_contract_excel.png)

![Customer share by contract (Excel)](images/customer_share_pie.png)

![Average monthly charge by contract (Excel)](images/avg_monthly_charge_by_contract.png)

---

# Customer Churn: Findings and Recommendations

## 1. The problem

Out of every 100 customers, 27 churn (leave the company). Each customer who leaves takes their monthly income with them. If we can find out who is likely to leave *before* they go, we can offer them a discount and keep them.

## 2. Key findings

- Customers on month-to-month contracts leave far more often than customers on two-year contracts: 42.7% against 2.8%.
- Customers with fiber optic internet leave the most (41.9%), compared with DSL customers (19.0%) and customers with no internet (7.4%).

## 3. Model result

The model finds 82% of the customers who are going to leave. The cost is that some of the customers it flags would have stayed anyway (about half of the flagged customers), so the company gives some discounts that weren't needed. This is acceptable, because losing a customer costs more than a discount.

## 4. Recommendations

1. Offer month-to-month customers a discount for switching to a one- or two-year contract.
2. Find out why fiber optic customers leave, for example by checking their service quality and pricing.
3. Give the retention team a weekly list of customers the model flags as likely to leave, so they can contact them with a discount.

## 5. Estimated impact

If the plan saves just 10% of the customers who would have left, that is about 187 customers kept. At an example value of 65 per month (780 per year) per customer, this protects about 145,860 in yearly income. These numbers are an example to show the scale, and the real value depends on the company's actual prices and costs.
