# HDB Resale Price Analysis

## Project Overview
This project explores Singapore HDB resale transactions from
January 2017 to November 2026.

The analysis examines price trends, differences between towns,
and how prices vary by property age and storey range.

## Tools Used
- Excel, MySQL 

## Data source
https://data.gov.sg/datasets?topics=housing&resultId=d_8b84c4ee58e3cfc0ece0d773c8ca6abc

## Data Preparation
- Checked for missing values and duplicate. Duplicates were kept because the data has no unique ID and they may be separate sales.
- Created a database and raw data table.
- Checked missing values, potential duplicates, numeric values,
  whitespace, and categories.
- Preserved the raw table and created a separate analysis table.
- Added resale date, year, month, price per sqm, and approximate
  property age.


