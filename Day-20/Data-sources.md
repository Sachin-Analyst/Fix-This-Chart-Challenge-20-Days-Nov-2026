# Day 20 Data Sources

The Day 20 dashboard uses no new data. Every table comes from an earlier day, so the Excel files are not copied here. Download each file from its own day folder.

---

## Where each table comes from

| Table in the .pbix | Used for | Folder | File | Sheet used |
|---|---|---|---|---|
| Day-01-Revenue ₹Cr | Revenue chart, FY23 to FY25 | [Day-01](../Day-01) | Day_1_Revenue_Data.xlsx | Day-1 |
| Day-02-Category | Revenue by category | [Day-02](../Day-02) | Day_2_Sales_by_Category_Data.xlsx | Day-2 |
| Day-05-Region | Sales by Region (problem page only) | [Day-05](../Day-05) | Day_5_Sales_by_Region_Data.xlsx | Data |
| Day-07-Delivery | On-time delivery card | [Day-07](../Day-07) | Day_7_On_Time_Delivery_Data.xlsx | Data |
| Day-12-Targets | Target achievement | [Day-12](../Day-12) | Day_12_Target_Achievement_Data.xlsx | Target_Achievement |
| Day-13-Growth-vs-LY | Growth vs LY | [Day-13](../Day-13) | Day_13_Growth_vs_LY_Data.xlsx | Growth_vs_LY |
| Day-19-KPI | Net Sales and Gross Margin cards | [Day-19](../Day-19) | Day_19_Dashboard_Layout_Data.xlsx | KPI |

---

## Things to know

### Day 19 file

The file has 7 sheets: Filter_Category, Filter_Channel, Filter_Region, Filter_Year, KPI, Monthly_Revenue and Region_Revenue. Day 20 loads only the **KPI** sheet.

### Day 1 file

The file stores revenue in rupees (for example 708000000). Power Query converts the three values to ₹ Cr: 70.8, 72.0 and 75.6.

### Opening the dashboard

The data is stored inside the .pbix file, so it opens and shows every chart without the Excel files.

### Refreshing the data

The source paths in the .pbix point to the author's computer. To refresh on your own computer:

- Download the 7 files from the folders above.
- In Power BI Desktop, open Transform data, then Data source settings.
- Choose Change Source for each file and select your copy.
