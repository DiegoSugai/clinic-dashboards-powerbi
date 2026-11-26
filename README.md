# Clinic Dashboards — Power BI

Two Power BI dashboards that analyze a medical clinic's procedures and appointment cancellations. Built as a university assignment (Computer Science, Mackenzie), developed in pairs with [Henrique Yuji Isogai Yoneoka](#).

## Questions answered
1. **Which procedure is the most performed, how many times, and at what average price?**
2. **What is the clinic's overall cancellation rate, and which doctors have the highest rates?**

## Key findings
- **1,853** procedures in the dataset; the most performed is **fasting blood glucose** (65 times, average price **R$ 30.60**).
- Overall cancellation rate: **14.53%** (138 cancelled out of 950 appointments).
- The highest doctor-level rate is **36.36%**, and **13 doctors exceed 20%** (highlighted in red).

## Dashboards

### A3 — Top 10 procedures
Bar chart of the most performed procedures with a procedure-type slicer (appointment vs. exam/procedure) and a total counter.

![Top 10 procedures](images/dashboard-top-procedures.png)

### A4 — Cancellations
Cancellation rate per doctor with conditional color (red above 20%), KPI cards (cancelled, rate, total) and a year/quarter/month/day slicer.

![Cancellations](images/dashboard-cancellations.png)

## What's in the model
- **Power Query:** CSV import with header promotion and data-type conversion.
- **Data model:** a fact table (`fato_atendimento_completo`) related to `consultas_status` by `id_consulta` (many-to-one).
- **DAX measures:** total revenue, procedure count, average price per procedure, total/cancelled appointments and cancellation rate — see [`dax/measures.dax`](dax/measures.dax).
- **Visuals:** clustered bar charts, KPI cards, slicers, conditional formatting.

## Files
| Path | Description |
|---|---|
| `clinic-dashboards.pbix` | Power BI report (open with Power BI Desktop) |
| `dax/measures.dax` | All DAX measures used |
| `images/` | Dashboard screenshots |

> The source dataset was provided by the course and is not included in this repository.

## Tools
`Power BI` · `DAX` · `Power Query`
