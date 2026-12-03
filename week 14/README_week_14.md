# Hotel Revenue Analysis and Visualization

## Project Overview

This project analyses historical hotel booking and revenue data using Python. It uses Pandas for data analysis, Matplotlib and Seaborn for visualization to understand cancellation patterns, monthly arrival trends, Average Daily Rate (ADR), and booking lead-time distribution.

The project also prints key revenue management insights and recommendations based on the analysis.

## Objectives

- Analyse cancellation rates across market segments and hotel types.
- Identify monthly hotel arrival trends.
- Examine monthly changes in Average Daily Rate (ADR).
- Understand the relationship between booking lead time and cancellation status.
- Identify peak and lowest arrival months.
- Review ADR highs and lows.
- Present recommendations for hotel revenue management.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab

## Dataset

The notebook reads the dataset:

`hotel_revenue_historical_full.csv`

The CSV file is expected at this Google Drive path in the notebook:

```python
df = pd.read_csv("/content/drive/MyDrive/Colab Notebooks/hotel_revenue_historical_full.csv")
```

Make sure the CSV file is uploaded to the specified folder, or update the path to match its location.

## Analysis and Visualizations

### 1. Cancellation Analysis

Groups the data by `market_segment` and `hotel`, calculates the mean cancellation rate as a percentage, and displays the results in a bar chart.

### 2. Monthly Arrival Trends

Creates an `arrival_month` column using the arrival year and month. It groups bookings by month and hotel, then plots the number of arrivals over time.

### 3. Monthly ADR Analysis

Calculates the average `adr` for each arrival month and hotel, then plots monthly ADR fluctuations.

### 4. Lead Time Distribution

Uses a Seaborn box plot to compare `lead_time` distributions by cancellation status. It also prints the median lead time for each cancellation group.

### 5. Revenue Management Insights

The notebook prints:

- Cancellation rates by market segment and hotel.
- Peak arrival month.
- Lowest arrival month.
- Highest ADR values.
- Lowest ADR values.

It also displays these recommendations:

1. Reduce cancellations using advance payments.
2. Optimize prices during peak seasons.
3. Manage room allocation carefully.
4. Use overbooking protection strategies.
5. Monitor advance booking patterns.

## How to Run

1. Download or clone this repository.
2. Open `week_14.ipynb` in Google Colab or Jupyter Notebook.
3. Upload `hotel_revenue_historical_full.csv` to Google Drive.
4. Ensure the CSV file path in the notebook is correct.
5. Install the required libraries if they are not already available:

   ```bash
   pip install pandas matplotlib seaborn
   ```

6. Run the notebook cells in order.
7. Review the generated charts and printed insights.

## Expected Outputs

The notebook generates:

- Cancellation rate bar chart by market segment and hotel.
- Monthly arrival trends line chart.
- Monthly ADR fluctuations line chart.
- Lead-time distribution box plot.
- Printed median lead times, arrival-month insights, ADR values, and recommendations.

## Conclusion

This project demonstrates how historical hotel booking data can be analysed and visualized to understand cancellation behaviour, seasonal arrival patterns, pricing changes, and booking lead times. These insights can support better hotel revenue and room management decisions.

---

**Project:** Week 14 – Hotel Revenue Analysis and Visualization
