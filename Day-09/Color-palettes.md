# Day 9 Color Palettes

Hex codes used in the Day 9 pages and charts of the Fix This Chart challenge.

---

## Document Colors

Set in Canva, for the pages. Same template as Day 1 to Day 8.

| Color | Hex Code | Used For |
| --- | --- | --- |
| Cream | `#FCF8E8` | Page background (Problem, Solution and Bonus pages) |
| Light blue | `#DCEEF8` | Question boxes, solution point box, Rule #9 page background |
| Yellow | `#FFDE59` | Day pill and creator pill |
| Light yellow | `#FFEEAB` | Bonus box |
| Orange | `#FF751F` | Number circles and dashed annotation boxes (dashed boxes are set at reduced opacity) |

---

## Problem Chart Colors

Set in Power BI, one line chart "Monthly Revenue" with 12 monthly points (April to March). All 12 months sit on one line with markers, so actual and forecast look the same. The line uses the default theme blue (Fluent2, first color of the palette). The value axis keeps its gridlines, there is no unit label and no forecast label, so nobody can tell real revenue from a guess. The page label "● Problem" is a separate text box above the chart.

| Color | Hex Code | Used For |
| --- | --- | --- |
| Default blue | `#118DFF` | The one line and its markers (Apr to Mar) |
| Dark grey | `#242424` | Chart title "Monthly Revenue" (theme default) |

---

## Solution Chart Colors

Set in Power BI, one line chart with two lines: the "Actual Revenue" measure and the "Forecast Line" measure (it starts at Oct, so the two lines join). Focus approach: blue marks what is real, and grey marks the forecast. The forecast is a dashed line with hollow markers. Gridlines are off, the value axis runs 0 to 10 with the title "₹ Cr", and the legend is hidden. The header text box carries "● REVENUE:" in blue and "ACTUAL VS FORECAST" in dark grey. The "Actual" and "Forecast" labels and the "±₹0.6 Cr range" label are text boxes in Power BI. The numbered callouts and the dashed annotation boxes are added in Canva.

| Color | Hex Code | Used For |
| --- | --- | --- |
| Blue | `#3F7FF3` | Actual revenue line (Apr to Oct), "Actual" label, "● REVENUE:" word in the header |
| Grey | `#797979` | Forecast dashed line (Nov to Mar), "Forecast" label |
| Dark grey | `#242424` | "ACTUAL VS FORECAST" in the header, action title "Nov to Mar forecast: ₹33.5 Cr, not yet earned" (theme default) |

The actual blue (`#3F7FF3`) is the same accent blue as Day 8, and it is a little softer than the default theme blue (`#118DFF`) used in the Problem chart. On screen they read as the same family.

---

## Problem vs Solution at a Glance

| | Problem Chart | Solution Chart |
| --- | --- | --- |
| Visual type | Line chart (one line, 12 months) | Line chart (two lines, dashed forecast) |
| Colors | 1 default theme blue | 1 accent blue + 1 grey |
| Label color | `#E66C37` | `#0EAA4C` |
