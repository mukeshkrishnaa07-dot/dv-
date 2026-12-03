# Hotel Booking Data Analysis

## Project Overview

This project performs exploratory data analysis and data cleaning on a hotel booking dataset using Python, Pandas, and NumPy. It explores reservation information, examines cancellation patterns, creates additional booking-related features, detects outliers, and exports a cleaned dataset.

## Objectives

- Explore the hotel booking dataset and understand its structure.
- Examine reservation status, repeated guests, and booking lead time.
- Handle missing values and remove duplicate records.
- Create total stay duration and total guest features.
- Analyse reservation cancellations and compare booking patterns by hotel type.
- Detect outliers in `lead_time` and `adr` using the IQR method.
- Export the cleaned dataset as a CSV file.

## Technologies Used

- Python
- Pandas
- NumPy
- Google Colab

## Dataset

The program reads a CSV file named `hotel_bookings.csv`.

Update the file path in the code to match where you have stored the dataset:

```python
df = pd.read_csv("/content/drive/MyDrive/Colab Notebooks/hotel_bookings.csv")
```

The dataset itself is not included in this repository. Add the dataset separately before running the notebook or script.

## Project Workflow

### 1. Load the Dataset

The program imports Pandas and NumPy and loads the hotel bookings CSV file into a DataFrame.

### 2. Dataset Exploration

The following operations are used to inspect the data:

- `head()` and `tail()` display the first and last records.
- `shape` shows the number of rows and columns.
- `dtypes` displays column data types.
- `describe()` provides descriptive statistics.

### 3. Reservation Status Analysis

The program examines:

- Cancelled and non-cancelled reservations (`is_canceled`).
- Repeated and first-time guests (`is_repeated_guest`).
- Booking lead time (`lead_time`).

### 4. Data Cleaning

The program handles missing values as follows:

- Missing `country` values are replaced with `Unknown`.
- Missing `agent` values are replaced with `0`.
- Missing `company` values are replaced with `0`.
- Duplicate rows are removed.

It then checks the remaining missing values.

### 5. Feature Engineering

Two new columns are created:

- `total_stay_duration`: weekend nights plus week nights.
- `total_guests`: adults plus children plus babies.

### 6. Reservation Analytics

The program calculates:

- Total number of reservations.
- Number of cancelled reservations.
- Number of non-cancelled reservations.
- Cancellation percentage.
- Cancellation percentage grouped by hotel.
- Average lead time grouped by hotel.

### 7. Outlier Detection

The IQR (Interquartile Range) method is used to identify outliers in:

- `lead_time`
- `adr`

For each column, the program calculates the lower and upper bounds and prints the number of values outside those bounds. The code reports outliers; it does not remove them.

### 8. Export Cleaned Dataset

The cleaned and feature-enriched DataFrame is saved as:

```text
cleaned_hotel_bookings.csv
```

## How to Run

1. Download or clone this repository.
2. Make sure Python is installed, or open the notebook in Google Colab.
3. Install the required libraries if needed:

   ```bash
   pip install pandas numpy
   ```

4. Place `hotel_bookings.csv` in your preferred location.
5. Update the CSV file path in the program.
6. Run `week_13.py` or execute the notebook cells.
7. The cleaned dataset will be saved as `cleaned_hotel_bookings.csv` in the current working directory.

## Output

The program displays dataset information, reservation statistics, hotel-wise cancellation and lead-time analysis, missing-value counts, and outlier details.

It also generates:

- `cleaned_hotel_bookings.csv`

## Conclusion

This project demonstrates a basic hotel booking data analysis workflow, covering dataset exploration, data cleaning, feature engineering, reservation analytics, and IQR-based outlier detection using Python.

---

*Project: Week 13 – Hotel Booking Data Analysis*
