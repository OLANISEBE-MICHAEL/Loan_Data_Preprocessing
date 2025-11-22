# Loan Data Preprocessing with NumPy

A comprehensive data preprocessing pipeline that transforms raw loan application data into a clean, machine learning-ready dataset using NumPy.

## Project Overview

This project processes 10,000+ loan records from a lending platform, handling missing values, converting categorical variables, and performing currency conversions to prepare data for predictive modeling.

## Dataset

- **Source**: Loan application data (CSV format)
- **Records**: 10,000 loan applications
- **Original Features**: 14 columns (mix of categorical and numerical data)
- **Final Features**: 17 columns (fully numerical, ML-ready)
- **Initial Missing Values**: 88,019
- **Final Missing Values**: 0

## Features

### Data Cleaning
- Handled 88,019 missing values across multiple columns
- Implemented strategic imputation using statistical measures
- Removed duplicate and irrelevant columns

### Feature Engineering
- Converted 8 categorical string columns to numerical representations
- Created geographical regions from US state data
- Mapped loan grades to numerical scale (A1-G5 → 1-36)
- Binary encoding for loan status and verification

### Currency Conversion
- Integrated monthly EUR-USD exchange rate data
- Created dual currency columns (USD and EUR) for all monetary values
- Maintained exchange rate column for reference

### Data Transformations
- Issue dates: "MMM-YY" → numerical months (1-12)
- Loan status → binary (0 = default/charged off, 1 = current/paid)
- Term: "XX months" → numerical values (36 or 60)
- Verification status → binary (0 = not verified, 1 = verified)
- US States → 5 regions (0-4)

## Technologies Used

- **Python 3.x**
- **NumPy** - Array operations and numerical computing
- **Jupyter Notebook** - Interactive development
- **CSV Processing** - Data import/export

## Key Techniques

- Missing data imputation
- Categorical encoding
- String manipulation with NumPy
- Array indexing and slicing
- Data type conversions
- Statistical aggregations
- Checkpoint system for data versioning

## Project Structure
```
loan-data-preprocessing/
│
├── preprocess_data.ipynb          # Main preprocessing notebook
├── loan-data.csv                   # Original dataset (not included)
├── EUR-USD.csv                     # Exchange rate data
├── loan-data-preprocessed.csv      # Final clean dataset
├── checkpoint-strings.npz          # String data checkpoint
├── checkpoint-numeric.npz          # Numeric data checkpoint
└── README.md                       # This file
```

## How to Run

1. Clone this repository
```bash
git clone https://github.com/OLANISEBE-MICHAEL/loan-data-preprocessing.git
cd loan-data-preprocessing
```

2. Install required packages
```bash
pip install numpy jupyter
```

3. Launch Jupyter Notebook
```bash
jupyter notebook preprocess_data.ipynb
```

4. Run all cells to execute the preprocessing pipeline

## Results

- **Data Quality**: Achieved 100% data completeness (zero missing values)
- **Feature Count**: Expanded from 14 to 17 features with better ML compatibility
- **Categorical Variables**: Successfully converted 8 string columns to numerical format
- **Currency Coverage**: Added EUR equivalents for all USD monetary columns
- **Data Integrity**: Maintained referential integrity throughout transformations

## Skills Demonstrated

- Data wrangling and cleaning
- Feature engineering
- NumPy array manipulation
- Missing data handling
- Statistical imputation
- Categorical encoding
- Data validation
- Documentation and checkpointing

## Future Improvements

- Automate exchange rate API integration
- Add data quality validation tests
- Create visualization dashboard for preprocessing steps
- Implement automated outlier detection
- Add support for additional currencies

## Author

**Olanisebe Michael**
- GitHub: [@OLANISEBE-MICHAEL](https://github.com/OLANISEBE-MICHAEL)


