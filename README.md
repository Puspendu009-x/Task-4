SQL Employee Data Analysis
This project demonstrates a simple SQL workflow: creating a database, populating it with data, and running an analytical query.

📂 File Descriptions
Create_Table.sql: Sets up the database and defines the structure for the employees table.

Employees.csv: Contains the raw data for the employees that will be loaded into the table.

Application.sql: An analytical query that groups employees by their manager, calculates salary totals and averages, and filters the results to show only high-payroll managers.

full_table.png: An image showing the complete employee dataset after import.

Queried_table.png: An image showing the final result after running the analytical query.

🚀 Execution Order
For the process to work correctly, you must run the files in this specific order:

Run Create_Table.sql to create the database and the empty employees table.

Import Employees.csv into the employees table using a data import tool.

Run Application.sql to perform the final analysis and get the result.

📊 Results
First, the raw data is loaded into the table, as shown in the full table image.

After running the analysis script, the final output shows aggregated data for managers whose teams have a total salary greater than $200,000.