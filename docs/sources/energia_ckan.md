# Source: energia_ckan — fuel pump prices

> **Not in the daily run (checked 2026-12-28).** Two reasons:
>
> 1. `datos.energia.gob.ar` answers from Argentina and times out from GitHub's servers.
> 2. The portal replaced both resources: the ids below return 404. The new ones have no datastore,
>    so `datastore_search` cannot read them; they are only CSV downloads. Current prices is now
>    `3805dd67-4b26-456f-8d9f-261ccd37bb4a` and historical prices `d73d28c3-e8aa-45d6-a98c-ad38df501827`.
>
> To bring it back: read the CSV instead of the datastore, and run it from a machine in Argentina.
> Meanwhile the catalog publishes an empty typed view, so `argentina_pulse` still compiles without
> the fuel section.

- **Base URL:** `http://datos.energia.gob.ar` — **the portal redirects https → http.** The
  download travels in clear text; integrity is checked by `expected_schema` and partition hash,
  not by transport.
- **Auth:** none. **Rate limit:** not declared; 3 req/s. 36,669 rows = 37 requests ≈ 15 s.
- **Provenance:** official (Secretaría de Energía). **License: `CC-BY-4.0`**, declared in the
  package (`license_title`). Verified 2026-09-14. Attribute to the Secretaría de Energía.
- **Pattern:** CKAN `datastore_search`. It works the same for any government CKAN portal
  (`datos.gob.ar`, provinces, ministries): another YAML, same source code.

## Endpoints verified live (2026-09-14)

`GET /api/3/action/package_show?id=precios-en-surtidor`
→ title "Precios en Surtidor - Resolución 314/2016", two resources with `datastore_active: true`:

| Resource | `resource_id` | Modified |
|---|---|---|
| Current prices | `80ac25de-a44a-4445-9215-090cf55cfda5` | 2026-09-14 |
| Historical prices | `f8dda0d5-2a9f-4d34-b79b-4e63de3995df` | 2026-09-14 |

`GET /api/3/action/datastore_search?resource_id=<id>&limit=1000&offset=<n>`

```json
{"success": true, "result": {"total": 36669, "fields": [{"id": "precio", "type": "numeric"}, ...], "records": [...]}}
```

`ckan` pagination: `limit`/`offset`; `result.total` is the total.

## Columns (19) and natural key

Columns are passed through as published (Spanish): `indice_tiempo` (YYYY-MM month), `idempresa`,
`cuit` (tax id), `empresa` (company), `direccion` (address), `localidad` (locality), `provincia`,
`region`, `idproducto`, `producto` (product), `idtipohorario`, `tipohorario` (Diurno/Nocturno =
day/night), `precio` (pesos per liter), `fecha_vigencia` (effective date), `idempresabandera`,
`empresabandera` (brand), `latitud`, `longitud`, `geojson`.

Natural key: `(cuit, direccion, idproducto, idtipohorario, indice_tiempo)`. If the agency
re-reports the same month for the same station and product with a different price, it is a
revision.

## Datasets

| Dataset | Status | Note |
|---|---|---|
| `pump_prices_current` | enabled | 36,669 rows on 2026-09-14 |
| `pump_prices_history` | `enabled: false` | millions of rows; enable after the first cut, with a window |
