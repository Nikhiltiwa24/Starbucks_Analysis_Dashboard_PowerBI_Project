# Starbucks Beverage Analysis Dashboard (Power BI)

A one-page interactive Power BI dashboard that compares the calories, sugar, caffeine and category mix of Starbucks beverages.

![Dashboard preview](ScreenShot/Screenshot%202026-12-23%20144344.png)

## Objective

To answer these questions:

- How many beverages and categories are on the menu?
- What are the average calories, sugar and caffeine?
- Which categories are highest in calories and caffeine?

## Dataset

| File | Contents | Size |
|---|---|---|
| `Dataset/starbucks.csv` | Nutrition details by beverage and preparation | 242 rows, 18 columns |
| `Dataset/directory.csv` | Store directory with location details (not yet used in any visual) | 25,600 rows, 13 columns |

The nutrition data covers 33 beverages in 9 categories.

## Tools

- Power BI Desktop
- DAX

## Dashboard features

- **KPI cards:** total beverages, average sugar, average calories, average caffeine
- **Slicers:** Protein Range and Beverage Prep
- **Charts:**
  - Average calories by beverage category (line chart)
  - Average caffeine by beverage category (column chart)
  - Share of beverages by category (donut chart)
  - Total calories by beverage (bar chart)
- **Highlight panel:** caffeine figures for five categories (static image, does not change with slicers)

Some chart titles on the dashboard differ from the descriptions above. The list above describes the data each chart actually uses.

## Key findings

- Coffee has the highest average caffeine, about 294 mg.
- Smoothies have the highest average calories, about 282.
- Classic Espresso Drinks is the largest category, with about 21% of beverages.

## Limitations and next steps

- Some caffeine values are "Varies" or blank. The dashboard's averages appear to count them as 0, which lowers some results.
- Correct the chart titles.
- Replace the static highlight panel with a live visual.
- Use the store directory to show stores by country.

## How to open

1. Download or clone this repository.
2. Open `Dashboard File/Starbucks Analysis Dashboard.pbix` in Power BI Desktop.

## Author

Nikhil Tiwari ([GitHub](https://github.com/Nikhiltiwa24))
