# SQL | Portfolio & Debt Negotiation Analytics

SQL-based data analysis project focused on customer portfolios, debt negotiation, delinquency, financial risk, and operational performance using MySQL.

## Overview

This project was developed to simulate a debt collection and negotiation environment using a fictional database containing customer, contract, debt, and negotiation information.

The solution applies SQL queries and analytical techniques to extract insights, calculate financial indicators, identify delinquency patterns, assess portfolio risk, and evaluate operational performance.

## Architecture

MySQL Database  
↓  
Data Querying & Extraction (SQL)  
↓  
Data Processing & KPI Calculation  
↓  
Portfolio & Risk Analysis  
↓  
Rankings, Analytical Views & Executive Dashboard

## Technologies

- MySQL
- SQL
- Git
- GitHub

## Database Structure

The main table, `base_negociacao_BULGARELLI`, contains information about:

- Customers
- Contracts
- Loan types
- Outstanding debt amounts
- Financial risk balances
- Days past due
- Overdue installments
- Contact attempts
- Negotiation statuses
- Customer service channels
- Responsible employees
- Inclusion and update dates
- Risk and propensity indicators

All data is fictional and was created exclusively for educational and portfolio demonstration purposes.

## Analytics & Reports

The project includes analytical queries covering:

- Total number of customers and contracts
- Total outstanding debt
- Total overdue amounts
- Overall financial risk exposure
- Number of delinquent customers
- Average debt value
- Highest outstanding debt
- Average days past due
- Total contact attempts
- Delinquency by loan type
- Negotiation status distribution
- Customer service channel analysis
- Employee performance analysis
- Top debtors ranking
- Delinquency aging distribution
- Installment analysis
- High-risk customer identification
- Customers with repeated contact attempts and no successful negotiation

## SQL Techniques

The project applies several SQL features and analytical techniques:

- `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`
- `CASE` statements
- Aggregate functions: `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()`
- `ROUND()` for numerical formatting
- `RANK()` for analytical rankings
- `WITH` / Common Table Expressions (CTEs)
- `CREATE VIEW` for reusable analytical queries
- Filtering and data classification
- Percentage calculations
- Financial and operational KPI calculations

## Dashboard & KPIs

The project includes a general KPI dashboard designed to provide an overview of portfolio performance through indicators such as:

- Customers
- Contracts
- Outstanding debt
- Financial risk exposure
- Delinquency
- Overdue installments
- Days past due
- Contact attempts

## Key Features

- Customer portfolio segmentation
- Financial risk classification using CTEs
- Analytical views for delinquent customers
- Ranking of highest-debt customers
- Portfolio performance indicators
- Debt aging analysis
- Operational performance monitoring
- Identification of customers with high contact frequency and no negotiation outcome

## Project Goals

- Develop practical SQL skills through a realistic business scenario.
- Transform raw data into meaningful business indicators.
- Analyze delinquency and financial risk.
- Identify patterns in debt negotiation and customer interactions.
- Apply SQL analytical functions to support data-driven decisions.
- Simulate operational analytics commonly used in corporate environments.

## Data Disclaimer

All data used in this project is fictional and was created exclusively for learning, technical demonstration, and portfolio development purposes.

---

**SQL | Data Analytics | Portfolio Intelligence | Financial Risk Analysis**
