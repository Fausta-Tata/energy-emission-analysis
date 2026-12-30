# Industrial Energy Consumption & Carbon Emissions Analysis (Steel Industry)

An end-to-end exploratory data analysis (EDA) and energy efficiency audit examining 15-minute interval electricity usage, CO2 emissions, non-peak energy waste, and power factor compliance for a steel manufacturing facility in South Korea (Daewoo Steel).

> **Interactive Dashboard:** *[Coming Soon — Link to Tableau Public Dashboard]*  
> **Data Cleaning Notebook:** [`notebooks/01_data_cleaning.ipynb`](notebooks/01_data_cleaning.ipynb)  
> **EDA & Analysis Notebook:** [`notebooks/02_eda_and_analysis.ipynb`](notebooks/02_eda_and_analysis.ipynb)

---

## 1. Project Overview & Business Objectives
Industrial steel manufacturing is highly energy-intensive and subject to strict utility demand and power factor regulations. This project analyzes a full year of high-frequency operational data (`35,040` records at 15-minute intervals) to answer four core business questions:
1. **Trends & Seasonality:** When do energy consumption and carbon emissions peak or drop across months, days, and hours?
2. **Operational & Schedule Patterns:** How do load categories (`Light_Load`, `Medium_Load`, `Maximum_Load`) behave across weekdays, Saturdays, and Sundays?
3. **Non-Peak Waste Detection:** How much energy is consumed above safe standby levels during off-hours (`00:00–05:00`) and weekends?
4. **Power Factor Compliance (KEPCO):** When does the facility fall below South Korea's KEPCO reactive power standards, incurring avoidable utility surcharges?

---

## 2. Dataset & Methodology
- **Granularity:** 15-minute intervals over a 365-day period (`96` intervals/day).
- **Key Metrics:** Active energy (`energy_kwh`), carbon emissions (`co2_tons`), reactive power (`lagging_reactive_kvarh`, `leading_reactive_kvarh`), power factor efficiency (`lagging_efficiency_pct`, `leading_efficiency_pct`), and scheduled load type (`load_type`).
- **Key Analytical Standards:**
  - **Safe Standby Baseline (`P10 = 2.88 kWh`):** The 10th percentile represents the minimum safe standby load required to protect furnace equipment and critical systems; waste targets focus strictly on excess consumption above this floor.
  - **Outlier Detection (`Tukey's IQR`):** Contextual thresholds (`Q3 + 1.5 * IQR`) were applied separately to non-production windows to isolate unusual energy spikes.
  - **KEPCO Compliance Benchmarks:** Evaluated against South Korea's KEPCO industrial rules—**92% Lagging** (`08:00–22:00`) and **95% Leading** (`22:00–08:00`).

---

## 3. Executive Summary & Key Findings

### A. Totals, Trends & Patterns
- **Aligned Peaks, Divergent Lows:** Both metrics peaked in **January 2018** (`126,238.29 kWh` and `53.99 tCO2`). However, lowest energy occurred in **September 2018** (`57,883.07 kWh`), whereas lowest recorded emissions occurred in **December 2018** (`23.27 tCO2`) due to 2-decimal rounding on low-load intervals (`< ~11 kWh` rounds to `0.00 tCO2`).
- **Weekly & Daily Cadence:** Consumption peaks on **Thursday** (`35.11 kWh` avg) and drops to its lowest on **Sunday** (`7.55 kWh` avg). Overall, weekends consume **65.1% less energy** than weekdays.
- **Schedule Rules:** Hours `00:00–08:59` and `62` holidays/Sundays are locked under `Light_Load` tariffs, while daytime production shifts between `Medium_Load` and `Maximum_Load`.

### B. Non-Peak Waste & Weekend Context
- **Nighttime Baseload Drift:** While the safe standby baseline (`P10`) is **2.88 kWh** (`100,915.20 kWh/year` 24/7 baseload), weekday off-hours (`00:00–05:00`) average **5.41 kWh**—generating **18,452.10 kWh** in avoidable nighttime excess waste.
- **Weekend Spikes (`1,932` intervals > `7.52 kWh`):** Weekends account for **12.2% of annual energy** (`117,135.55 kWh`)—more than 4x the expected **3.0%** pure standby share.
- **Saturday vs. Sunday Split:** Disaggregating weekend spikes reveals that **Saturday** (`15.92 kWh` avg across 41 active Saturdays) functions as a **half-capacity production day** (`55,358.72 kWh` in `Medium/Maximum_Load`), whereas **Sunday** (`7.55 kWh` avg) represents true off-schedule waste (`22,739.26 kWh` across 21 Sundays).

### C. Power Factor Efficiency (KEPCO Standards)
- **Non-Compliant Months:** **October 2018** was the only month averaging below the 92% Lagging threshold (`90.36%`, violating the limit `59.33%` of daytime intervals), while **July 2018** was the only month below the 95% Leading threshold (`88.90%`).
- **Shift-Transition Drops:** Power factor penalties cluster almost entirely at two transition hours:
  - **08:00 AM (`72.97%` Lagging):** Inductive motors start up before reactive compensation engages.
  - **10:00 PM / 22:00 (`72.38%` Leading):** Capacitor banks remain active for an hour after production loads wind down.

---

## 4. Data Quality Audit Findings
Three data integrity anomalies were uncovered and accounted for during analysis:
1. **CO2 Sensor Glitch (`2018-01-02`):** Exactly **47 consecutive intervals** (`08:15–20:30`) recorded `0.00 tCO2` despite heavy loads up to `147.46 kWh`, slightly underreporting January's total emissions (`~1.7 tCO2`).
2. **Discretization Effect:** `co2_tons` is recorded in 8 discrete steps (`0.00` to `0.07 tCO2`), masking emissions on intervals below `~11 kWh`.
3. **Blackout / Logger Drop (`2018-11-07 00:00:00`) & Missing Gap (`2018-02-01`):** One full zero-reading timestamp and a missing date sequence on February 1 were identified and mitigated using percentile-based (`P10`, `IQR`) metrics.

---

## 5. Ranked Recommendations & Further Analysis

### Potential Reduction Opportunities (Ranked)
1. **Shift Partial Saturday Production (`~55,359 kWh` | `~24.9 tCO2`):** Consolidate scheduled Saturday `Medium_Load` (`18,147.12 kWh`) and `Maximum_Load` (`37,211.60 kWh`) operations into available weekday capacity (Mon–Fri) to eliminate weekend overtime and operating overhead.
2. **Eliminate Off-Schedule Sunday & `Light_Load` Spikes (`~33,731 kWh` | `~15.2 tCO2`):** Enforce heavy equipment lockout protocols on Sundays (`22,739.26 kWh`) and prior to `09:00 AM` on Saturdays (`10,991.52 kWh`).
3. **Trim Weekday Nighttime Baseload Excess (`18,452.10 kWh` | `~8.3 tCO2`):** Automate shutdown timers for non-essential lighting, air compressors, and auxiliary systems during `00:00–05:00` while maintaining the `2.88 kWh` safe standby floor.
4. **Automate Capacitor Bank Switching (KEPCO Surcharge Elimination):** Recalibrate the Automatic Power Factor Controller (APFC) to engage capacitor banks at **`08:00`** and disengage them at **`22:00`**, eliminating reactive power surcharges.

### Further Analysis (Next Steps)
- **Data Logger & Sensor Audit:** Investigate the root cause of the January 2 CO2 recording freeze, the November 7 zero-reading event, and the February 1 data gap.
- **Equipment Health Diagnostics:** Inspect capacitor bank hardware and heavy machinery performance during **July (`88.90%` Leading)** and **October (`90.36%` Lagging)** to rule out hardware degradation or production defects.

---

## 6. Repository Structure
```text
├── data/
│   ├── raw/                         # Original raw dataset (Steel_industry_data.csv)
│   └── processed/                   # Cleaned and enriched datasets ready for analysis & Tableau
├── notebooks/
│   ├── 01_data_cleaning.ipynb       # Data inspection, column standardization, and datetime parsing
│   └── 02_eda_and_analysis.ipynb    # Full Python EDA, statistical checks, and visualizations
└── README.md                        # Project documentation and executive findings
```

## 7. How to Run This Project

### Option A: Run Directly in Google Colab (Recommended)
1. Open [`notebooks/01_data_cleaning.ipynb`](notebooks/01_data_cleaning.ipynb) and click **"Open in Colab"** at the top of the page.
2. Upload the raw dataset (`Steel_industry_data.csv`) into the Colab session storage (or mount your Google Drive) and update the file path in the data-loading cell if needed and click **Runtime > Run all** (`Ctrl + F9`) to export the cleaned file into `data/processed/`.
4. Next, open [`notebooks/02_eda_and_analysis.ipynb`](notebooks/02_eda_and_analysis.ipynb) in Colab, load the cleaned dataset from `data/processed/`, and run all cells to reproduce the analysis and charts.

### Option B: Run Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Fausta-Tata/energy-emission-analysis.git
   cd energy-emission-analysis
   ```
2. **Install required Python libraries:**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. **Run the notebooks sequentially (`01` → `02`):**
   ```bash
   jupyter notebook
   ```

## 8. Tools & Technologies
- **Python:** `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`
- **Environment:** Google Colab, Git & GitHub
- **BI & Visualization:** Tableau Public *(in progress)*
