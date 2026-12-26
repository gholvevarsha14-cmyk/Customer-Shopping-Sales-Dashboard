# Customer Shopping Sales Dashboard | Tableau

## Project Overview
This project is an interactive sales analysis dashboard created using Tableau. It explores customer shopping data across product categories, gender, invoice month, shopping malls, and payment methods.

## Dashboard Views
The Tableau workbook contains the following views:
- Sales by Category
- Sales by Gender
- Sales by Invoice Month
- Sales by Mall
- Sales by Payment Method

## Dataset
The workbook uses `customer_shopping_data.csv`.

The fields used in the workbook include:
- Invoice Number
- Customer ID
- Gender
- Age
- Category
- Quantity
- Price
- Payment Method
- Invoice Date
- Shopping Mall

## Calculated Fields
- **Sales:** `Price * Quantity`
- **AOV (Average Order Value):** `SUM(Sales) / COUNT(Invoice Number)`

## Tools Used
- Tableau
- CSV dataset

## Files
- `Sales_Analysis_Dashboard.twbx` – Packaged Tableau workbook (recommended).
- `customer_shopping_data.csv` – Source dataset, if its license permits redistribution.
- `dashboard_screenshot.png` – Preview image of the dashboard (optional).

## How to View
1. Download the packaged workbook (`.twbx`) from this repository.
2. Open it using Tableau Desktop or Tableau Reader.
3. If you are using a `.twb` workbook instead, make sure the source CSV is available and reconnect the data source if Tableau asks for it.

## Author
**Varsha Gholve**

GitHub: https://github.com/gholvevarsha14-cmyk
