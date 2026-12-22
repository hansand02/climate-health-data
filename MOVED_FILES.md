# Moved files (original datasets from `main`)

When the datasets were reorganised by disease, the only files that already
existed on `main` were the three CHAP admin1 monthly datasets for Laos, Thailand
and Vietnam, and the Malawi malaria dataset (added upstream in `mwi/`). All
other datasets under `dengue/` and `malaria/` are new.

| Old path (`main`) | New path | Content |
|---|---|---|
| `lao/chap_LAO_admin1_monthly.csv` | `dengue/laos_1998-2010/chap_LAO_admin1_monthly.csv` | unchanged |
| `lao/chap_LAO_admin1_monthly.geojson` | `dengue/laos_1998-2010/chap_LAO_admin1_monthly.geojson` | unchanged |
| `lao/chap_LAO_admin1_monthly_schema.json` | `dengue/laos_1998-2010/chap_LAO_admin1_monthly_schema.json` | metadata edited |
| `tha/chap_THA_admin1_monthly.csv` | `dengue/thailand_1993-2022/chap_THA_admin1_monthly.csv` | unchanged |
| `tha/chap_THA_admin1_monthly.geojson` | `dengue/thailand_1993-2022/chap_THA_admin1_monthly.geojson` | unchanged |
| `tha/chap_THA_admin1_monthly_schema.json` | `dengue/thailand_1993-2022/chap_THA_admin1_monthly_schema.json` | metadata edited |
| `vnm/chap_VNM_admin1_monthly.csv` | `dengue/vietnam_1998-2010/chap_VNM_admin1_monthly.csv` | unchanged |
| `vnm/chap_VNM_admin1_monthly.geojson` | `dengue/vietnam_1998-2010/chap_VNM_admin1_monthly.geojson` | unchanged |
| `vnm/chap_VNM_admin1_monthly_schema.json` | `dengue/vietnam_1998-2010/chap_VNM_admin1_monthly_schema.json` | metadata edited |
| `mwi/chap_MWI_admin2_monthly.csv` | `malaria/malawi_2005-2023/chap_MWI_admin2_monthly.csv` | unchanged |
| `mwi/chap_MWI_admin2_monthly.geojson` | `malaria/malawi_2005-2023/chap_MWI_admin2_monthly.geojson` | unchanged |
| `mwi/chap_MWI_admin2_monthly_schema.json` | `malaria/malawi_2005-2023/chap_MWI_admin2_monthly_schema.json` | unchanged |
| `mwi/README.md` | `malaria/malawi_2005-2023/README.md` | unchanged |

## What changed in the schema files

All Malawi files, and the LAO/THA/VNM `.csv` and `.geojson` files, are
byte-identical to `main`. Only the three LAO/THA/VNM `_schema.json` files were
edited:

- `admin_geojson_file` now points to the GeoJSON file that sits next to the CSV
  (previously `LAO_ADM1.geojson` / `VNM_ADM1.geojson`, which do not exist; added
  for THA).
- `row_count` corrected to match the CSVs (LAO 2575 → 2808, VNM 9612 → 9828).
- Added `location_count` and `missing_disease_cases`.
- Field entries reordered to match the CSV column order.
- `rainfall` unit changed from `mm` to `mm/day`, with an added note.
