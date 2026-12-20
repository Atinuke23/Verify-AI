# Verify AI — Dataset Documentation

## 1. Dataset Overview

### 1.1 Description

The Verify AI reference dataset is a collection of cosmetic and skincare product records designed to support the development of an evidence-based product information and authenticity assessment system.

The dataset provides reference information that can be compared against details extracted from product packaging submitted by users.

### 1.2 Dataset Statistics

| Attribute | Description |
|---|---|
| Dataset name | Verify AI Cosmetics Reference Dataset |
| Product category | Cosmetics and skincare |
| Total records | 149 |
| Total columns | 19 |
| Primary external data source | Open Beauty Facts |
| Additional data sources | Manually collected product information and other product references |
| Data format | CSV |
| Cleaning environment | Python / Google Colab |
| Current verification status | Pending for all records |

### 1.3 Intended Use

The dataset is intended to serve as a reference database for comparing product information, including brand names, product names, barcodes, product sizes, and other available product attributes.

A matching database record is not, by itself, proof that a physical product is genuine. Verification decisions must consider additional evidence, including reliable manufacturer information, regulatory records, and consistency between submitted product packaging and trusted reference sources.
