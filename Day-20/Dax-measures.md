# Day 20 DAX Measures

All measures used in the Day 20 Power BI file, grouped by the card they feed. Each one is in its own block, so you can copy it straight into Power BI.

## Quick index

- On-time delivery card: 3 measures (table: Day-07-Delivery)
- Gross Margin card: 2 measures (table: Day-19-KPI)
- Net Sales card: 2 measures (table: Day-19-KPI)

---

# 1. On-time delivery card

Table: `Day-07-Delivery`
Columns used: `Fiscal_Year`, `On_Time_Delivery_Pct`

---

### On-time FY24

Value for FY24, used only as the comparison point.

```dax
On-time FY24 = 
CALCULATE ( MAX ( 'Day-07-Delivery'[On_Time_Delivery_Pct] ), 'Day-07-Delivery'[Fiscal_Year] = "FY24" )
```

---

### On-time FY25

The main value shown on the card (74%).

```dax
On-time FY25 = 
CALCULATE ( MAX ( 'Day-07-Delivery'[On_Time_Delivery_Pct] ), 'Day-07-Delivery'[Fiscal_Year] = "FY25" )
```

---

### On-time Reference Label

The text under the value (for example: ▼ 8 pts vs FY24). Depends on the two measures above.

```dax
On-time Reference Label = 
VAR _chg = ROUND ( ( [On-time FY25] - [On-time FY24] ) * 100, 1 )
RETURN
    IF ( _chg >= 0, "▲ ", "▼ " ) & ABS ( _chg ) & " pts vs FY24"
```

---

# 2. Gross Margin card

Table: `Day-19-KPI`
Columns used: `Gross_Margin`, `Gross_Margin_Change_Pts_vs_LY`

---

### Gross Margin Value

The main value shown on the card (for example: 38.2%).

```dax
Gross Margin Value = 
FORMAT ( SUM ( 'Day-19-KPI'[Gross_Margin] ), "0.0%"  )
```

---

### Gross Margin Change

The text under the value (for example: +1.1 pts vs LY).

```dax
Gross Margin Change = 
FORMAT ( SUM ( 'Day-19-KPI'[Gross_Margin_Change_Pts_vs_LY]), "+0.0;-0.0" ) & " pts " & " vs LY"
```

---

# 3. Net Sales card

Table: `Day-19-KPI`
Columns used: `Net_Sales_INR_Cr`, `Net_Sales_Growth_vs_LY`

---

### Net Sales Value

The main value shown on the card (for example: ₹75.6 Cr).

```dax
Net Sales Value = 
FORMAT ( SUM ( 'Day-19-KPI'[Net_Sales_INR_Cr] ), "₹0.0" ) & " Cr"
```

---

### Net Sales Change

The text under the value (for example: +5% vs LY).

```dax
Net Sales Change = 
FORMAT ( SUM ( 'Day-19-KPI'[Net_Sales_Growth_vs_LY] ), "+0%;-0%" ) & " vs LY"
```

---

## Notes

- Create these as measures, not columns: right-click the table, then choose New measure.
- The On-time Reference Label needs On-time FY24 and On-time FY25 to exist first.
- The charts on Day 1, 2, 5, 12 and 13 use their columns directly, so they need no measures.
