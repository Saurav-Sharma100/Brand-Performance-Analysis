# Brand Performance Analysis Dashboard

## Project Summary

An enterprise-style Power BI solution developed to analyze brand performance, product pricing, discount strategies, and profitability within the apparel retail sector. The project integrates Azure SQL Database, Power Query, DAX calculated columns, and custom Power BI visuals to provide an interactive reporting solution that supports pricing analysis and brand performance evaluation.

---

# Dashboard Preview

> *<img width="1415" height="754" alt="Image" src="https://github.com/user-attachments/assets/d631cb24-d486-4163-b8f9-d8971c7d98d4" />*

---

# Project Snapshot

| Category | Details |
|----------|---------|
| **Project Type** | Business Intelligence Solution |
| **Tool** | Microsoft Power BI |
| **Domain** | Retail & E-commerce Analytics |
| **Primary Data Source** | Azure SQL Database |
| **Data Preparation** | Power Query |
| **Data Modelling** | Relational Data Model |
| **Language** | SQL & DAX |
| **Dashboard Pages** | 2 |
| **Cloud Platform** | Microsoft Azure |
| **Primary Analysis** | Brand Performance, Pricing & Profitability |

---

# Project Overview

Retail businesses continually monitor pricing strategies, discounts, product assortment, and profitability to remain competitive. Understanding how different brands perform across these metrics enables decision-makers to optimize pricing, improve promotional campaigns, and evaluate product portfolios more effectively.

This project demonstrates the development of an interactive Power BI dashboard using Azure SQL Database as the primary cloud data source. The solution combines Power Query transformations, DAX calculated columns, and interactive visualizations to analyze brand performance, pricing behaviour, discount trends, and product variety within a centralized reporting environment.

---

# Business Problem

Retail organizations require visibility into brand-level performance to evaluate pricing strategies, discount effectiveness, and product assortment. Working directly with raw transactional data makes it difficult to compare brands or identify opportunities for improving sales performance and pricing decisions.

The objective of this project was to develop a centralized reporting solution capable of comparing multiple brands across pricing, discount, and profitability metrics while presenting the information through an interactive and business-friendly dashboard.

---

# Project Objectives

- Build a brand performance dashboard using Power BI.
- Connect Power BI to Azure SQL Database as the primary data source.
- Analyze brand pricing and discount strategies.
- Compare product assortment across different brands.
- Evaluate profitability using calculated business metrics.
- Deliver an interactive reporting solution for retail decision-making.

---

# Tools & Technologies

| Tool | Purpose |
|------|----------|
| **Microsoft Azure SQL Database** | Cloud Database |
| **Power BI Desktop** | Dashboard Development |
| **Power BI Service** | Report Publishing & Sharing |
| **Power Query** | Data Cleaning & Transformation |
| **DAX** | Business Calculations |
| **SQL** | Cloud Data Management |

---

# Dataset Overview

The dashboard is built using apparel retail data stored within an Azure SQL Database.

The dataset contains information related to:

- Brands
- Product titles
- Marked prices
- Sales prices
- Discount percentages
- Profit percentages
- Cost prices

The dataset enables comparative analysis of pricing strategies, product assortment, discounts, and profitability across multiple brands.

---

# Data Preparation (Power Query)

Power Query was used to clean and prepare the dataset after importing it from Azure SQL Database.

The preparation process included:

- Importing data from Azure SQL Database.
- Converting pricing columns to appropriate numeric data types.
- Removing records containing missing sales prices.
- Estimating missing marked prices when original prices were unavailable.
- Creating temporary calculation columns to support data preparation.
- Removing intermediate columns after the required calculations were completed.
- Renaming business fields to improve report readability.
- Reordering columns to create a clean reporting dataset.

Performing these transformations before modelling improves data quality while keeping the reporting model simple and efficient.

---

# Data Model

The report is built using a streamlined relational model centred around the **Tshirt** table, which contains all information required for pricing and brand performance analysis.

Rather than performing business calculations directly within report visuals, calculated columns were created to enrich the dataset before visualization. This approach improves report readability while allowing pricing and profitability metrics to be reused consistently across multiple visuals.

### Calculated Columns

#### Discount %

```DAX
Discount % =
DIVIDE(
    Tshirt[Marked Price] - Tshirt[Sales Price],
    Tshirt[Marked Price]
) * 100
```

Calculates the percentage discount offered on each product by comparing the marked price with the final sales price.

---

#### Profit %

```DAX
Profit % =
RANDBETWEEN(2,17)
```

Generates a simulated profit percentage for each product, allowing profitability-based analysis within the dashboard. This calculated column is intended for analytical demonstration where actual profit margin data is not available.

---

#### Cost Price

```DAX
Cost price =
DIVIDE(
    100 * Tshirt[Sales Price],
    100 * Tshirt[Profit %]
)
```

Estimates the cost price using the sales price and the simulated profit percentage, enabling comparative pricing and profitability analysis throughout the report.

---

# Report Features

## Azure SQL Database Integration

The report connects directly to **Azure SQL Database**, demonstrating how Power BI can integrate with Microsoft's cloud database platform to support centralized and scalable reporting. Using Azure SQL enables the dashboard to retrieve structured data from a managed cloud environment while supporting enterprise reporting practices.

---

## Power Query Data Cleaning

Power Query was used to improve the quality of the dataset before loading it into the Power BI model.

The data preparation process included:

- Converting pricing fields to appropriate numeric data types.
- Removing records with missing sales prices.
- Estimating missing marked prices using temporary calculation columns.
- Renaming business fields for improved readability.
- Removing intermediate columns used during the transformation process.

Preparing the data before modelling improves report reliability while reducing unnecessary complexity within report calculations.

---

## Azure Cloud Reporting

By storing the dataset within Azure SQL Database and connecting Power BI directly to the cloud database, the solution demonstrates a cloud-based Business Intelligence workflow that separates data storage from report development.

This architecture provides greater scalability while simplifying report maintenance and future data updates.

---

## Custom AppSource Visuals

The report incorporates custom visuals sourced through **Power BI AppSource** to enhance dashboard presentation and improve the user experience.

Using AppSource visuals extends the standard Power BI visualization library, allowing the report to present information in a more engaging and business-friendly format while maintaining interactivity.

### Business Value

- Improves dashboard presentation.
- Enhances user engagement.
- Expands visualization capabilities beyond standard Power BI visuals.
- Supports more effective communication of business information.

---

## Power BI Service Publishing

After report development was completed, the solution was published to the **Power BI Service** and shared through a dedicated Power BI App.

Publishing through Power BI Apps enables organizations to distribute reports to business users while maintaining centralized management and controlled access to reporting content.

---

# Dashboard Walkthrough

## 1. Brands

> *<img width="1415" height="754" alt="Image" src="https://github.com/user-attachments/assets/d631cb24-d486-4163-b8f9-d8971c7d98d4" />*

The **Brands** page serves as the primary landing page of the report, allowing users to explore available brands before navigating to detailed brand-level analysis. The page provides a clean entry point into the dashboard while supporting interactive exploration of the product portfolio.

### Business Value

- Provides an organized overview of available brands.
- Simplifies navigation throughout the report.
- Enables users to focus on individual brands for further analysis.
- Creates a user-friendly starting point for brand performance reporting.

---

## 2. Details

> *<img width="1414" height="751" alt="Image" src="https://github.com/user-attachments/assets/d2678994-6c9e-422c-942a-b2d788030185" />*

The **Details** page provides a comprehensive comparison of brand performance through multiple pricing and profitability metrics.

The page enables users to analyze:

- Top 5 brands by average discount percentage.
- Top 5 brands by product variety.
- Top 5 brands by average sales price.
- Top 5 brands by average profit percentage.
- Bottom 5 brands by average profit percentage.

Interactive visuals allow users to compare brands from multiple business perspectives while supporting pricing analysis and product portfolio evaluation.

### Business Value

- Supports brand performance evaluation.
- Highlights pricing and discount strategies.
- Enables comparison of product variety across brands.
- Assists decision-makers in evaluating pricing effectiveness and profitability.

---

# Key Business Insights

The dashboard provides a centralized view of brand performance by combining pricing metrics, discount analysis, profitability indicators, and product assortment into a single reporting solution.

Key analytical capabilities include:

- Comparing pricing strategies across multiple brands.
- Measuring discount percentages offered by each brand.
- Evaluating product assortment through variety counts.
- Comparing average sales prices between brands.
- Identifying brands with the highest and lowest profitability percentages.
- Supporting interactive brand-level performance analysis through custom visuals.

By combining these analytical capabilities, the report enables business users to better understand pricing behaviour and product performance across the retail portfolio.

---

# Business Recommendations

The dashboard provides several analytical capabilities that can support retail decision-making.

- Monitor brand discount strategies to identify opportunities for improving pricing effectiveness.
- Compare product variety across brands to evaluate portfolio diversification.
- Review brands with consistently lower profitability to identify opportunities for pricing optimization.
- Analyze average sales prices alongside discount percentages when planning promotional campaigns.
- Continue leveraging Azure SQL Database as a centralized cloud data source for scalable retail reporting.
- Use Power BI Apps to distribute reports consistently across business users.

These recommendations help organizations improve pricing strategies while supporting better retail performance analysis.

---

# Technical Highlights

This project demonstrates several cloud-based Business Intelligence concepts commonly used in enterprise reporting.

- Connected Power BI directly to **Azure SQL Database**.
- Performed data cleaning and transformation using **Power Query**.
- Improved data quality by handling missing pricing information before modelling.
- Created calculated columns for discount analysis, profitability estimation, and cost price calculations.
- Designed interactive brand comparison dashboards using multiple visualization techniques.
- Extended report functionality using custom visuals from **Power BI AppSource**.
- Published the completed report to the **Power BI Service**.
- Distributed reports through a dedicated **Power BI App** for centralized access.

---

# Skills Demonstrated

This project demonstrates practical Business Intelligence, cloud analytics, and Power BI development skills, including:

### Cloud Analytics

- Microsoft Azure SQL Database
- Cloud database connectivity
- SQL-based reporting
- Cloud reporting architecture

### Data Preparation

- Power Query
- Data cleaning
- Data transformation
- Missing value handling
- Business dataset preparation

### Data Modelling

- Relational data modelling
- Calculated columns
- Pricing calculations
- Business modelling

### DAX

- DIVIDE()
- RANDBETWEEN()

### Dashboard Development

- KPI reporting
- Multi-page dashboard design
- Interactive filtering
- Custom AppSource visuals
- Brand performance reporting
- Pricing analysis

### Business Analysis

- Brand performance analysis
- Pricing strategy evaluation
- Discount analysis
- Product assortment analysis
- Retail analytics
- Profitability analysis

---

# Conclusion

This project demonstrates the development of a cloud-based retail analytics solution by integrating Azure SQL Database, Power Query, DAX, and Power BI into a centralized reporting environment. The dashboard enables users to compare brand performance, evaluate pricing strategies, analyze discount behaviour, and explore product assortment through interactive visualizations.

Beyond dashboard development, the project showcases practical cloud Business Intelligence practices by combining Azure-based data storage, data preparation, calculated business metrics, custom Power BI visuals, and report distribution through the Power BI Service. Together, these components demonstrate the development of a scalable reporting solution that supports informed decision-making within a retail environment.
