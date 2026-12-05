# HSGT Capital Flows — Stock Connect Capital Flows

## Background — China's Cross-Border Connect

**Stock Connect (沪深港通, "HSGT")** is the primary channel through which foreign investors can trade Chinese A-shares and mainland investors can trade HK stocks. Launched in 2014 (Shanghai-HK) and 2016 (Shenzhen-HK).

### Two directions
- **Northbound (北向)**: Hong Kong to mainland China (A-shares).
- **Southbound (南向)**: Mainland China to Hong Kong (HK stocks).

### Key fields explained
- **`north_money`**: Raw northbound aggregate (CNY millions). From 2024-08-19 it reports daily gross turnover, not net buying. Do not join it with earlier net-flow data as a continuous series.
- **`south_money`**: Raw southbound aggregate. Verified samples (e.g. 2026-12-04) reflect cumulative net turnover (HKD hundreds of millions), not daily net buying. Check historical definitions by date.
- **`hgt_ss`**: Northbound via Shanghai (CNY millions), from Tushare `hgt` when available.
- **`hgt_sz`**: Northbound via Shenzhen (CNY millions), from Tushare `sgt` when available.
- **`ggt_ss`**: HK-Shanghai connect, southbound (mainland → HK via Shanghai).
- **`ggt_sz`**: HK-Shenzhen connect, southbound (mainland → HK via Shenzhen).

### Caveats
- This is **aggregate** data; per-stock holdings are in `northbound_holdings` / `southbound_holdings`.
- From 2024-08-19, both northbound channel fields represent turnover when available. Never infer buying direction from turnover or subtract one channel from the other to estimate net buying.
- Verified historical channel values were backfilled where available; coverage is partial. If a channel is null, report it as unavailable. Do not fill it with zero or derive it from the aggregate.
- Connect quotas (daily caps) exist but are rarely hit nowadays.
- During Chinese national holidays, the connect may be partially suspended even if HK is open.


## SDK Method

```python
client.moneyflow_hsgt(start_date=None, end_date=None, trade_date=None)
```

## Returns

`pd.DataFrame` — columns: trade_date, hgt_ss, hgt_sz, ggt_ss, ggt_sz, north_money, south_money. Returns empty DataFrame if no data.

## Example

```python
df = client.moneyflow_hsgt(trade_date="20240819")
if df.empty:
    print('No matching data. Check the query dates.')
else:
    print(df[["trade_date", "north_money", "hgt_ss", "hgt_sz"]])
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `start_date` | str | None | Start date, YYYYMMDD |
| `end_date` | str | None | End date, YYYYMMDD |
| `trade_date` | str | None | Trading date YYYYMMDD (single day) |

## Response Fields

| Field | Description |
|-------|-------------|
| `trade_date` | Trading date |
| `hgt_ss`, `hgt_sz` | Northbound via Shanghai / Shenzhen (CNY millions); nullable |
| `ggt_ss`, `ggt_sz` | Southbound via Shanghai / Shenzhen; recent samples use HKD hundreds of millions |
| `north_money` | Northbound aggregate (CNY millions); gross turnover from 2024-08-19 |
| `south_money` | Southbound aggregate; recent samples are cumulative net turnover (HKD hundreds of millions) |

## Data Coverage

- From: 20141117
- One record per trading day
- API path: `GET /v2/flows/moneyflow-hsgt`
