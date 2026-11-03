In dbt, a contract is a feature that enforces rules and guarantees on your model's output schema and data types. By default, dbt creates database tables or views with whatever columns and data types your SQL query produces. When you enable a contract, dbt validates the final model against a defined contract before writing it to your data warehouse.

Contracts guarantee two main things:

Column Name Enforcement: The output table will have the exact column names you specified.

Data Type Enforcement: The output columns will enforce the specified data types (e.g., ensuring a column is always cast as VARCHAR or INT), causing the run to fail if a data type mismatch occurs. CHECK SCHEMA.YML FOR CODE 

Generic Custom Tests:

creat custom tests like below:

{% test positive_values(model, column_name) %}
SELECT * FROM {{ model }} WHERE {{ column_name }} <= 0
{% endtest %}

Then reference in the schema.yml file like so:

    - name: minimum_nights
        data_tests:
          - positive_values

