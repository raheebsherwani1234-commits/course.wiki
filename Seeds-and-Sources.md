* Seeds are local files taht are uploaded to the DWH from DBT
* Work with a seed by adding a csv file to the project folder and then run dbt seed in the terminal to execute it

* Sourse is like giving aliases to actual tables in a YML file.

Use DBT Compile command in terminal to be able to check all connections are working 

Check airbnb/models/sources.yml file to see how the sources works 

* Check source freshness checks: This is code which checks the freshness of the data. Check SOURCES.YML file for code

ALWAYS APPLY SOURCE FRESHNESS ON 3RD PARY SOURCES