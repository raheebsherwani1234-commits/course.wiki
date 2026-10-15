Explanation on how models can be stored and managed in the DWH.

4 Types of Materialisations:

1. View: Default way of storing. Should be used only if you want lightweight representation. DONT USE if read from several times. E.G loading data from raw tables inpreparation for next cleansing process. So SCR.

2. Table: Use if read from model repeatedly. Dont use if using as single use models or incremental loads

3. Incremental (Table Appends) or Fact Tables: Use for Fact tables or appends to table. Do not use for updating historical records: Refer to table in VS CODE Airbnb\models\fct\fct_reviews.sql

 Incremental Strategies - 
  * Append - Simplest but no duplicate checks
  * Merge - No duplicates, updates existing records, Slower and requires unique key
  * delete / insert - Works on DWH with no merge support, two operations requires unique key

VERY IMPORTANT: Run this code to see or debug CTE's -- code .\target\run\airbnb\models\dim\dim_listings_cleansed.sql           



Fact Table: The actions and numbers (e.g., Sales, Clicks, Sign-ups, Revenue).

Dimension Table: The nouns and descriptions (e.g., Customers, Products, Locations, Dates).

dbt run --full-refresh refreshes the whole table 

detailed query breakdown of incremental load:

