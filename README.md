# 🏥 Healthcare Billing & Operations Dashboard
 
> **End-to-end billing analytics dashboard built on Apache Superset for a healthcare client**
 
---
 
## 📌 Overview
 
This dashboard provides a comprehensive view of medical billing operations, settlements, case management, and payment tracking for a large-scale healthcare organization. It enables operations teams to monitor billing performance, track outstanding amounts, and identify bottlenecks in real time.
 
---
 
## 🎯 Business Problem
 
The healthcare client needed a centralized, real-time dashboard to:
- Track monthly billing activity across thousands of cases
- Monitor settlement rates and outstanding payments
- Identify cases stuck in specific statuses (e.g., Pending, Untouched)
- Analyze day-wise billing trends for operational planning
---
 
## 📊 Dashboard Sections
 
### 1. 📅 Monthly View
- **Billing Monthly** — Bills created, submitted, pending, and objection rates per month
- **Monthwise Settlements** — Settlement amounts vs outstanding, with % settlements of outstanding
- **Settlements Type** — Breakdown by Check, Payments, and F&F (pie chart)
- **Payment Report Monthly** — Studies, payments, appeals, billing, and settlement tracking
### 2. 📁 Case AR Summary
- Full **accounts receivable breakdown** by file status
- Tracks: Cases, Billed, Paid, Writeoff, Advance, and Outstanding amounts
- Covers 15+ case statuses including: Case C&R'd, Partial Paid, Open, Settled, Closed, DNB
### 3. 📊 Delta
- Compares **Payment Received vs Not Received** by settlement year (2021–2024)
- Tracks number of cases and settlement amounts year-over-year
### 4. 📆 Daywise Breakdown
- **Day Level Summary** — Daily bills created, submitted, pending, objections, SBR, and settlements
- Enables operations team to spot daily anomalies and performance dips
---
 
## 🔧 Data Pipeline Architecture
 
```
📥 Sources             ⚙️ ELT            🗄️ Destination        📊 Visualization
──────────────         ─────────          ──────────────        ────────────────
Google Sheets  ──┐                                        
                 ├────► Airbyte  ────────►  Clickhouse  ──────►  Apache Superset
MS SQL Server  ──┘   (ELT Pipeline)      (Data Warehouse)         (Dashboard)
```
 
## 🛠️ Tools & Technologies
 
| Layer | Tool | Purpose |
|-------|------|---------|
| 📥 **Source** | Google Sheets | Raw data input & manual data entry |
| 📥 **Source** | MS SQL Server | Transactional & operational database |
| ⚙️ **ELT** | Airbyte | Data extraction, loading |
| 🗄️ **Destination** | Clickhouse | Centralized data warehouse & data transformation |
| 📊 **Visualization** | Apache Superset | Dashboard development & reporting |
 
---
 
## 📈 Key Metrics Tracked
 
- **Total Bills Created**: 3,257
- **Total Billed Amount**: $667,400
- **Total Submitted**: 2,888 bills — $590,200
- **Settlement Rate**: 93.2% of outstanding
- **Total Cases**: 53,615
- **Total Billed (AR)**: $31,528,152
- **Total Outstanding**: $7,037,483
> *Numbers shown are from dashboard — client identity has been kept confidential*
 
---
 
## 📸 Dashboard Preview
 
![Healthcare Billing Dashboard](./Medical%20Healthcare%20Client.pdf)
 
> *Client name redacted for confidentiality*
 
---
 
## 💡 Key Insights Delivered
 
- Identified months with high objection rates — helped billing team prioritize follow-ups
- Uncovered large outstanding balances in "Untouched File" status — flagged for immediate action
- Settlement type analysis showed F&F payments dominating at ~79% — informed negotiation strategy
- Year-over-year delta analysis revealed declining unpaid cases from 2021 to 2024
---
 
## ⚠️ Confidentiality Note
 
This project was built for a real healthcare client. All identifying information has been removed. Data shown in preview is from the live dashboard with client name redacted.
 
---
 
## 👤 Author
 
**Mirza Wajeeh Baig** — Data Analyst  
[![GitHub](https://img.shields.io/badge/GitHub-mirzawajeehbaig-181717?style=flat&logo=github)](https://github.com/mirzawajeehbaig)
