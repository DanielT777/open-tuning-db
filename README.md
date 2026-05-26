# Open Tuning DB

Open-source dataset of engine reprogramming stage gains (Stage 1, Stage 2, ethanol E85 conversion, Eco Tuning, gearbox remap) for **10,866 powertrains** across **83 brands** and **964 models** sold on the European market.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![Rows](https://img.shields.io/badge/rows-10866-blue)
![Brands](https://img.shields.io/badge/brands-83-green)
![Models](https://img.shields.io/badge/models-964-green)

---

## Files

| File | Description |
|---|---|
| `engine-tuning-dataset.csv` | Main dataset — 10,866 rows, 15 columns |
| `engine-tuning-dataset.json` | Same dataset in JSON for programmatic use |
| `STATS.json` | Aggregated statistics (counts per brand, stage, etc.) |
| `LICENSE` | CC BY 4.0 license |

## Schema

| Column | Type | Description |
|---|---|---|
| `brand` | string | Manufacturer (`Audi`, `BMW`, `Volkswagen`...) |
| `brand_slug` | string | URL-safe brand slug |
| `model` | string | Model name (`RS3`, `Golf 8 GTI`, `308 GT`) |
| `model_slug` | string | URL-safe model slug |
| `generation` | string | Generation code + production years (`8Y 2021 -`) |
| `engine` | string | Powertrain (`2.5 TFSI`, `2.0 TDI 150`, `1.5 EcoBoost`) |
| `stage` | string | One of: `Stage 1` · `Stage 2` · `Stage 3` · `E85` · `Eco` · `Gearbox` |
| `stock_hp` | number \| empty | Factory horsepower (DIN) |
| `tuned_hp` | number \| empty | Horsepower after reprogramming |
| `gain_hp` | number \| empty | HP gain (`tuned - stock`) |
| `stock_nm` | number \| empty | Factory torque (Nm) |
| `tuned_nm` | number \| empty | Torque after reprogramming (Nm) |
| `gain_nm` | number \| empty | Torque gain (Nm) |
| `price_eur` | number \| empty | Indicative price in euros (VAT included) |
| `e85_compatible` | boolean \| empty | Whether ethanol E85 conversion is explicitly compatible |

Empty cells are intentional and meaningful: `Gearbox` entries typically only carry a price (no HP/Nm), and `e85_compatible = empty` means "unknown", not "incompatible".

## Sample

```csv
brand,brand_slug,model,model_slug,generation,engine,stage,stock_hp,tuned_hp,gain_hp,stock_nm,tuned_nm,gain_nm,price_eur,e85_compatible
Audi,audi,RS3,rs3,8Y 2021 -,2.5 TFSI,Stage 1,400,462,62,500,600,100,690,true
Audi,audi,RS3,rs3,8Y 2021 -,2.5 TFSI,Stage 2,400,510,110,500,650,150,1290,true
BMW,bmw,M2,m2,G87 2023 -,3.0 S58,Stage 1,460,545,85,550,720,170,890,true
Volkswagen,volkswagen,Golf 8 GTI,golf-8-gti,MK8 2020 -,2.0 TSI,Stage 1,245,305,60,370,440,70,490,true
Peugeot,peugeot,308 GT,308-gt,3 2021 -,1.2 PureTech,Stage 1,130,165,35,230,280,50,450,
Renault,renault,Mégane RS,megane-rs,4 2018 - 2023,1.8 TCe,Stage 1,280,340,60,390,460,70,590,true
```

## Stats

- **10,866** rows (powertrain × stage)
- **964** distinct models
- **83** brands
- Stage breakdown:
  - `Stage 1` — 7,937
  - `Gearbox` — 1,531
  - `Stage 2` — 1,144
  - `Eco` — 243
  - `E85` — 11 (E85 fitness is more commonly indicated via the `e85_compatible` flag)

## Usage

### Python (pandas)

```python
import pandas as pd

df = pd.read_csv('engine-tuning-dataset.csv')

# Average Stage 1 HP gain per brand (top 10)
df[df['stage'] == 'Stage 1'] \
    .groupby('brand')['gain_hp'].mean() \
    .sort_values(ascending=False).head(10)

# All Audi Stage 1 entries
audi_stage1 = df[(df['brand'] == 'Audi') & (df['stage'] == 'Stage 1')]
print(audi_stage1[['model', 'engine', 'stock_hp', 'tuned_hp', 'price_eur']])
```

### Node.js / TypeScript

```ts
import { readFileSync } from 'node:fs'

const data = JSON.parse(readFileSync('engine-tuning-dataset.json', 'utf-8'))

const bmwStage1 = data.filter(
  (r) => r.brand === 'BMW' && r.stage === 'Stage 1'
)
```

### SQL (DuckDB)

```sql
SELECT brand, AVG(gain_hp) AS avg_gain
FROM read_csv_auto('engine-tuning-dataset.csv')
WHERE stage = 'Stage 1'
GROUP BY brand
ORDER BY avg_gain DESC
LIMIT 10;
```

## Known limits

- Each row is a **market average**, not a measured dyno run. Values are indicative, not contractual.
- Prices can vary by **±20%** between professional workshops depending on ECU type, region, and parts.
- Some recent (2024–2026) and exotic powertrains may be missing or incomplete.
- The `e85_compatible` field is conservative: `true` only when explicitly stated. Empty does **not** imply incompatibility.
- `Stage 3` is underrepresented because it is typically quoted on a per-project basis.
- Some `Stage 2` rows carry HP/Nm but no price — the upgrade depends on chosen hardware (downpipe, intake, intercooler).
- Generation strings come from the source and may include leftover whitespace (e.g. `8Y 2021 -`). Clean as needed.

## License

This dataset is published under the **Creative Commons Attribution 4.0 International ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))** license.

You are free to share, adapt, and use it for any purpose, including commercial, provided you credit the source.

### Suggested citation

```
Open Tuning DB (2026). Engine Tuning Stage Gains Dataset.
10,866 European powertrains with Stage 1 / Stage 2 / E85 / Eco gains.
Licensed under CC BY 4.0.
```

```bibtex
@dataset{open_tuning_db_2026,
  title   = {Open Tuning DB — Engine Tuning Stage Gains Dataset},
  year    = {2026},
  note    = {10,866 European powertrains across 83 brands and 964 models},
  license = {CC-BY-4.0}
}
```

## Disclaimer

This dataset is provided for **statistical and informational purposes only**. It is neither a quote, a guarantee, nor a technical recommendation.

Engine reprogramming may affect manufacturer warranty, must be reported to your insurer in most jurisdictions, and is subject to local regulations. Disabling emissions devices (DPF, EGR, AdBlue) is **illegal on public roads** in many countries, including France. The authors disclaim all liability arising from use of this data.

## Changelog

- **v1.0** (2026-05) — Initial release: 10,866 rows, 83 brands, 964 models.
