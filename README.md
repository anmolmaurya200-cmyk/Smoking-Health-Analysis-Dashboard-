# Smoking and Health Analysis Dashboard

**Sapphire IQ · Healthcare Analytics**

An interactive Power BI dashboard that explores how smoking behaviour relates to health outcomes across a dataset of **10,000 patients**. It brings together patient demographics, smoking habits, exposure levels, blood pressure risk, cholesterol and diagnosed conditions on a single page, with slicers for fast filtering.

![Smoking and Health Dashboard](Smoking%20and%20Health%20Dashboard.png)

📊 **Power BI file:** [Smoking_and_Health_Analysis_Dashboard.pbix](Smoking_and_Health_Analysis_Dashboard.pbix)

---

## Project Overview

| Item | Detail |
|---|---|
| **Tool** | Microsoft Power BI Desktop |
| **Language** | DAX (measures and calculated columns) |
| **Dataset** | 10,000 patient records (CSV), one table: `Smoking_Health_Analysis` |
| **Report** | Single page, 16:9 (1920 × 1080) |
| **Domain** | Healthcare analytics |

## Business Questions

- How many patients smoke, and how does smoking status split across the population?
- Does the average number of cigarettes per day differ by smoking status?
- Which age groups have the most current smokers?
- How do cholesterol levels vary across blood pressure risk categories?
- How does exposure level relate to having a diagnosed health condition?
- Which organs are most affected, and what conditions are diagnosed in each?

## Dashboard Features

### KPI Cards
- **Total Patients**
- **Current Smokers**
- **Patients with Organ Diagnoses**
- **Patients with a Health Condition**

### Interactive Slicers (dropdown)
- Age Group
- Smoking Status
- Gender
- Region

### Visuals

| Visual | Chart type | What it shows |
|---|---|---|
| Smoking status split | Donut chart | Share of patients by smoking status |
| Avg cigarettes per day | Clustered bar | Average daily consumption by smoking status |
| Current smokers by age group | Clustered column | Where smoking is concentrated across age bands |
| Avg cholesterol by BP risk | Clustered column | Cholesterol across blood pressure risk categories |
| Conditions by diagnosed organ | 100% stacked bar | Mix of health conditions within each diagnosed organ |
| Exposure level vs condition | Clustered column | Patient counts by exposure level, split by whether a condition is present |

All visuals cross-filter, so selecting a slicer value or chart element updates the whole page.

## Data Model

A single fact table, **`Smoking_Health_Analysis`**.

**Fields used:** `Age Group`, `Gender`, `Region`, `Smoking_Status`, `BP Risk Category`, `Exposure Level`, `Has Condition`, `Diagnosed_Organ`, `Health_Condition`

**DAX measures:**

- `Total Patients`
- `Current Smoker`
- `Patients with Organs`
- `Patient With condition`
- `Avg Cholesterol`
- `Avg Cigarettes per day`

Derived categories such as age group, blood pressure risk and exposure level are built as calculated columns so they can be used directly in slicers and chart axes.

## How to Use

1. Download [`Smoking_and_Health_Analysis_Dashboard.pbix`](Smoking_and_Health_Analysis_Dashboard.pbix).
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Use the slicers at the top to filter by age group, smoking status, gender or region.
4. Click any chart element to cross-filter the rest of the page.

## Repository Structure

```
├── Smoking_and_Health_Analysis_Dashboard.pbix
├── Smoking and Health Dashboard.png
└── README.md
```

## Skills Demonstrated

- Data modelling and cleaning in Power BI
- DAX measures and calculated columns
- KPI design and chart selection
- Interactive dashboard layout and slicer-driven filtering
- Translating a healthcare dataset into business questions

## Author

**Anmol**, aspiring Data Analyst  
Project completed as part of the **Sapphire IQ** data analytics internship programme.

> **Note:** The dataset is used for learning and portfolio purposes only. Findings should not be treated as medical advice.
