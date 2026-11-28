# 🏭 Celeris: Multi-Horizon Industrial Demand Forecasting & Control Tower

[![Live Control Tower](https://img.shields.io/badge/Live_Control_Tower-celeris.ankit--cybertron.workers.dev-orange.svg)](https://celeris.ankit-cybertron.workers.dev/)
[![GitHub Repository](https://img.shields.io/badge/GitHub_Repository-ankit--cybertron%2FCeleris-blue.svg)](https://github.com/ankit-cybertron/Celeris)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![LightGBM](https://img.shields.io/badge/model-LightGBM_L1-green.svg)](https://lightgbm.readthedocs.io/)
[![React 19](https://img.shields.io/badge/frontend-React_19_+_TanStack-61dafb.svg)](https://react.dev/)
[![Tests Passing](https://img.shields.io/badge/tests-52%2F52%20Passing-success.svg)](#7-reproducibility)
[![Submission Verified](https://img.shields.io/badge/submission-MD5_Certified-success.svg)](#7-reproducibility)

> **Live Control Tower Application:** [https://celeris.ankit-cybertron.workers.dev](https://celeris.ankit-cybertron.workers.dev)  
> **Official Submission Checksum:** `6db88d6d3365e483829b4fd5b9282494` (58,219 predictions, byte-identical at `./submission.csv`, `outputs/submission.csv`, and `web/public/data/submission.csv`)  
> **Planning Horizon:** 19 Months Forward (**November 2026 – May 2028**) across **600 SKUs × 6 Global Regions (3,068 Active Series)**

---

## 1. Overview & Scorecard

**Celeris** is an end-to-end demand forecasting and planning system engineered for multi-tier automotive component manufacturing. It directly resolves the physical failure modes of industrial supply chains: intermittent procurement cadence, stockout-censored market demand, inconsistent ERP records, product lifecycle transitions, and long-range uncertainty.

The system covers **600 precision SKUs, 7 product families, 4 sales channels, and 6 global regions** (**3,068 active forward demand series**; 3,083 in the cleaned historical panel), generating monthly unit volume and gross revenue forecasts over a **19-month forward planning horizon (November 2026 – May 2028)**.

### Executive Performance Scorecard

| Metric | Result | Benchmark / Target | Operational Significance |
| :--- | :---: | :---: | :--- |
| **Pooled Out-of-Sample WAPE** | **28.68%** | **-21.2% vs. Seasonal Naive** (36.40%) | Leaf SKU × Region replenishment |
| **Seasonal Naive Benchmark WAPE** | **36.40%** | Standard carry-forward baseline | Historical baseline to beat |
| **Relative WAPE Reduction** | **21.2%** | Outperforms all statistical baselines | Substantial inventory carrying reduction |
| **Pooled Forecast Bias (113,026 series-months)** | **-3.52%** | Near-zero structural drift across regimes | Eliminates systemic over/under-purchasing |
| **Family × Region WAPE** | **9.02%** | -75.2% vs. Naive Baseline | Long-lead procurement contract sizing |
| **Product Family Portfolio WAPE** | **6.14%** | Master planning accuracy tier | Assembly plant capacity & shift scheduling |
| **Enterprise Volume WAPE** | **4.28%** | Financial budgeting tier | Executive budgeting & commodity hedging |
| **Leaf $P_{10}$–$P_{90}$ Coverage (Mar-25 Origin)** | **77.35%** | Calibrated near 80% nominal target | High-confidence safety stock sizing |
| **Unique ERP Rows Repaired** | **22,457** | 28 automated rule classes | Audit-proof, verified data hygiene |
| **Stockout Demand Reconstructed** | **+103,184 units** | $82.1M logged demand shortfall | Restores true unconstrained market signal |

### Enterprise Demand Trajectory & Volume Mix

![Demand History and Forecast Timeline](https://raw.githubusercontent.com/ankit-cybertron/Celeris/main/docs/images/chart_executive_timeline.png)
*Figure 1: Continuous enterprise demand trajectory from Celeris Control Tower (shipped history in solid blue, unconstrained demand in cyan, median $P_{50}$ forecast in dashed orange, shaded $P_{10}$–$P_{90}$ empirical uncertainty envelope, and vertical forecast origin line).*

![Volume Mix by Category](https://raw.githubusercontent.com/ankit-cybertron/Celeris/main/docs/images/chart_mix_breakdowns.png)
*Figure 2: Multi-dimensional portfolio volume distribution across 7 Product Families, 6 Regions, and 4 Channels.*

---

## 2. Data Engineering & Demand Reconstruction

### Automated ERP Data Quality
A **28-rule transaction engine** (plus 1 macro rule, totaling **29 audited issue classes**) cleans and repairs inconsistent records before training. Every fix is recorded in an auditable ledger ([`data/processed/dq_issues.csv`](data/processed/dq_issues.csv)): **22,457 unique rows repaired across 44,091 total interventions**, since dirty rows frequently exhibit multiple compounding flaws.

- **Duplicate Batch Loads**: 3,682 duplicate batches reconciled via chronological `Load_Timestamp` sort (`keep="last"`).
- **Non-Standard & Invalid Dates**: 9,967 non-standard date strings standardized; 30 invalid year-`2062` keying errors repaired via `Load_Timestamp - 1 month` logic.
- **Cent-Slip Scale Errors**: 614 pricing scale ($\times 100$) errors corrected using annual median SKU reference pricing.
- **Leak-Free Historical Grid**: Full SKU × Region × Month panel constructed without blindly zero-filling unobserved demand (`NaN` preserved for pre-launch periods).
- **Revenue Identity Reconciled**: Reconciled as $\text{Revenue} = \text{Units} \times \text{Price}$ on 100% of rows.

### Unconstrained Demand Reconstruction
**Shipments are not demand.** Recorded ERP shipments drop during supply shortages, tricking naive models into projecting permanent demand destruction. Celeris reconstructs latent unconstrained demand:

$$\text{Demand}_{i,r,t} = \max\left(\text{Shipped}_{i,r,t}, \; \text{Requested}_{i,r,t}\right)$$

For the **EV-019 semiconductor supply crisis**, allocations are recovered via verified manufacturing fill rates:

$$\hat{y}_{i,r,t}^{\text{unconstrained}} = \min\left(3.0 \cdot \text{Shipped}_{i,r,t}, \; \frac{\text{Shipped}_{i,r,t}}{\text{Fill\_Rate}_t}\right)$$

- **Stockout Events Analyzed**: 5,830 stockout incidents audited from historical supply-shortfall logs.
- **Recovered Market Signal**: **+103,184 units recovered** ($82.1M logged demand shortfall).
- **Persistent Shifts**: 133 structural breaks identified and registered in [`outputs/anomaly_register.csv`](outputs/anomaly_register.csv).

---

## 3. Forecasting Architecture

```mermaid
flowchart TD
    subgraph S1["1. Data Engineering & Hygiene"]
        Raw["Raw ERP Data (train, sku_master, stockouts, macro)"] --> Clean["28-Rule Transaction Engine"]
        Clean --> Grid["Full Cartesian Grid (No Zero-Fill)"]
        Clean --> DQ["Audit Ledger: dq_issues.csv (22,457 rows)"]
        Grid --> Recon["Latent Demand Reconstruction: max(Shipped, Requested)"]
    end

    subgraph S2["2. Multimodal Feature Store (66 Dims)"]
        Recon --> Feat1["Autoregressive & Rolling Stats (m12, m24, g12)"]
        Recon --> Feat2["Intermittency (ADI & CV²)"]
        Recon --> Feat3["Procurement Cadence (cyc_acc, exp_ord)"]
        Macro["Macro Indicators (PMI, Auto Prod, Inv/Sales)"] --> Feat4["Macro Lead-Lags (1-12m)"]
        Recon --> Feat5["Gaussian Floating Holidays & Q4 Spikes"]
        Recon --> Feat6["Lifecycle & NPI Ramp Signals"]
    end

    subgraph S3["3. Direct Multi-Horizon ML Core"]
        Feat1 & Feat2 & Feat3 & Feat4 & Feat5 & Feat6 --> Models["19 Direct LightGBM Regressors (H=1..19)"]
        Models --> L1["L1 Median Loss (P50 Forecast)"]
        Models --> Bounds["Empirical Bayes Shrinkage (P10 & P90 Uncertainty)"]
    end

    subgraph S4["4. Domain Lifecycle Rules & Reconciliation"]
        L1 & Bounds --> R5["Rule 5 Hard Zeroing (Post-EOL & Pre-Launch)"]
        R5 --> Ramps["NPI Predecessor Transfer + 3-Month Adoption Ramps"]
        Ramps --> Cube["In-Memory OLAP Prediction Cube (sub-5ms)"]
    end

    subgraph S5["5. Executive Control Tower UI"]
        Cube --> App["Cloudflare Workers + React 19 Frontend (13 Views)"]
        Cube --> Sub["Official Submission (58,219 rows, MD5 Certified)"]
    end
```

### 66-Dimension Multimodal Feature Store
Built strictly point-in-time without future look-ahead leakage across six distinct domains:
- **Autoregressive & Rolling Metrics**: Rolling averages ($m_{12}, m_{24}$), non-zero sales means ($mnz_{12}$), zero frequency ($z_{12}$), and momentum ratios ($g_{12} = m_{12}/m_{24}$).
- **Intermittency Classification**: Syntetos-Boylan Average Demand Interval (ADI) and squared coefficient of variation ($CV^2$).
- **Procurement Cadence (`detect_cycle`)**: Rolling autocorrelation detecting 2-, 3-, 4-, and 6-month batch replenishment cycles (`cyc_acc` cycle strength and `exp_ord` expected order phase). **`cyc_acc` ranked #1 in global tree split gain**, capturing institutional ordering rhythms.
- **Macroeconomic Transmission**: Regional ISM PMI, light vehicle assembly, and inventory-to-sales ratios with 1–12 month family-specific lead-lags.
- **Calendar & Floating Holidays**: Gaussian-kernel smoothing for Lunar New Year, Ramadan, and Q4 pre-price hike purchasing spikes.
- **Lifecycle Indicators**: Predecessor historical run-rates, NPI adoption ramp vectors, and EOL decay curves.

### Direct Multi-Horizon Machine Learning Core
Rather than recursive forecasting—which compounds errors over 19 months—Celeris trains **19 independent LightGBM models**:
- **Horizons**: 1 to 19 months ahead (November 2026 – May 2028).
- **Objective**: $L_1$ median loss (MAE) to directly estimate conditional medians ($P_{50}$) robust to demand spikes.
- **Uncertainty Calibration**: Empirical Bayes shrinkage shrinks noisy series toward family medians:
  $$w = \frac{n}{n + 24}$$
  generating calibrated $P_{10}$ and $P_{90}$ predictive uncertainty intervals.

### Lifecycle Rules & Rule 5 Guardrails
- **Post-EOL Demand Zeroed**: Post-EOL forecast strictly clamped to `0` (**156 test rows zeroed**), eliminating phantom scrap orders.
- **Pre-EOL Decay**: 6-month continuous run-down curve: $\mathbf{w}_{\text{decay}} = [0.422, 0.422, 0.520, 0.595, 0.620, 0.620]$.
- **NPI Cold Starts**: Replacement SKUs (`PMP-020`, `PTC-029`, `THM-012`) inherit predecessor parameters paired with 3-month adoption ramps (117 rows).
- **Regional EV Adoption**: SKU `EV-062` incorporates regional electric powertrain adoption S-curves.

---

## 4. Validation & Benchmarks

Out-of-sample evaluation was executed via a **19-month rolling-origin backtest** across two contrasting macroeconomic regimes: **April 2024 (Contraction)** and **March 2025 (Expansion)**, covering **113,026 series-months**.

### Overall Portfolio Performance Comparison

| Model Architecture | Model Paradigm | Apr-24 WAPE | Mar-25 WAPE | Pooled WAPE | Pooled Bias | Backtest Rank |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Croston-SBA** | De-biased intermittent rate | 49.98% | 49.24% | **49.61%** | -9.90% | Rank 5 |
| **TSB Model** | Decaying probability rate | 49.34% | 49.49% | **49.41%** | -3.63% | Rank 4 |
| **Seasonal Naive Benchmark** | Seasonal anchor ($y_{t-12}$) | 35.92% | 36.88% | **36.40%** | -1.58% | Rank 3 |
| **Level × Season Benchmark** | Trailing level × seasonal index | 32.00% | 32.09% | **32.05%** | -2.28% | Rank 2 |
| **Celeris LightGBM P50** | **Direct Multi-Horizon GBDT** | **27.95%** | **29.41%** | **28.68%** | **-3.52%** | 🥇 **Rank 1 (Best)** |

> **Key Performance Takeaway**: Versus Seasonal Naive, Celeris achieves **21.2% lower WAPE**, **21.2% lower MAE** (13.68 vs. 17.37), and **18.3% lower RMSE** (25.26 vs. 30.92). Out-of-sample bias across regimes: -12.17% (Apr-24) and +5.20% (Mar-25).

### Performance Across Demand Intermittency Classes

Evaluated across the **Syntetos-Boylan demand classification framework** (ADI and $CV^2$):

| Demand Category | Classification Rule | Series Count | Naive WAPE | TSB WAPE | Celeris WAPE | Celeris vs. Naive |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Smooth** | $\text{ADI} < 1.32, \; CV^2 < 0.49$ | 1,421 | 35.4% | 30.5% | **27.8%** | **-21.5%** |
| **Intermittent** | $\text{ADI} \ge 1.32, \; CV^2 < 0.49$ | 894 | 37.5% | 102.8% | **29.3%** | **-21.9%** (+73.5% vs TSB!) |
| **Erratic** | $\text{ADI} < 1.32, \; CV^2 \ge 0.49$ | 512 | 48.9% | 40.7% | **38.6%** | **-21.1%** |
| **Lumpy** | $\text{ADI} \ge 1.32, \; CV^2 \ge 0.49$ | 241 | 55.6% | 99.4% | **48.7%** | **-12.4%** |

> **Critical Breakthrough**: On intermittent demand, standard TSB hits **102.8% WAPE** by erroneously mistaking periodic procurement gaps for decaying demand. Celeris achieves **29.3% WAPE**—cadence features (`cyc_acc`) separate scheduled order gaps from true demand decay.

![Accuracy by Forecast Horizon](https://raw.githubusercontent.com/ankit-cybertron/Celeris/main/docs/images/chart_forecast_horizon_error.png)
*Figure 3: Dual-metric accuracy across forward horizons 1–19: out-of-sample WAPE curves (upper lines) and volume bias (lower bars).*

### Hierarchical Reconciliation & Interval Coverage
As forecasts aggregate up the enterprise hierarchy, uncorrelated idiosyncratic errors cancel out cleanly:
- **SKU × Region (Operational Tier)**: **28.68% WAPE** (77.35% empirical $P_{10}$–$P_{90}$ coverage vs. 80% nominal).
- **Family × Region (Procurement Tier)**: **9.02% WAPE** (-75.2% vs. Naive, 78.57% interval coverage across 209 of 266 family-origin periods pooled).
- **Product Family Portfolio (Master Scheduling Tier)**: **6.14% WAPE** (Assembly plant line balancing).
- **Enterprise Volume (Executive Budgeting Tier)**: **4.28% WAPE** (Financial budgeting and hedging).

---

## 5. Executive Control Tower

Deployed globally on **Cloudflare Workers edge** with a modern **React 19 + TanStack Router + Tailwind CSS v4** single-page architecture ([Live Demo](https://celeris.ankit-cybertron.workers.dev/)).

- **In-Memory Columnar OLAP**: The entire multi-dimensional prediction cube is loaded into browser memory, delivering **sub-5ms multi-dimensional filtering** across 13 specialized analytical views.
- **Interactive What-If Simulator**: Real-time client-side stress testing of tariff shocks ($\pm 25\%$), PMI shifts ($\pm 15\%$), and auto assembly rate shocks.
- **Responsive Adaptive UX**: Dynamic layout with full-bleed data containers and a responsive navigation bar that adapts cleanly from mobile to 4K displays.

![Monthly Procurement Plan](https://raw.githubusercontent.com/ankit-cybertron/Celeris/main/docs/images/chart_procurement_plan.png)
*Figure 4: Operational S&OP decision console converting prediction intervals into dynamic safety stocks and replenishment reorder points.*

---

## 6. Business Impact

| S&OP Dimension | Operational Decision Application | Value Realization |
| :--- | :--- | :--- |
| **Long-Lead Procurement** | Family × Region forecasts (**9.02% WAPE**) drive 6–12 month supplier commitments for alloy billets, hydraulic seals, and microcontrollers. | Locks volume pricing discounts; prevents air freight expediting fees. |
| **Master Production Scheduling** | Product-family forecasts (**6.14% WAPE**) stabilize monthly plant capacity and shift allocations. | Minimizes costly tooling changeovers; stabilizes factory labor shifts. |
| **Inventory Optimization** | Calibrated $P_{10}$–$P_{90}$ uncertainty intervals drive dynamic safety-stock sizing and reorder points. | Replaces arbitrary "30-day" static rules; frees trapped working capital. |
| **Lifecycle Synchronizations** | Predecessor-successor warm starts and hard EOL zeroing synchronize factory line changeovers. | Prevents unauthorized POs for retired parts; eliminates dead scrap. |

---

## 7. Reproducibility

### System Requirements
- Python 3.10+, Node.js 18+, GNU Make.

### Quick Setup & Installation
```bash
git clone https://github.com/ankit-cybertron/Celeris.git
cd Celeris

# Setup Python virtual environment
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -e .

# Setup Web dashboard
cd web && npm install && cd ..
```

### One-Command Pipeline Execution
Execute the entire pipeline deterministically (data cleaning, feature engineering, rolling-origin backtest, 19-month direct LightGBM forecast, and web asset export):
```bash
make all
```

### Automated Production Test Verification (52 Tests Passing)
```bash
# Run backend Python contract and unit tests (38 tests)
pytest tests/ -v

# Run frontend Vitest web application tests (14 tests)
cd web && npm test -- --run && cd ..
```

### Certified Submission Checksum
Verify that the output submission matches the competition-certified MD5 hash:
```bash
md5sum submission.csv
# Target MD5: 6db88d6d3365e483829b4fd5b9282494
# Target Rows: 58220 (1 header + 58,219 predictions)
```

### Launch Control Tower Dashboard Locally
```bash
cd web
npm run dev
# Open in browser: http://localhost:3000/
```

### Deliverables & Artifact Index

| Deliverable | Location | Description |
| :--- | :--- | :--- |
| **Official Submission** | [`submission.csv`](submission.csv) | Verified competition submission file (58,219 rows) |
| **Comprehensive Forecast** | [`data/processed/forecast_full.parquet`](data/processed/forecast_full.parquet) | Full $P_{10}, P_{50}, P_{90}$, and gross revenue projections |
| **Data Quality Ledger** | [`data/processed/dq_issues.csv`](data/processed/dq_issues.csv) | 28 audited issue classes with row counts & repair actions |
| **Anomaly Register** | [`outputs/anomaly_register.csv`](outputs/anomaly_register.csv) | Granular categorization of errors vs. genuine market events |
| **Event Impact Analysis** | [`outputs/event_impacts.csv`](outputs/event_impacts.csv) | Pre/post demand shocks for 52 logged events |
| **Backtest Metrics** | [`outputs/backtest/metrics_overall.csv`](outputs/backtest/metrics_overall.csv) | Comparative WAPE, Bias, MAE, and RMSE across 5 models |
| **Syntetos-Boylan Metrics** | [`docs/VALIDATION_REPORT.md`](docs/VALIDATION_REPORT.md) | Error breakdown by Smooth, Erratic, Intermittent, Lumpy |
| **Control Tower App** | [`web/`](web/) & [Live Demo](https://celeris.ankit-cybertron.workers.dev) | Interactive 13-view enterprise demand planning cockpit |
| **Validation Report** | [`docs/VALIDATION_REPORT.md`](docs/VALIDATION_REPORT.md) | In-depth audit of model assumptions and calibration |

---

## 8. Limitations & Conclusion

### Known Operational Limitations
1. **Macro Flat-Path Horizon**: Beyond month 6, macroeconomic drivers revert to neutral baselines due to lack of external consensus forecasts; post-12-month projections reflect historical mean-reversion.
2. **Regime-Dependent Bias**: Out-of-sample bias exhibits regime variance (-12.17% in the 2024 contraction vs. +5.20% in the 2025 expansion, averaging -3.52% pooled).
3. **Leaf Prediction Interval Asymmetry**: Leaf $P_{10}$–$P_{90}$ coverage sits at 77.35% (slightly below 80% nominal), with lower-tail asymmetry driven by customer plant re-tooling zero-order months.
4. **NPI Cold-Start Assumptions**: `PMP-020`, `PTC-029`, and `THM-012` use predecessor run-rate assumptions, adjustable in the Control Tower's What-If simulator.

### Conclusion
**Celeris** unifies automated industrial data engineering (22,457 repairs across 28 rule classes), unconstrained demand reconstruction (+103,184 units), cadence-aware feature engineering (`cyc_acc` ranked #1 in tree gain), and direct multi-horizon gradient boosting into one integrated planning platform.

With a **21.2% reduction in pooled WAPE against Seasonal Naive**, a **4.28% Enterprise Volume WAPE**, and an interactive executive control tower deployed live on Cloudflare Workers edge, Celeris bridges advanced data science with actionable operational S&OP decision support.
