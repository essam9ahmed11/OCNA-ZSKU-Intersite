# OCNA ZSKU Intersite Dashboard — Complete Learnings

## Project Overview
An intersite (plant-to-plant) fill rate analytics dashboard built on Databricks + Power BI, measuring **Volume Fill Rate (VFR)**, **Delivery Fill Rate (DFR)**, and **Weight Fill Rate (WFR)** across NA Supply Chain interplant shipments.

---

## 1. Infrastructure

| Component | Value |
|-----------|-------|
| Databricks Host | `https://adb-8755884253711570.10.azuredatabricks.net` |
| SQL Warehouse ID | `2627fd4c01a8c5a2` |
| UC Cluster | `0410-114414-f84upffw` (BU-Oral Care TAC, USER_ISOLATION) |
| Legacy Cluster | `0410-070509-5fhbpscx` (PS ACL — fails with UC_NOT_ENABLED) |
| Config File | `config.Json` — contains Databricks host + token |
| Python | `C:\Users\essam.ae\AppData\Local\Python\pythoncore-3.14-64\python.exe` |
| Email | Microsoft Graph API, client ID `14d82eec-204b-4c2f-b7e8-296a70dab67e`, MSAL device-code flow |
| GitHub | User: `essam9ahmed11` |

**Key lesson**: Always use a Unity Catalog (UC) enabled cluster. Legacy clusters fail with `UC_NOT_ENABLED`.

---

## 2. Key Tables

| Table | Purpose |
|-------|---------|
| `hive_metastore.userdb_essam_ae.OCNA_ZSKU_intersite_fnl` | Final output — shipment-level fill rates + opportunity |
| `cdl_ps_prod.gold_na_vfr.ods_vfr_na` | VFR source data |
| `userdb_essam_ae.ocna_lane_map_summary` | Lane map output |
| `userdb_essam_ae.ocna_voucher_type_diesel_cost` | Voucher diesel cost |
| `cdl_oss_prod.silver_sap_n6p.zvxx_tms1_cost` | TMS cost data |
| `cdl_oss_prod.silver_sap_n6p.zvxx_tms1_tv` | TMS transport vehicle data |

### Table Grain
- `OCNA_ZSKU_intersite_fnl` grain: **`sap_shipment_id + dlvry_doc_num + material_number`** (zero duplicates)
- Power BI table name: `Intersite_ZSKU_OCNA_fnl`

---

## 3. Notebook Bug Fixes (4 Bugs Found & Fixed)

### Bug 1–3: MAX → SUM Aggregation (Step 3: fnl_base)
- **Problem**: `MAX()` instead of `SUM()` for `pallet_opportunity`, `order_opportunity`, `cost_impact`
- **Impact**: Underreporting — MAX picks largest value per group instead of summing
- **Fix**: `MAX(x)` → `SUM(x)` for all three columns

### Bug 4: total_opportunity Double-Counting (Step 4: enriched)
- **Problem**: `total_opportunity = pallet_opportunity + order_opportunity + cost_impact` but pallet was already in order
- **Fix**: `total_opportunity = order_opportunity + cost_impact`

### Fixed File
`OCNA_ZSKU_intersite_fnl_EXPORT.sql` (~850 lines) — uploaded to Databricks object_id `3606840902365228`

---

## 4. TMS Voucher Fix (NB1)

- **Bug**: `SUM(total_voucher_amount)` summed header total per charge-detail row → **2× overcounting**
- **Fix**: `SUM(net_charge_payment_currency)` (charge-detail-level)
- **Validation**: Lane 1447→B278 — min=$473.55, max=$1,600.27, median=$484.11
- **Impact**: Total voucher cost corrected **$2.02B → $1.04B**

---

## 5. Lane Validation (OC-only, July 1 2025)

### Overall KPIs
| Shipments | DFR | VFR | WFR | Opportunity | Categories |
|-----------|-----|-----|-----|-------------|------------|
| 31,845 | 92.6% | 56.3% | 86.6% | $2,428,579 | 7 |

### 4 Validated Lanes vs NATO Dashboard

| Lane | Ships (Ours/NATO) | DFR | Opp (Ours/NATO) | Match |
|------|-------------------|-----|-----------------|-------|
| 5395→PD484 | 380/380 | 78.6% | $195,891/$195,891 | ✅ Exact |
| 5395→P7035 | 770/770 | 88.9% | $147,366/$147,366 | ✅ Exact |
| NEMC/PB278 | 1,952/1,959 | 95.7% | $85,601/$35,054* | ✅ DFR exact |
| DYMC/PB360 | 1,830/1,836 | 96.2% | $24,216/$9,924* | ✅ DFR exact |

### Key Discoveries
- **NEMC** = PB278 (SHIPPENSBURG-DC-PGDIS) — not labeled "NEMC" in the table, found by shipment count match
- **Date filter**: Numbers match **July 1, 2025** not June 1 — always validate date against benchmarks
- **~0.2% gap** in shipment counts from delivery-doc JOIN filtering

---

## 6. VFR/WFR Calculation Gotcha

- **Wrong**: Summing row-level VFR/WFR percentages → 967% VFR, 1634% WFR
- **Right**: Use `GVFR` and `GWFR` columns (shipment-level aggregated fill rates)
- **Correct**: VFR = 56.3%, WFR = 86.6%

---

## 7. Power BI DAX Measures Created

| Measure | Purpose |
|---------|---------|
| Focus Lanes Ranking HTML | Lanes ranked by [$opp fnl], TOP/MID/LOW badges, VFR/WFR/DFR |
| BU Category FR HTML | Side-by-side BU + Category panels with fill rates |
| Opp Bar HTML | HOPADE vs Order Creation stacked bar |
| Lane Scorecard HTML | Single-lane detail card |
| Material Analysis HTML | Per-material VFR/DFR/WFR/Ships/Opp, uses DISTINCTCOUNT(sap_shipment_id) |

### Core Measures
`[$opp fnl]`, `[DFR%]`, `[vfr%]`, `[wfr%]`

### HTML Visual Limitation
- HTML Content visuals are **sandboxed** (iframe) — cannot cross-filter
- Alternative: **Deneb** (Vega-Lite) supports cross-filtering but uses JSON, not HTML
- Decision: Kept HTML cards (simpler for display-only KPIs)

---

## 8. Lane Map Expansion

- Expanded from OC-only → **ALL interplant** intersite lanes
- Fuel coverage: **~106 → ~576 lanes**
- Remaining no-fuel lanes = small-volume edge cases
- CPC carrier rolls fuel surcharge into other cost components

### TMS Cost Logic
- Rule: by `def_paltyp` — if COF → `cost_cof`, else → `cost_pallet`
- Source tables: `zvxx_tms1_cost` vs `zvxx_tms1_tv`

---

## 9. Code Patterns

### Query Databricks SQL Warehouse
```python
import requests
resp = requests.post(
    f"{HOST}/api/2.0/sql/statements",
    headers={"Authorization": f"Bearer {TOKEN}"},
    json={"warehouse_id": "2627fd4c01a8c5a2", "statement": "SELECT ...", "wait_timeout": "60s"}
)
```

### Run Notebook via API
```python
resp = requests.post(
    f"{HOST}/api/2.1/jobs/runs/submit",
    headers={"Authorization": f"Bearer {TOKEN}"},
    json={"run_name": "run", "existing_cluster_id": CLUSTER_ID,
          "notebook_task": {"notebook_path": "/Users/essam.ae@pg.com/...", "source": "WORKSPACE"}}
)
```

### Send Email via Graph API
```python
import msal
app = msal.PublicClientApplication(CLIENT_ID, authority="https://login.microsoftonline.com/common", token_cache=cache)
token = app.acquire_token_silent(["Mail.Send"], account=accounts[0])
requests.post("https://graph.microsoft.com/v1.0/me/sendMail",
    headers={"Authorization": f"Bearer {token['access_token']}"},
    json={"message": {"subject": "...", "body": {"contentType": "HTML", "content": "..."}, 
          "toRecipients": [{"emailAddress": {"address": "essam.ae@pg.com"}}]}})
```

---

## 10. Key Files

| File | Purpose |
|------|---------|
| `OCNA_ZSKU_intersite_fnl_EXPORT.sql` | Fixed production notebook |
| `ocna_lane_map_notebook.py` | Production lane map |
| `Voucher_Type_Disel_Cost_ALL.sql` | Voucher diesel SQL |
| `_debug_tms_cost3.py` | TMS cost debugging |
| `config.Json` | Databricks credentials |
| `msal_graph_cache.bin` | Graph API token cache |

---

## 11. Dashboard Announcement Stats
- **31,845** shipments | **92.6%** DFR | **56.3%** VFR | **$2.4M** opportunity | **7** categories
