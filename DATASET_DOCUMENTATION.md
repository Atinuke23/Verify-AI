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
## 2. Data Sources and Collection Methods

### 2.1 Primary Data Source: Open Beauty Facts

Open Beauty Facts (OBF) served as the primary source for collecting the 149 cosmetic and skincare product records in the Verify AI reference dataset.

Product information was primarily obtained from Open Beauty Facts product pages and its API, using available product records and barcode identifiers.

The following attributes were collected where available:

- Product name
- Brand
- Category
- Barcode
- Product quantity or size
- Countries associated with the product
- Product packaging images
- Product page URLs

**Source:** [Open Beauty Facts](https://world.openbeautyfacts.org/)

### 2.2 Manual Data Entry and Standardization

Although Open Beauty Facts was the primary collection source, some information was manually entered, corrected, or standardized during dataset preparation.

This included:
- Manually entering information for selected product records.
- Standardizing brand names and product categories.
- Correcting inconsistent product size formats.
- Reviewing product names and other attributes where API information was incomplete.

Manually entered or standardized values should not automatically be interpreted as independently verified. Their original values and available source information were retained where possible to support traceability.

### 2.3 Additional Reference Sources

Additional product information may be obtained from independent sources to address gaps in the primary dataset.

Potential sources include:

- Official brand and manufacturer websites.
- The National Agency for Food and Drug Administration and Control (NAFDAC) database for applicable Nigerian product registration information.
- GS1 resources for relevant product identifier information.

These sources serve different purposes and should not be treated as interchangeable.

### 2.4 Source Reliability and Attribution

Information in the dataset may have different levels of reliability depending on its origin.

An Open Beauty Facts record is a product information reference, not proof of authenticity. Similarly, manually entered information and information found on third-party websites require appropriate supporting evidence.

Where possible, the source of each important product attribute should be recorded so that future verification processes can assess the reliability of the information.
A matching database record is not, by itself, proof that a physical product is genuine. Verification decisions must consider additional evidence, including reliable manufacturer information, regulatory records, and consistency between submitted product packaging and trusted reference sources.
The dataset is intended to serve as a reference database for comparing product information, including brand names, product names, barcodes, product sizes, and other available product attributes.

A matching database record is not, by itself, proof that a physical product is genuine. Verification decisions must consider additional evidence, including reliable manufacturer information, regulatory records, and consistency between submitted product packaging and trusted reference sources.


