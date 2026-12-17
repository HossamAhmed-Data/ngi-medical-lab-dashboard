# Medical Lab Performance Dashboard

Final project for the **NGI Data Internship** (data analysis track): six months of order-level data from a medical laboratory, analysed in Excel and turned into a three-page **Looker Studio** dashboard for management review.

**[Open the live dashboard](https://datastudio.google.com/reporting/7d1fb8ea-9fb6-478f-b7b6-8a09c19b319b/page/9QVFG)**

## The data

One table of **3,000 lab orders** from four branches (Ismailia - El Sheikh Zayed, Port Said - El Gomhouria, Ismailia - El Sultan Hussein, Suez - El Arbaaeen), 1 June to 28 November. Columns cover order and patient IDs, test category, base price, discount, net revenue, payment type, turnaround and delay hours, SLA status, test result and patient satisfaction.

## Key numbers

| Metric | Value |
| --- | --- |
| Orders analysed | 3,000 |
| Unique patients | 1,480 |
| Net revenue | 757,126.5 EGP |
| Base price | 850,590.0 EGP |
| Discounts | 117,163.5 EGP (14% of base price) |
| Average order value | 252.38 EGP |
| On-time rate | 65.3% (34.7% delayed) |
| Average turnaround time | 7.68 hours |
| Average delay | 0.8 hours |
| Average patient satisfaction | 4.11 / 5 |
| Test results | 66.4% normal, 29.4% abnormal, 4% critical |

## The dashboard

**1. Medical Lab Performance Dashboard** - headline KPIs, orders by test category (Biochemistry 44.9%, Hematology 26.7%), monthly revenue trend, test result mix, orders by weekday, revenue by branch.

**2. Financial Performance** - net revenue over time, revenue by payment type (Medical Syndicate 38.9%, Corporate Insurance 23.5%, Engineers Syndicate 20.1%, Teachers Syndicate 17.6%), discount by test category, net revenue by branch.

**3. Operations & Quality** - on-time vs delayed split, turnaround risk by branch (on time / watch / high risk), average TAT and delay, critical result share, satisfaction by test category.

## What I did

| Step | Work | Tools |
| --- | --- | --- |
| Prepare | Collected the orders into one sheet, checked the column names and number formats | Excel |
| Analyse | Pivot tables for orders, revenue, discounts, payment types, test categories, turnaround, branches and satisfaction; every figure logged | Excel |
| Construct | Connected the sheet to Looker Studio and built the three pages: overview, financial, operations and quality | Looker Studio, Google Sheets |
| Evaluate | Cross-checked every card against the pivot tables, fixed labels and risk colours, tested the pages on a phone | Looker Studio, Excel |

The 15-step analysis log (each figure with the fields it came from) is in the `LOG` sheet of the workbook; the `PACE` sheet holds the four steps above.

## Findings

- Most results are normal (66.4%) and patients are satisfied (4.11/5), but only **65.3% of orders hit the turnaround target**, so late results are the main operational problem.
- **Discounts take 14% of the base price** (117,163.5 EGP) - the biggest lever on revenue in the data.
- Revenue is uneven across branches: **Ismailia - El Sheikh Zayed earns the most, Suez - El Arbaaeen the least**.
- Satisfaction is almost flat across test categories, so the delays are not yet showing up in patient ratings.

## Data notes

- The dataset has no cost column, so this is a **revenue** analysis, not profit or margin.
- The `SLA_Status` flag disagrees with the actual vs expected turnaround times in 773 of the 3,000 rows. The on-time rate here is the flag as recorded in the file.
- Results are critical in 4% of orders - the group worth flagging first in any delay review.

## Files

| File | What it is |
| --- | --- |
| `NGI_Project_Final.pdf` | Submitted report: cover page with the dashboard link, then the three dashboard pages |
| `NGI_Dashboard_Pages.pdf` | The three dashboard pages with the live link |
| `NGI_FinalProject_Workbook.xlsx` | `PACE` summary and the 15-step `LOG` of every number used |

## Tools

Excel (pivot tables), Google Sheets, Looker Studio.
