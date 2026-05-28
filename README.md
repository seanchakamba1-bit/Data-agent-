# Data-agent-
Retail Sales Strategic Insights Agent 🛍️

## Project Objective
The goal of this project was to build a fully functional Data Agent on Databricks capable of translating complex retail sales data into plain-language business insights. The agent is designed to serve as a virtual analyst for a CEO or Store Manager, allowing them to ask business questions and receive data-backed answers without needing to write SQL code.

## Tools Used
Platform: Databricks

Data Processing: PySpark & SQL

AI Framework: Mosaic AI Agent Framework / AI Playground

Version Control: GitHub

Data Format: CSV

## Dataset Overview
The agent is powered by the retail_sales_data table, which contains 1,000 transactions.
Key columns analyzed include:

Transaction ID, Date, Customer ID

Gender & Age (Customer Demographics)

Product Category (Beauty, Clothing, Electronics)

Quantity, Price per Unit, and Total Amount (Sales Metrics)

## Steps Followed
Upload: Imported the retail sales CSV into Databricks.

Review: Analyzed the schema and summary statistics using df.describe().

Prepare: Registered the data as a formal table named retail_sales_data with detailed column descriptions.

Create: Built the Data Agent and connected it to the prepared table.

Instruct: Wrote original, detailed system instructions to define the agent's role, tone, and logic.

Test: Exercised the agent with 10 diverse business questions (ranging from simple to complex).

Validate: Independently verified 3 agent answers using manual SQL queries to ensure accuracy.

Document: Compiled all screenshots and findings into a comprehensive project report.

Publish: Pushed the documentation and dataset to GitHub.

## Agent Instructions
To ensure the agent provided professional and accurate insights, the following custom instructions were implemented:

Role: Senior Data Analyst reporting to the CEO.

Logic: Automated age grouping (Gen Z, Millennials, Gen X, Boomers) for better demographic segmentation.

Guardrails: Strict "Zero Fabrication" policy—the agent is instructed to admit when data is missing rather than guessing.

Format: All answers must follow a "Bottom Line Up Front" (BLUF) structure.

## Sample Questions Tested
"Which product category generated the highest total revenue?"

"What is the average spend for customers in the 'Millennial' age bracket?"

"Identify the top 3 most valuable customers by total spend."

"Are there any seasonal spikes in sales for the Clothing category?"

## Key Insights
High-Value Drivers: Electronics emerged as the primary revenue driver, despite having lower transaction volumes than Beauty products.

Demographic Trends: There is a significant correlation between the Gen Z demographic and the high volume of Beauty product purchases.

Opportunity: Clothing sales showed consistency but lagged in average transaction value compared to Electronics.

## Conclusion
The project successfully demonstrates the power of AI Agents in democratizing data access. By connecting a Large Language Model (LLM) to a structured SQL table, we removed the technical barrier between raw data and business decision-making. The most challenging part of the build was refining the system instructions to ensure the agent handled ambiguous queries with professional curiosity rather than making assumptions.
