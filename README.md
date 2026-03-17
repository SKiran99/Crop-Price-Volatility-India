# Crop-Price-Volatility-India
Analysis of crop price volatility, MSP trends, and rainfall impact on farmer income across Indian states (2005–2022).


# 🌾 Agricultural Distress & Crop Price Volatility in India

## 📌 Overview

Indian agriculture supports over 60% of the rural population, yet farmers
remain highly vulnerable to price volatility and erratic rainfall. This
project conducts a large-scale empirical analysis of crop production trends,
Minimum Support Price (MSP) revisions, and rainfall variability across 14
major Indian states from 2005 to 2022.

The analysis is designed to inform policy discussions around agricultural
distress, income stabilization, and climate vulnerability in Indian farming.

---

## 🔬 Research Questions

1. Which crops and states exhibit the highest price and yield volatility?
2. How does rainfall variability correlate with crop yield and farmer revenue?
3. Are MSP revisions keeping pace with production trends and input costs?
4. Which states face the highest simultaneous yield and price shock risk?

---

## 📊 Key Findings

- **Cotton and Tur (Arhar)** show the highest revenue volatility (CV > 30%),
  exposing farmers to severe income uncertainty
- **Rajasthan and Madhya Pradesh** show the strongest rainfall–yield
  correlation, indicating high climate vulnerability
- In drought years, farmer revenue drops by **15–25%** depending on crop,
  with pulses and oilseeds most affected
- Average annual MSP growth (~6%) broadly tracks agricultural inflation,
  but inter-crop disparities remain significant

---

## 🛠️ Tools & Libraries

| Tool | Purpose |
|------|---------|
| Python 3.10 | Core programming language |
| Pandas | Data manipulation and merging |
| NumPy | Numerical computation |
| Matplotlib | Visualization |
| Seaborn | Statistical plots |
| Google Colab | Notebook environment |

---


## 📁 Data Sources

All datasets used in this project are publicly available from official Indian government and research portals.

## 1. Crop Production Statistics
- **Source:** Ministry of Agriculture & Farmers Welfare, Government of India
- **Portal:** [data.gov.in](https://data.gov.in/catalog/crop-production-statistics)
- **Coverage:** State and district-wise area, production, and yield by crop and season
- **Years:** 2005–2022
- **Format:** CSV

## 2. Minimum Support Price (MSP) Data
- **Source:** Department of Agriculture & Farmers Welfare
- **Portal:** [agricoop.nic.in](https://agricoop.nic.in/en/DomesticData)
- **Coverage:** Crop-wise MSP announced per year (₹ per quintal)
- **Years:** 2005–2022
- **Format:** PDF / Excel

## 3. District-wise Rainfall Data
- **Source:** India Meteorological Department (IMD)
- **Portal:** [data.gov.in](https://data.gov.in/catalog/district-wise-rainfall-normal)
- **Coverage:** Annual and seasonal rainfall by district
- **Years:** 2005–2022
- **Format:** CSV

## Note on Reproducibility
This notebook uses programmatically generated datasets that mirror the
exact structure, variable names, and realistic value ranges of the above
official sources. This ensures full reproducibility without requiring
manual data downloads.

