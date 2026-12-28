# Data Cleaning Log

# 1. Dataset Overview

- Original dataset: 5,819,079 flight records.
- Final cleaned dataset: 5,819,079 flight records.
- Original columns: 31.
- Final columns: 31.
- Dataset year: 2015.

# 2. Cleaning Activities

## 2.1 Data Type Standardization
- Converted origin and destination airport codes to strings to maintain consistent data types.
- This helped standardize airport-code comparisons and lookup operations.

## 2.2 Cancelled and Diverted Flights
- Identified cancelled and diverted flights separately from normal completed flights.
- Created a separate dataset for normal flights by excluding cancelled and diverted records.
- Used normal flights for delay analysis to avoid incorrect delay-rate calculations.

## 2.3 Missing Values
- Investigated missing values across important columns.
- Retained expected missing operational and delay values for cancelled and diverted flights.
- Handled missing delay-cause values for eligible normal flights without treating unavailable values as actual delays.
- Avoided unnecessary deletion of records.

## 2.4 Unmatched Airport Codes
- Compared origin and destination airport codes with the available airport lookup dataset.
- Identified five-digit numeric-looking codes that could not be matched with the provided IATA airport lookup.
- Retained unmatched records instead of deleting or incorrectly mapping them.
- Documented this as a dataset limitation.

## 2.5 Data Validation
- Checked for duplicate records; no duplicate rows were found.
- Checked important time and duration fields for invalid values.
- Verified that elapsed time matched air time plus taxi-out and taxi-in for normal flights.
- Confirmed that distance values were not zero or negative.

## 2.6 Final Dataset Preparation
- Removed temporary investigation columns.
- Preserved the original 31-column structure.
- Exported the cleaned dataset as `flights_cleaned.csv` without the DataFrame index.

# 3. Final Dataset Summary

- Total records retained: 5,819,079.
- Normal completed flights: 5,714,008.
- Cancelled flights: 89,884.
- Diverted flights: 15,187.
- Duplicate records: None found.
- Final columns: 31.

## 4. Important Limitation

Some five-digit numeric-looking airport codes could not be matched with the
available IATA airport lookup. 
These records were retained because their correct airport mapping could not be established using the provided lookup data.
