# 💳 NPCI Digital Payments Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-red?style=for-the-badge&logo=microsoftsqlserver)
![Excel](https://img.shields.io/badge/Excel-Reporting-217346?style=for-the-badge&logo=microsoftexcel)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A **Business Intelligence & Operations Analytics** project built using **SQL Server, Power BI, DAX, and Excel** that monitors UPI/digital payments transaction performance across regions and channels.

---

## 📌 The Problem

Regional performance teams monitoring digital payment transactions had no way to catch problems in real time. Reporting lagged behind actual transaction activity, which meant:

- Sudden transaction bottlenecks in specific regions went unnoticed until well after they occurred
- Channel-level adoption slumps (where a payment channel started underperforming) were masked by aggregate, monthly-level reporting
- Teams reacted to problems after the damage was already reflected in monthly numbers, instead of catching anomalies daily
- There was no drill-down path from a high-level KPI down to the specific channel or region driving it

The core issue was **monitoring lag** — the reporting cadence was too slow and too aggregated to catch operational problems while they were still small.

---

## 📂 The Data

Transaction-level digital payments data covering:

- Transaction Date
- Region / Geography
- Payment Channel
- Transaction Value & Volume
- Success / Failure Status
- Adoption & Growth Metrics

---

## 🛠️ What Was Built

### Tech Stack

| Technology | Purpose |
|------------|----------|
| SQL Server | Data Warehouse & Reporting Layer |
| Power BI | Live Dashboard Development |
| DAX | Transaction Value Metrics & Anomaly Flags |
| Excel | Ad-hoc Reporting & Validation |

### Approach

- Modeled **multi-dimensional transaction value metrics** — value and volume broken down simultaneously by region, channel, and time period — instead of a single flat monthly total
- Built a **live Power BI reporting framework** with instant drill-down, so a spike or dip visible at the top-level KPI could be traced down to the exact region and channel responsible in a few clicks
- Established anomaly-isolation logic to flag daily transaction behavior that deviated from expected patterns, rather than waiting for month-end review to surface it
- Used DAX to calculate rolling and period-over-period comparisons so "normal" fluctuation could be distinguished from a genuine bottleneck

### Dashboard Capabilities

- Region-wise and channel-wise transaction value & volume breakdowns
- Daily anomaly detection view
- Instant drill-down from summary KPIs to transaction-level detail
- Channel adoption trend tracking over time
- Friction-point identification across high-volume channels

---

## 🎯 Key Insights Found

- Isolated specific high-volume channels where friction points (failed transactions, slow processing, or drop-offs) were concentrated, rather than being spread evenly across all channels
- Identified regions where transaction bottlenecks recurred on specific days or time windows, pointing to operational rather than random causes
- Distinguished genuine channel-level adoption slumps from normal month-to-month variance, using the drill-down framework to confirm which channels needed attention
- Outlined the friction points precisely enough that cross-functional teams could target **localized** user-experience fixes instead of broad, unfocused interventions — supporting monthly growth in adoption

---

## 📁 Suggested Project Structure

```
NPCI_UPI_Power-BI-Dashboard
│
├── Dataset
├── Power BI
│   └── report.pbix
├── SQL
│   ├── Views.sql
│   └── Analysis Queries.sql
└── README.md
```

---

## 🎓 Learning Outcomes

This project strengthened my skills in:

- Operational / real-time analytics thinking
- Multi-dimensional DAX measure design
- Power BI drill-down and anomaly-detection dashboard design
- SQL Server reporting layer development
- Translating dashboard findings into actionable operational asks for cross-functional teams

---

## 🚀 Future Improvements

- Automated daily anomaly alerts (email/Teams notification on threshold breach)
- Power BI Service scheduled refresh for true near-real-time monitoring
- Predictive modeling for early bottleneck detection
- Channel-level cohort analysis for adoption trends

---

## 👨‍💻 Author

**Bingi Nagateja** — Aspiring Data Analyst

Skills: SQL, Power BI, DAX, Excel, Data Visualization, Business Intelligence, Operations Analytics

---

⭐ If you found this project useful, don't forget to star this repository!
