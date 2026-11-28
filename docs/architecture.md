# Architecture & system design

## 1. Requirements
**Functional**: clean 7 messy files; produce 58,219-row forecast (3,068 series × ≤19 months); explain anomalies; dashboard for planners; reproducible one-command run.
**Non-functional**: reproducible (seeded, config-driven); no look-ahead leakage; every cleaning decision auditable; runs on a laptop (<10 min, 2 cores); dashboard loads <10 s.
**Constraints**: individual entry, 8-day window (Nov 20–29 2026), metric unspecified (assume WAPE + bias), data is a single extract (no live source).

## 2. High-level design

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
Stages communicate only through files in `data/processed` and `outputs` → each stage is re-runnable and the dashboard needs no pipeline imports.

## 3. Data model
* **Series** = (`SKU_ID`, `Region`); 3,093 catalog series (3,083 with history + 10 launch series without history; exactly 3,068 of them are active in `test.csv` for forecasting). In the interactive dashboard cube, slicing by `(SKU, Region, Channel, Customer)` indexes 3,116 distinct multi-dimensional series combinations across history and forecast (3,068 active forecast series + 48 historical/pre-EOL slices). Attributes: family, powertrain, size, customer, channel.
* **Panel row** = (series, month): `Units_Clean`, `Demand_Unconstrained`, `Demand_Model` (capped spikes), `Price_Clean`, `Revenue_Clean`, `row_status` (`observed|missing|from_stockout_file`), `fix_flags`, stockout fields.
* **Matrix** `Y[series, month 0..112]` (2019-01…2028-05); `NaN` = unknown, never 0.

## 4. Deep dive
**Features (origin o, horizon h)**: means over 1/3/6/12/24 m, nonzero-mean, zero share, growth, series age; seasonal profile (≤ 3 prior years, window clipped at the origin); last-year-same-month values; ordering-cycle period/phase detected on the 24 months before o (`is_ord`, `exp_ord`); macro level at target and origin, YoY delta, 3-month momentum; regional holiday fraction; announced price rise (Sep–Dec) / post-rise January; months to EOL / since launch; categorical ids.
**Training**: rolling origins every 3 months from 2021-07; all horizons whose target ≤ last origin; ~970k rows × 66 features. **Event hygiene**: COVID, LatAm ERP gap and Nexon strike cells are masked (NaN) so the model doesn't learn them as seasonality.
**Intervals**: leaf P10/P90 from quantile models; aggregate intervals from empirical backtest actual/P50 ratios per hierarchy level × horizon bucket (summing leaf quantiles is too wide).
**Coherence**: leaf P50 are the forecast; every aggregate is a bottom-up sum.

## 5. Scale & reliability
Dataset is small (250k rows). Full run ≈ 4 min (clean 11 s, anomalies 3 s, backtest ≈ 75 s, forecast ≈ 85 s on 2 cores). Failure handling: forecast stage asserts row count, key order, column names vs `sample_submission.csv`, non-negativity; tests cover the contract. Determinism: seed in config.

## 6. Trade-offs
| Decision | Chosen | Alternative | Why |
|---|---|---|---|
| Model | one global GBM, direct horizons | per-series ETS/ARIMA; deep nets | 3k short, noisy, intermittent series; pooling wins; no recursion error |
| Intermittent demand | model + cycle features | Croston/TSB per series | cycle features gave no extra gain in backtest; Croston kept as future work |
| Intervals | quantile GBM + empirical aggregate scaling | conformal / simulation | cheap, honest at each level; coverage 77% shown |
| Dashboard | React (TanStack Start + Recharts) | Streamlit / Dash | Decoupled static JSON contract; instant client-side filtering; enterprise UI |
| Spikes | cap at 3× local median for training, keep in history | drop | real one-off orders exist but shouldn't be extrapolated |

## 7. What to revisit
Per-family/horizon bias calibration; more backtest origins; Croston/TSB blend; quantile calibration (conformal); a proper successor-ramp model if more pairs are available; hierarchical reconciliation (MinT) if aggregate accuracy is judged.
