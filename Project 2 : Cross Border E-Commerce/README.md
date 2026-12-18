# Project 2 : Leveraged Cross Border E-Commerce Dashboard
###### Dated : 19/12/2026
### Introduction & Explanation of the Project

The second project implemented utilizes the Synthetic Dataset[1] which has 40+ columns and data points ranging from *product category* and *customer segment* to *warehouse choice* and *shipping cost*.

In Addition to these fields - i added the following data points to be used later :

* Forecasted Revenue [2]
* Sales History [3]
* Projected Net Profit Margin [4]
* Return Adjusted Margin [5]
* Revenue Risk [6]

For my Dashboard - I identify 3 main KPIs (Key Performance Identicators) - being Total Logistics Cost, Revenue Risk, Net Projected Profit Margin. The reason being the following :

* Total Logistics Cost : The total logistics cost within the CSV datafile dictates the entire cost of the operation or the OpEx (Operational Expenditure), a KPI for calculating Forecasted Revenue and Profit Margins much later on.

* Revenue Risk : Within the dataset, there is a column field for Return Rate - considering each time a product is returned, the product must be shipped back and logistics in the same situation is also involved - it is a KPI for calculating and tracking the risk of revenue loss due to higher return rates in certain product categories and brands.

* Net Projected Profit Margin : Within the dataset, there are columnar fields for discount, product price and competitor price - along with which, there is a demand next period field - coalecing all the datapoints, we can plot the net projected profit margin and calculate return adjusted margin to account for profit margins after all OpEX is considered into the same. (explained below).

-------
[1] https://www.kaggle.com/datasets/ziya07/cross-border-e-commerce-supply-chain-dataset/data - Cross-Border E-Commerce Supply Chain Dataset

[2] Forecasted Revnue is generally the predicted revenue based off of historical indicators. Within the dataset, since historical sales is given as a field, and we have the demand next period - I calculated Forecasted Revenue as the following : 

                Forecasted Revenue (FCR) = ProductPrice * DemandNextPeriod

on Postgresql : 

`COALESCE("Product_Price"::numeric, 0) * COALESCE("Demand_Next_Period"::numeric, 0)`

[3] Sales History as the name implies - is in this case, calcuated as the product of the product price and the historical sales data, divided by a period of assumed 7 months

                  Sales History = ProductPrice * (Historical Sales / 7)

On Postgresql : 

`DIV(COALESCE("Product_Price"::numeric, 0) * COALESCE("Historical_Sales"::numeric, 0),7.0)`

[4] Projected Net Profit Margin is the projected earnings for a particular organization after subtracting the cost of goods sold (COGS), OpEX, Interest, Depreciation/Amortization, and Taxes from future revenue - considering our dataset, we take Forecasted Revenue to be our future revenue, and we take our OpEX to include marketing spend, shipping cost, and total logistics cost and perform the following calculation : 

              Projected Net Profit Margin = FCR - OpEx

On Postgresql :

`(COALESCE("Product_Price"::numeric, 0) * COALESCE("Demand_Next_Period"::numeric, 0)) - COALESCE("Total_Logistics_Cost"::numeric, 0) - COALESCE("Marketing_Spend"::numeric, 0) - COALESCE("Shipping_Cost"::numeric, 0)`

[5] Return Adjusted Revenue Margin is generally calculated after return rates, COGS and product fulfillment costs are subtracted. In this project, we calculate

              Return Adj Margin = (FCR * Return Rate) - Total Logistics Cost
Considering you generally divide by 100 in the above formula, since our dataset is already in 0.x margins, we directly compute Return Adjusted Margin.

On Postgresql :

`(
  COALESCE("Product_Price"::numeric, 0) * COALESCE("Demand_Next_Period"::numeric, 0) * (1 - COALESCE("Return_Rate"::numeric, 0))
) - COALESCE("Total_Logistics_Cost"::numeric, 0)`

[6] Revenue Risk as mentioned before, is the revenue that is at risk due to customer financial drags. Herein, we compute it as 

            Revenue Risk = productprice * demandnextperiod or FCR
Herein, we consider the supplier reliability column, where when the value is less than 75, we consider it to be a revenue risk to the organization - the bottom 10 brands are grouped together and considered as the final columnar value for revenue at risk.

On Postgresql :

`CASE 
    WHEN COALESCE("Supplier_Reliability"::numeric, 0) < 75 
    THEN COALESCE("Product_Price"::numeric, 0) * COALESCE("Demand_Next_Period"::numeric, 0)
    ELSE 0 
END`
