# Heart Disease Data Visualization Dashboard
An end-to-end data analytics project that analyzes heart disease risk factors and presents insights through an interactive dashboard. This project integrates Python, MySQL, Tableau, and Flask to build a complete data pipeline—from raw data processing to web-based visualization.

The goal is to convert healthcare data into actionable insights that help healthcare professionals, policymakers, and individuals better understand heart disease risk factors.

## Project Overview

Heart disease remains one of the leading causes of mortality worldwide. Factors such as unhealthy lifestyle habits, high cholesterol, high blood pressure, smoking, and lack of physical activity contribute significantly to cardiovascular diseases.

This project analyzes patient health data and visualizes patterns using interactive dashboards. By leveraging modern analytics tools, the system enables users to explore trends and identify high-risk groups.

## Objectives

Analyze heart disease datasets to identify key risk factors

Transform raw healthcare data into structured, queryable datasets

Perform SQL-based analytical queries

Create interactive data visualizations using Tableau

Develop a dashboard for exploring health trends

Integrate the dashboard into a web application using Flask

## Technology Stack
Technology	Purpose
Python	Data processing and ETL pipeline
MySQL	Data storage and SQL analytics
Tableau	Data visualization and dashboards
Flask	Web application for dashboard integration
## System Architecture

The project follows a data pipeline architecture:

Data Collection – Import heart disease dataset from CSV

Data Processing – Clean and normalize data using Python

Database Storage – Store processed data in MySQL

Data Analysis – Perform SQL queries for analytics

Visualization – Build dashboards using Tableau

Web Integration – Embed dashboard in a Flask web application

## Project Structure

```
project/
│
├── data/
│   ├── Heart_new2.csv
│   ├── heart_disease.csv
│   └── load_dataset.py
│
├── database/
│   ├── schema.sql
│   ├── queries.sql
│   └── insert_data.py
│
├── flask_app/
│   ├── app.py
│   └── templates/
│       └── dashboard.html
│
├── docs/
│   └── project_documentation.md
│
├── requirements.txt
└── README.md
```
## Installation & Setup
1️⃣ Prerequisites

Ensure the following tools are installed:

Python 3.10+

MySQL Server

MySQL Workbench

Tableau Desktop / Tableau Public

2️⃣ Install Dependencies
pip install -r requirements.txt
3️⃣ Prepare the Dataset

Run the data preprocessing script:

python data/load_dataset.py --input data/Heart_new2.csv --output data/heart_disease.csv

This step cleans and normalizes the dataset for database insertion.

4️⃣ Create the Database

Open MySQL Workbench and execute:

database/schema.sql

This will create the required database schema and tables.

5️⃣ Insert Data into MySQL
python database/insert_data.py --csv data/heart_disease.csv --truncate

Optional environment variables:

MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=root
MYSQL_DATABASE=heart_disease_dashboard
## Data Analysis (SQL)

The project includes analytical SQL queries such as:

Average cholesterol levels by age group

Heart disease distribution by gender

Identification of high-risk patients

Blood pressure and cholesterol correlation

Run the queries using:

database/queries.sql
## Tableau Visualizations

The Tableau dashboard includes multiple visualizations:

Age vs Heart Disease

Gender vs Disease Distribution

Cholesterol Distribution

Blood Pressure vs Cholesterol

Heart Rate vs Disease

Lifestyle Risk Heatmap

Age Group Risk Comparison

High-Risk Patient Distribution

These visualizations are combined into an interactive dashboard with filters.

## Dashboard Features

The dashboard allows users to:

Explore heart disease patterns

Compare demographic groups

Identify high-risk patient categories

Filter data by medical indicators

Available filters:

Age

Gender

Cholesterol level

Blood pressure

## Tableau Story

The Tableau story presents the analysis through multiple scenes:

Dataset Overview

Age-based Risk Analysis

Lifestyle Risk Factors

Cholesterol Correlation

Preventive Health Insights

## Web Application (Flask)

The project integrates the Tableau dashboard into a Flask web application.

Run the Flask server:

python flask_app/app.py

Open in browser:

http://127.0.0.1:5000/
Configure Tableau Dashboard URL

Set the environment variable with your Tableau dashboard link:

TABLEAU_DASHBOARD_URL="https://public.tableau.com/views/YourWorkbook/MainDashboard"
## Team Members

Team Lead

Sanchi

Members

Shreya
Siddhi
Tanisha

## Project Deliverables

Interactive Tableau Dashboard

Tableau Story Visualization

MySQL Database with Analytical Queries

Flask Web Application Integration

Project Documentation

End-to-End Demonstration
