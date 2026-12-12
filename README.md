# Balıkesir 150 km Earthquake Catalog Exploratory Analysis (2000–2025)

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)](https://matplotlib.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)

> Exploratory Data Analysis (EDA) of **792 earthquakes (M >= 3.0)** recorded between **2000 and 2025** within a **150 km radius of Balıkesir, Türkiye** using the USGS earthquake catalog.

---

## Key Findings

- **Data Cleaning & Encoding Repair:** Preserved structural historical `NaN` columns (`rms`, `aci_boslugu`, `istasyon_sayisi`) instead of naive `dropna()` to avoid dropping 600+ pre-2022 events, while repairing Turkish encoding corruption across **223 location rows** (e.g., unifying `S?nd?rg?` and `Sındırgı`).
- **Spatial Distance Feature Engineering:** Implemented the **Haversine formula** in NumPy to compute exact great-circle distance from Balıkesir center (`39.6484° N, 27.8826° E`) for every event.
- **2025 Seismic Surge:** All top-3 strongest earthquakes across the 25-year window (M6.2 Marmara Ereğlisi, M6.1 Bigadiç, M6.0 Sındırgı) occurred in **2025**, alongside **56 of 71** Sındırgı events (**78.9%**).
- **Shallow Depth Concentration:** All **22 earthquakes with M >= 5.0** occurred at shallow focal depths (**3.1–16.4 km**), while none of the 48 events deeper than 30 km exceeded M4.1.

---

## Visualizations

| Annual Earthquake Frequency (2000–2025) | Depth vs. Magnitude Relationship |
| :---: | :---: |
| ![Annual Count](images/grafik_1_yillik_deprem_sayisi.png) | ![Depth vs Magnitude](images/grafik_2_derinlik_buyukluk_iliskisi.png) |

| Magnitude Distribution | Magnitude Scale Boxplot Comparison |
| :---: | :---: |
| ![Magnitude Distribution](images/grafik_3_buyukluk_dagilimi.png) | ![Scale Boxplot](images/grafik_4_olcek_kutu_grafigi.png) |

---

## Files

- `balikesir_earthquake_analysis.ipynb` — Complete Jupyter Notebook with cleaning, Haversine computation, aggregations, and charts
- `data/P18_deprem_Balikesir_150km.csv` — Raw USGS catalog extract (792 rows)
- `data/temiz_veri.csv` — Cleaned & feature-engineered dataset

## Author

**Fatih Akın** · [GitHub](https://github.com/FatihAkin759)
