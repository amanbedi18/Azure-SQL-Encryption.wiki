# Azure SQL Encryption Wiki

Automation script for implementing Azure SQL Always encrypted feature on SQL Table Columns.

## Prerequisits

1. Azure key vault for storing column master key.
2. Azure SQL Server hosting Azure SQL Database with multiple tables.
3. Azure PowerShell with SqlServer module installed.

## Executing the PowerShell script

### 1. Modify configuration file json

* The **SqlDbs** object is an array of each object having **Name** and **Tables** array.
* Add as many objects to the array as the number of databases.
* Each object has the name property for the name of the database and tables array having name of the object representing the table column to be encrypted.

### 2. Configure PowerShell script arguments and execute






