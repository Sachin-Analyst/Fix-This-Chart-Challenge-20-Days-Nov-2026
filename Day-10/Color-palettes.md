# Day 10 Color Palettes

Hex codes used in the Day 10 pages and charts of the Fix This Chart challenge.

---

## Document Colors

Set in Canva, for the pages. Same template as Day 1 to Day 9.

| Color | Hex Code | Used For |
| --- | --- | --- |
| Cream | `#FCF8E8` | Page background (Problem, Solution and Bonus pages) |
| Light blue | `#DCEEF8` | Question boxes, solution point box, Rule #10 page background |
| Yellow | `#FFDE59` | Day pill and creator pill |
| Light yellow | `#FFEEAB` | Bonus box |
| Orange | `#FF751F` | Number circles and dashed annotation boxes (dashed boxes are set at reduced opacity) |

---

## Problem Chart Colors

Set in Power BI, one column chart "Revenue Trend" with 8 bars: FY23, FY24, Q1 FY25, Q2 FY25, Q3 FY25, Jan 25, Feb 25 and Mar 25. Years, quarters and months share one axis, so every bar covers a different length of time. The columns use the default theme blue (Fluent2, first color of the palette). There are no data labels and no unit label, so the reader has to assume what the numbers mean. The page label "● Problem" is a separate text box above the chart.

| Color | Hex Code | Used For |
| --- | --- | --- |
| Default blue | `#118DFF` | All 8 columns |
| Dark grey | `#242424` | Chart title "Revenue Trend" (theme default) |

---

## Solution Chart Colors

Set in Power BI, one line and stacked column chart with 12 quarterly columns (Q1 to Q4 for FY23, FY24 and FY25), grouped by Fiscal_Year and Quarter. Focus approach: blue marks the latest year, and grey marks the earlier years. A helper column "Year_Group" (FY25 or Earlier years) drives the two column colors. The "FY25 Revenue" measure sits on a hidden line (stroke width 0) and carries the data labels above the FY25 columns, so the labels show for FY25 only. The legend is hidden, and the unit sits in the subtitle "Figures in ₹ Cr, by quarter". The header text box carries "● REVENUE:" in blue and "QUARTERLY PERFORMANCE" in dark grey. The numbered callouts and the dashed annotation boxes are added in Canva.

| Color | Hex Code | Used For |
| --- | --- | --- |
| Blue | `#3F7FF3` | FY25 columns (Q1 to Q4), FY25 data labels (18.1, 18.6, 20.5, 18.4), "● REVENUE:" word in the header |
| Light grey | `#DDDFE7` | FY23 and FY24 columns (Earlier years) |
| Dark grey | `#242424` | "QUARTERLY PERFORMANCE" in the header, action title "Every FY25 quarter beat FY24. No crash." (theme default) |
| Mid grey | `#616161` | Subtitle "Figures in ₹ Cr, by quarter" (theme default) |

The FY25 blue (`#3F7FF3`) and the light grey (`#DDDFE7`) are the same pair used in Day 1, and the blue is the same accent blue as Day 8 and Day 9. It is a little softer than the default theme blue (`#118DFF`) used in the Problem chart. On screen they read as the same family.

---

## Problem vs Solution at a Glance

| | Problem Chart | Solution Chart |
| --- | --- | --- |
| Visual type | Column chart (8 bars, mixed periods) | Line and stacked column chart (12 quarterly bars) |
| Colors | 1 default theme blue | 1 accent blue + 1 light grey |
| Label color | `#E66C37` | `#0EAA4C` |
