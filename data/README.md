# Data files

Per-airport progress snapshots. Each file is named `<ICAO>_progress.json`, where
`<ICAO>` is the airport's ICAO code (e.g. `KATL` = Atlanta, `KAUS` = Austin).

## Format

```json
{ "last_done": "2026-06", "total_observations": 55444 }
```

| Field                | Type    | Description                                  |
| -------------------- | ------- | -------------------------------------------- |
| `last_done`          | string  | Last processed period, `YYYY-MM`.            |
| `total_observations` | integer | Cumulative number of observations processed. |

> The ICAO code is taken from the **filename**, not from the JSON body.

## Supabase

These files are loaded into the `public.airport_progress` table:

| Column               | Type          | Source                       |
| -------------------- | ------------- | ---------------------------- |
| `airport`            | `text` (PK)   | ICAO code from the filename  |
| `last_done`          | `text`        | `last_done`                  |
| `total_observations` | `bigint`      | `total_observations`         |
| `updated_at`         | `timestamptz` | load time (default `now()`)  |

The table has Row Level Security enabled with a public **read-only** policy, so the
data is available through Supabase's auto-generated REST API:

```
GET /rest/v1/airport_progress?select=*
```
