# Day 18 DAX Measures

Fix This Chart Challenge, Day 18 of 20: Net Sales KPI Card

All measures are created on the Solution_KPI table (Metric, Value_INR_Cr).

## Base Measures

```DAX
Actual =
CALCULATE (
    SUM ( Solution_KPI[Value_INR_Cr] ),
    Solution_KPI[Metric] = "Net Sales (October)"
)
```

```DAX
Target =
CALCULATE (
    SUM ( Solution_KPI[Value_INR_Cr] ),
    Solution_KPI[Metric] = "Target (October)"
)
```

```DAX
Last Year =
CALCULATE (
    SUM ( Solution_KPI[Value_INR_Cr] ),
    Solution_KPI[Metric] = "Net Sales (Oct last year)"
)
```

## Comparison Measures

```DAX
Vs Target % =
DIVIDE ( [Actual] - [Target], [Target] )
```

```DAX
Vs Last Year % =
DIVIDE ( [Actual] - [Last Year], [Last Year] )
```

## Label Measures (shown on the cards)

```DAX
Actual Label =
"₹" & FORMAT ( [Actual], "0.0" ) & " Cr"
```

```DAX
Vs Target Label =
IF ( [Vs Target %] < 0, "▼ ", "▲ " )
    & FORMAT ( ABS ( [Vs Target %] ), "0%" )
    & " vs target (₹" & FORMAT ( [Target], "0.0#" ) & " Cr)"
```

```DAX
Vs Last Year Label =
IF ( [Vs Last Year %] < 0, "▼ ", "▲ " )
    & FORMAT ( ABS ( [Vs Last Year %] ), "0%" )
    & " vs Oct last year (₹" & FORMAT ( [Last Year], "0.0#" ) & " Cr)"
```

## Color Measures (conditional font color)

Orange when below, blue when above.

```DAX
Vs Target Colour =
IF ( [Vs Target %] < 0, "#FF751F", "#3F7FF3" )
```

```DAX
Vs Last Year Colour =
IF ( [Vs Last Year %] < 0, "#FF751F", "#3F7FF3" )
```

## Where Each Measure Is Used

| Measure | Used In |
|---------|---------|
| Actual Label | Main number card (₹4.2 Cr) |
| Vs Target Label | Bottom left card |
| Vs Target Colour | Bottom left card, Font color > fx > Field value |
| Vs Last Year Label | Bottom right card |
| Vs Last Year Colour | Bottom right card, Font color > fx > Field value |

Actual, Target, Last Year, Vs Target % and Vs Last Year % are helper measures. They feed the labels and colors, so keep them and set them to Hide in report view.

## Expected Results

| Measure | Value |
|---------|-------|
| Actual | 4.2 |
| Target | 4.5 |
| Last Year | 3.85 |
| Vs Target % | -7% |
| Vs Last Year % | +9% |
