
# Airline Data Analysis Using SQL

## Overview

This repository demonstrates a structured analysis of airline data using relational database design and SQL. The work focuses on transforming raw operational data into meaningful insights related to revenue, customer behavior, and route trends.

It reflects how SQL is used in real-world analytics environments such as aviation, travel platforms, and logistics systems.

## Objectives

Design a relational airline database

Analyze structured data using SQL

Generate insights on revenue and passenger behavior

Apply advanced SQL concepts in a practical setting

Understand database performance optimization

## Tools & Technologies

Database: MySQL

Language: SQL

Concepts Used:

Joins and subqueries

Aggregations and grouping

Window functions

Views and stored procedures

Indexing and optimization

 ## Database Schema

The database consists of four primary tables:

1. Customer

Stores passenger demographic details such as customer ID, name, gender, and date of birth.

2. Ticket Details

Contains booking-level data including travel class, airline brand, ticket quantity, and pricing information.

3. Passengers on Flights

Captures travel records including routes, aircraft details, departure/arrival locations, and travel dates.

4. Routes

Stores route metadata such as origin and destination airports, aircraft IDs, and travel distance.

The schema follows normalization principles to maintain data integrity and relational consistency.

 ## Key Analysis Performed
Revenue Insights

Revenue distribution across travel classes

Contribution of premium ticket categories

Customer-level spending analysis

Customer Behavior

Passenger segmentation

Frequent traveler identification

Airline preference trends

Travel Patterns

Comparison across travel classes

Long-distance route analysis

Route usage patterns

## Advanced SQL Features

This analysis includes several advanced SQL implementations:

Window functions for comparative analysis

Views for reusable reporting

Stored procedures for dynamic filtering

ROLLUP aggregations for hierarchical summaries

Indexing for query performance improvement

## Performance Optimization

Indexes were applied to frequently queried columns to improve performance. Query execution plans were analyzed using EXPLAIN statements to ensure efficient query execution.

This reflects real-world database practices where scalability and performance are critical.

## Key Takeaways

Premium travel classes contribute significantly to revenue

Aggregated analysis helps identify high-value customers

Long-distance routes offer pricing optimization opportunities

Proper indexing enhances query performance

## Future Enhancements

Potential improvements include:

Building a Power BI or Tableau dashboard

Adding Python-based analytics

Deploying the database on cloud platforms (AWS RDS)

Performing predictive demand forecasting

Using real-world datasets for deeper insights

## Skills Demonstrated

Relational database design

SQL querying and optimization

Business-oriented data analysis

Performance tuning

Analytical problem solving


## Contact

If you'd like to collaborate or discuss data analytics opportunities, feel free to connect.
