# Project2_QuantigrationRMA_SQL_Analysis

## Overview

This repository contains the Return Merchandise Authorization (RMA) analysis for **Quantigration**, completed in a Codio MySQL environment for DAD 220 Project Two. It translates relational query results into clear findings for product managers and nontechnical stakeholders, covering return totals across 48 states, return share across nine switch hardware models, and practical data caveats to keep in mind before making operational or product changes.

- **Repository Name:** `Project2_QuantigrationRMA_SQL_Analysis`
- **Organization:** Quantigration
- **Target Audience:** Product Manager and Nontechnical Stakeholders
- **Environment:** Codio (`mysql` CLI)
- **Visibility:** Public GitHub Repository

---

## Key Findings at a Glance

- **State Return Range:** Return counts appear across **48 states**, led by **Massachusetts** with **972 returns** and lowest in **South Carolina** with **702 returns**.
- **Top Hardware Share:** Across **9 switch models**, **Basic Switch 10/100/1000 BaseT 48 port** (`BAS-48-1 C`) accounts for **22.05%** of returns (8,282 returns), followed by **Enterprise Switch 40GigE SFP+ 48 port** (`ENT-48-40F`) at **16.29%** (6,118 returns).
- **Top Two Model Concentration:** Together, `BAS-48-1 C` and `ENT-48-40F` represent **38.34%** of returns in the product breakdown.
- **Volume vs. Quality Caveat:** High return counts reflect raw return volume and share of returns, not defect rates adjusted for total units sold or total customer orders.

---

## Dataset & Relational Structure

The Codio MySQL database links customer records, orders, and RMA entries across three core tables:

- **`Collaborator` to `Orders` to `RMA`:** Joins `Collaborator.CustomerID` to `Orders.CustomerID` and `Orders.OrderID` to `RMA.OrderID` so each return can be grouped by customer `State`.
- **`Orders` to `RMA`:** Joins `Orders.OrderID` to `RMA.OrderID` so each return can be grouped by product `SKU` and `Description`.

---

## Repository Contents

```text
Project2_QuantigrationRMA_SQL_Analysis/
├── README.md                              # Project documentation and stakeholder report
├── Project2_QuantigrationRMA_SQL_Analysis.docx  # Stakeholder report document
├── customers.csv                          # Customer source file in lab workspace
├── orders.csv                             # Orders source file in lab workspace
├── orders_export.csv                      # Additional order export file in lab workspace
├── orders_output.csv                      # Additional order output file in lab workspace
├── rma.csv                                # RMA source file in lab workspace
└── mysqlsampledatabase.sql                # Sample database script in lab workspace
____________________________________________________________________________________________________________

SQL Queries

1. Returns by State

Joins customer, order, and return tables to count total returns per state from highest to lowest:

SELECT c.State, COUNT(r.RMAID) AS TotalReturns
FROM Collaborator c
INNER JOIN Orders o ON c.CustomerID = o.CustomerID
INNER JOIN RMA r ON o.OrderID = r.OrderID
GROUP BY c.State
ORDER BY TotalReturns DESC;


2. Percentage of Returns by Product Type

Calculates return volume and percentage share of total RMA records for each switch model:

SELECT o.SKU,
       o.Description,
       COUNT(r.RMAID) AS ProductReturns,
       ROUND((COUNT(r.RMAID) * 100.0) / (SELECT COUNT(*) FROM RMA), 2) AS ReturnPercentage
FROM Orders o
INNER JOIN RMA r ON o.OrderID = r.OrderID
GROUP BY o.SKU, o.Description
ORDER BY ProductReturns DESC;
