# **Amos Tara Community Center — Executive Impact & Analytics Dashboard**

A dynamic, three-tier Microsoft Excel Executive Dashboard and 1,000+ record sample operational dataset designed for Amos Tara! Community Center—a community-led sexual health and advocacy hub in Puerto Princesa City, Palawan.

This project translates sample clinical, outreach, and advocacy workflows into an interactive decision-making tool built with Excel Tables, PivotTables, Pivot Charts, multi-criteria Slicers, interactive Timelines, dynamic KPI cards, and worksheet protection.

## ***Table of Contents***
```
Project Background
Key Features
Repository Structure
Data Dictionary
Dashboard Architecture
Advanced Formulas & Modeling
Quick Start Guide
MOS Certification Alignment
Partners & Acknowledgments
```

## Project Background

Located on Abad Santos Street in Puerto Princesa City, Palawan, Amos Tara! Community Center was established in 2016 through a strategic collaboration involving DOH-MIMAROPA, Pilipinas Shell Foundation, Inc. (PSFI), Project H4-Palawan, Inc., and LoveYourself, Inc.

**The center delivers four critical operational programs:**
Sexual Health Services: Free, confidential HIV screening, pre- and post-test counseling, and STI panel testing.
PrEP & Treatment Linkage: Clinical consultations, pre-exposure prophylaxis (PrEP) refills, monitoring, and antiretroviral therapy (ART) treatment linkage.
Youth & Community Advocacy: Peer educator training, SOGIESC equality workshops, and youth health seminars.
Community Outreach & Safe Spaces: Barangay mobile clinics, coastal health missions, university outreach booths, and drop-in support.
Key Features
Interactive Global Slicers: Filter all dashboard metrics simultaneously by Department, Access Channel, Client Type, and Service Category.
Granular Timeframe Filtering: Timeline controls support instant drill-down across Year, Quarter, Month, and Day views.
Dynamic KPI Summary Cards: Live shape/text box references display Total Program Impact Value (PHP), Total Sessions, Total Clients Served, and Average Service Value.
Automated Data Labeling & Currency Formatting: Custom formatting strings compress values into clean thousands (K) and millions (M) displays:
Plaintext
```
[>=1000000]₱#,##0.00,,"M";[>=1000]₱#,##0.00,"K";₱#,##0.00
```
Worksheet Protection Layer: Locks shape coordinates and grid alignments while keeping PivotTables, Slicers, and Timelines interactive for stakeholders.
Repository Structure

```
Plaintext
├── README.md                                # Project documentation & case study manual
├── Amos_Tara_Palawan_2026_1000.csv          # Raw 1,000-row annual transaction dataset (2026)
├── Amos Tara Dataset Excel.xlsx             # Complete multi-tab interactive workbook
└── scripts/
    └── generate_dataset.py                  # Python generator script for sample datasets
```

Data Dictionary
The underlying dataset (AmosTaraData) consists of 1,000 records structured in First Normal Form (1NF):
Here is your data formatted as a Markdown table:
| Column Name | Data Type | Description | Sample Value |
| --- | --- | --- | --- |
| **Record_ID** | String (Text) | Unique service transaction code | AT-10001 |
| **Date** | Date (YYYY-MM-DD) | Date the service or outreach occurred | 2026-01-01 |
| **Department** | String (Categorical) | Operating division | Sexual Health, PrEP & Linkage |
| **Channel** | String (Categorical) | Mode of access | Walk-In, Mobile Outreach, Online Booking |
| **Client_Type** | String (Categorical) | Client demographic status | First-Time, Key Population, Student Advocate |
| **Category** | String (Categorical) | High-level program category | HIV & STI Screening, Educational Workshops |
| **Service_Name** | String (Text) | Specific health intervention provided | Confidential HIV Test & Counseling |
| **Lead_Facilitator** | String (Text) | Staff lead or clinician assigned | RJ Santos, Maria Cruz, Mark Flores |
| **Clients_Served** | Integer | Total individuals reached | 15 |
| **Unit_Value_PHP** | Decimal (PHP) | Standard service economic valuation | 500.00 |
| **Subsidy_Pct** | Decimal (%) | Program grant discount / fee waiver | 0.10 |
| **Total_Impact_Value** | Decimal (PHP) | Final value $= \text{Clients} \times \text{Unit} \times (1 - \text{Subsidy})$ | *N/A* |
