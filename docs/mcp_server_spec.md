# Spec: Denver Street Data MCP Server

**Status:** Draft, decisions recorded in §11  
**Goal:** Let people ask plain-English questions about Denver traffic crashes, such as "How many people were seriously hurt or killed on Federal since 2017?" or "What has happened at Montview & Cherry?", from Claude (Desktop, claude.ai, Claude Code) or any other MCP client. Claude picks and calls the tools. The server runs the analyses already worked out in `notebooks/`.

---

## 1. Why MCP (and not a chatbot)

An MCP server only exposes **tools** (functions) and **resources** (reference text). The person asking brings their own model and pays for it through their Claude plan. That fits a side project well:

- **No LLM bill for you.** The token cost lands on whoever is asking.
- **One small surface to maintain.** It's Python functions over the database you already have. There's no chat UI, auth system, or prompt to tune.
- **Works locally first.** You can use it yourself on day one against the Docker PostGIS, then decide whether to host it.

A hosted chatbot (your own web page that calls the Claude API) is costed in §7 as an alternative. It costs real money per question and needs abuse protection.

---

## 2. Questions the notebooks already answer

Every tool below comes from a notebook or note in this repo. That's the list of questions people actually ask.

| # | Question people ask | Source | Becomes tool |
|---|---|---|---|
| 1 | How many deadly crashes so far this year vs. the same date in prior years? Projected total? | `Deadly_Crashes_by_Year` | `year_to_date_comparison` |
| 2 | Crashes / bike / ped crashes by month or year, and as a % of all crashes | `Bicycle_and_Pedestrian_Crashes_by_Month` | `crash_counts` |
| 3 | Day vs. night share of deadly crashes | `Day_vs_Night` | `crash_counts` (group by `day_or_night`) |
| 4 | What crashes happened near this address or intersection? How often? | `Crashes_Near_Point`, `crash_notes/Montview_and_Cherry.md` | `crashes_near_location` |
| 5 | Tell me everything about incident X | `One_Crash`, `crash_notes/Anna_Fierro.md` | `get_crash` |
| 6 | Crash history of one street (per year, per mile per week) | `Crashes_on_a_Street`, `Federal` | `find_street`, `street_summary` |
| 7 | Most dangerous streets; High Injury Network (streets with 50% of KSI) | `Most_Dangerous_Streets` | `rank_streets` |
| 8 | Which streets did better or worse than expected last month? | `Most_Dangerous_Streets__Crash_Leaderboard`, `Crash_Leaderboard_Median`, `..._Month_to_Month_Graph` | `street_leaderboard` |
| 9 | Recent deadly crashes (with ped/bike flags) | `Deadly_Crashes_by_Year`, `Bike_Crashes` | `recent_crashes` |
| 10 | Did event X change crashes? (Spring Break, Viva Streets Sundays, E 17th closure, Halloween) | `Spring_Break`, `Viva_Streets_*`, `E_17th_Ave_Closure`, `Halloween_Crashes` | `compare_dates` |
| 11 | Do red-light-camera intersections differ? Share of "failed to stop at signal" | `Red_Light_Camera_Impact_on_Crashes` | `compare_locations` |
| 12 | Crashes by neighborhood / inside a radius of some streets | `Viva_Streets_Neighborhoods`, `Viva_Streets_Radius` | `area` filter on `crash_counts` |
| 13 | What are drivers doing? Vehicle types? Hit-and-runs trend? | `Driver_Actions*`, `Vehicle_Type`, `Hit_and_Runs` | `breakdown` (needs schema work, §5) |
| 14 | How fresh is the data? What are its caveats? | `Raw_Data_Dates`, `README.md` | `dataset_info` + resources |

---

## 3. Tools

All tools are read-only and return JSON with a short `summary` string, the `rows`, and a `notes` list of caveats that apply (for example, "3–5% of crashes have no location and are excluded from spatial queries"). All times are **America/Denver**.

Common filter object, `CrashFilter`, accepted by most tools:

```
start_date, end_date        # local dates, inclusive/exclusive
severity                    # any | sbi | fatal | sbi_or_fatal
involves                    # [pedestrian, bicycle]
day_or_night                # Day | Night
neighborhood                # nbhd_name from statistical_neighborhoods
exclude_freeways = true     # matches every notebook's `not at_freeway`
driver_action_contains      # e.g. "failed to stop at signal"
```

### 3.1 Core (Phase 1)

| Tool | Inputs | Output | Implementation notes |
|---|---|---|---|
| `dataset_info` | – | row count, min/max `reported_date`, last `updated_at`, deadly crashes YTD, caveats | Same output as `SnapshotCrashData` verbose mode |
| `crash_counts` | `CrashFilter`, `group_by` ∈ {year, month, week, date, day_of_week, hour, day_or_night, neighborhood, offense} | counts: crashes, sbi, fatal, ped-involved, bike-involved, + shares | One parametrized SQL query replacing ~6 notebooks |
| `year_to_date_comparison` | `metric` (deadly, ped_fatal, bike_fatal, all) , `as_of` (default latest) | per-year running total at same day-of-year, full-year totals, current-year projection, "surpassed year X on date Y" | Port of `Deadly_Crashes_by_Year` logic |
| `crashes_near_location` | `location` (text) **or** `lat`/`lon`, `radius_miles` (default 0.125, max 1), `years` (default 5), `CrashFilter` | per-year table, all-time totals, last N crashes, "avg N days between crashes" sentence | Port of `Crashes_Near_Point`; geocoding in §4 |
| `get_crash` | `incident_id` (accepts with or without `DP` prefix) | full stored record; `live=true` also fetches raw ArcGIS attributes | Port of `One_Crash` |
| `recent_crashes` | `CrashFilter`, `limit` (≤ 50) | list with time, address, ped/bike, severity, neighborhood | Generalizes `recent_deadly_crashes()` |

### 3.2 Streets (Phase 1)

| Tool | Inputs | Output | Notes |
|---|---|---|---|
| `find_street` | `name` (fuzzy, e.g. "federal") | candidate `gid`s with full name, length, N/S/E/W, bbox | From `street_routes` ⨝ `street_centerline` (the `fullname_priority = 1` CTE) |
| `street_summary` | `gid` or `name`, `CrashFilter` | per-year counts, crashes/mile/week, days between crashes, KSI totals | Reuses `street_metrics()` SQL; keep the Speer/Marion `gid` aliasing |
| `rank_streets` | `CrashFilter`, `metric` ∈ {crashes_per_mile_per_week, ksi, fatal, ped}, `min_length_miles` (0.5), `limit` | ranked list; `high_injury_network=true` returns the streets that hold 50% of KSI | Port of `Most_Dangerous_Streets` |
| `street_leaderboard` | `month` (YYYY-MM), `baseline_start` (default 2020-07-01), `min_crashes` (100) | top 5 better / worse than expected, with expected vs actual | Port of `Crash_Leaderboard` |

### 3.3 Comparisons (Phase 2)

| Tool | Inputs | Output |
|---|---|---|
| `compare_dates` | `event_dates` (list or ranges), `control` ∈ {same_weekday_same_months, all_other_days}, optional `area` (neighborhoods, radius of point, or buffer around street `gid`s), `weekdays_only` | per-day medians event vs control, delta, Welch t-test p-value, n for each side, plus an explicit small-sample warning when n < 10 (Viva had n = 4) |
| `compare_locations` | list of `{label, location}`, `radius_miles`, optional grouping field | the Red Light Camera table: counts, % "failed to stop at signal", KSI |
| `breakdown` | `CrashFilter`, `field` ∈ {driver_action, vehicle_type, human_factor, road_condition, light_condition} | top N values with shares, per year | Needs §5 schema changes |

### 3.4 Escape hatch

`run_sql(query)` runs read-only SQL against a documented view set (`crashes`, `street_routes`, `street_centerline`, `statistical_neighborhoods`, `intersections`). Guardrails: a read-only DB role, `statement_timeout = 10s`, a 500-row cap, and `SELECT` only. This handles the long tail of questions for almost no build effort. **Off by default on a public deployment**, on for local use.

### 3.5 Resources and prompts

- `resource://data-dictionary`: from `data/README.md`
- `resource://caveats`: the facts an LLM *must* know (see §6)
- `resource://query-examples`: from `sql/query_examples.sql` and `sql/street_metrics.sql`
- Prompt `analyze_intersection(location)`: calls `crashes_near_location` and `recent_crashes`, then writes a paragraph in the style of the `Crashes_Near_Point` sentence
- Prompt `year_in_review(year)`

### 3.6 Charts and maps

Don't render PNGs on the server. Return data (and GeoJSON from `ST_AsGeoJSON` for street lines and crash points) and let the client draw it. Claude can make charts and Leaflet maps from that. That avoids matplotlib, Cartopy, and map-tile API keys on the server. A later option is a `chart` tool that returns a PNG made with the existing Inter-font styling for posting to social media.

---

## 4. Geocoding

The current `geocode_location()` uses the Google geocoder, which needs a billed Google key and refuses results with confidence < 9. Options, cheapest first:

1. **Local intersection lookup (recommended default, $0).** Most questions name an intersection ("Montview & Cherry", "E 17th Ave & Hudson"). Load the `intersections` shapefile (already in the provisioning doc) and fuzzy-match both street names. It's offline, free, and Denver-specific.
2. **US Census Geocoder (free, no key).** Good for street addresses, weak on intersections.
3. **Nominatim / OpenStreetMap (free, max 1 request/second, needs a User-Agent).** Fine at side-project volume.
4. **Google Geocoding (paid beyond the free monthly allowance).** Keep as an optional fallback behind an env var.

Always return the resolved point and the matched name so Claude can say "I interpreted that as …". Also accept raw `lat`/`lon`.

---

## 5. Data and schema changes needed

The `crashes` table keeps only ~20 derived columns. Several notebooks fall back to reading the raw CSV, which the server won't have. Add these through the "Adding a Column" process in `new_server_provisioning.md`:

| Add | Why |
|---|---|
| `seriously_injured`, `fatalities` (people counts) | The Federal question asks for *people* hurt or killed. Today we can only count *crashes* with `sbi`/`fatality` flags. |
| `fatality_mode_1/2`, `seriously_injured_mode_1/2` | "How many pedestrians were killed" vs. "crashes involving a pedestrian" |
| `tu1/tu2_vehicle_type` + mapped `at_fault_vehicle` | `Vehicle_Type`. Move the mapping dict from the notebook into `scripts/`. |
| `hit_and_run` boolean | `Hit_and_Runs` found that `top_traffic_accident_offense` hides hit-and-runs when a crash is also SBI/FATAL. Derive from vehicle type `HIT AND RUN UNKNOWN` OR offense. |
| `tu1/tu2_driver_humancontribfactor`, `road_condition`, `light_condition`, `harmful_event_seq_*` | `breakdown` tool |
| Precomputed `crash_street` table (incident_id → route gid) | The `ST_DWithin(…, 25)` join runs on every street query. Precompute it during ingest so street tools are fast and also work in DuckDB (§7, Option B). |

Other fixes the server needs:

- **Timezones.** Several notebooks group with `to_char(reported_date, 'YYYY-MM')` without `AT TIME ZONE 'America/Denver'`, which shifts crashes near midnight at month and year boundaries. The server must always convert to Denver time first. Prefer the existing `crash_date`/`crash_year` columns, which are computed in local time.
- **SQL injection.** Every notebook query is built with f-strings. That's fine in a notebook, but a server exposed to model-written input must use bound parameters everywhere.
- **History depth (checked 2026-12-20).** Despite the `5YR` in its name, the ArcGIS endpoint `ODC_CRIME_TRAFFICACCIDENTS5YR_P` returns **all history**: 297,249 records, with `reported_date` from 2013-01-01 to 2026-12-17. Every year from 2013 on has 15k–26k records. So the full database can be rebuilt from the API alone, and the old CSVs are only a backup. One catch: `SnapshotCrashData.max_records_to_get = 50000` stops a load into an empty table after the first 50k records (2013 to early 2015). A from-scratch rebuild needs that cap raised or removed. At 2,000 records per page with a 5 s pause, the full pull is about 150 requests, roughly 15 minutes. Keep a check that fails the nightly build if the earliest crash date moves later than 2013-01-01, in case the city changes the endpoint.

---

## 6. Caveats the server must surface

Put these in `resource://caveats` and add the relevant ones to each tool's `notes`:

- Only crashes in the City and County of Denver since 2013 that involve a vehicle eligible for a license plate. An RTD train hitting a pedestrian isn't included, and neither is a bike-on-bike crash.
- `pedestrian_ind` can include scooter riders (see `crash_notes/Anna_Fierro.md`).
- `sbi`/`fatality` count **crashes**, not people.
- 3–5% of crashes have no lat/lon each year, so spatial queries undercount.
- Freeway crashes (I-25, I-70, I-225, 6th Ave Fwy, Peña) are excluded from street analyses by default.
- Recent weeks are incomplete. Reports lag, and fatal crashes may be reclassified.
- Street matching uses a 25 ft buffer around route centerlines, so crashes at intersections count toward both streets.
- Tests of event effects with few event days (for example, 4 Viva Sundays) are anecdotal.
- The citation line from the notebooks: *Source: City and County of Denver "Traffic Accidents" dataset, updated {date}*.

---

## 7. Deployment options and costs

There are two separate cost questions: **where the server runs**, and **who pays for the LLM**. With MCP, the person asking pays for the LLM through their own Claude plan, so your costs are hosting and geocoding only.

### Option A: Local only (stdio)

Run `python -m mcp_server` from Claude Desktop or Claude Code on your laptop against the existing `docker compose` PostGIS.

| Item | Cost |
|---|---|
| Hosting | $0 |
| Database | $0 (existing Docker volume) |
| Geocoding | $0 (local intersections or Nominatim) |
| LLM | Your existing Claude plan |
| **Total** | **$0/month** |

Only you can use it. Good for Phase 1 and for answering advocates' questions yourself, like the Federal email.

### Option B: Public remote server, DuckDB file (recommended if sharing)

Export `crashes`, the street tables, neighborhoods, intersections, and the precomputed `crash_street` table to one DuckDB file with the `spatial` extension. The data is small: roughly a few hundred thousand crash rows plus city geometry, likely well under 1 GB. Bake the file into the container image. There's no database server to pay for or patch, and it's read-only by construction.

| Item | Cost (approximate, check current pricing) |
|---|---|
| Compute: Google Cloud Run, scale to zero | Free tier likely covers side-project traffic, so ~$0–2/month. Cold start of a few seconds. |
| *or* Fly.io small VM | ~$2–5/month |
| *or* Hetzner/DigitalOcean small VPS | ~$4–6/month, always on, you patch it |
| Nightly refresh: GitHub Actions cron runs `snapshot_crash_data`, rebuilds the DuckDB file, and redeploys | $0 (free minutes are plenty) |
| Domain (optional) | ~$12/year |
| Geocoding | $0 (local + Nominatim) |
| **Total** | **~$0–6/month** |

Tradeoff: the ingest has to write to *something* before the export. The cron job can spin up a throwaway PostGIS in the Actions runner, or you can keep Postgres local and push only the DuckDB file. Spatial SQL also needs light porting from PostGIS to DuckDB. Most of it works as is (`ST_DWithin`, `ST_Transform`, `ST_Contains`), but test the 3502 projection and `ST_AsGeoJSON`.

### Option C: Public remote server + managed Postgres/PostGIS

Keep PostGIS exactly as the notebooks use it.

| Item | Cost (approximate, check current pricing) |
|---|---|
| Compute (as in Option B) | ~$0–5/month |
| Crunchy Bridge (current provider per `new_server_provisioning.md`), smallest plan | ~$10+/month |
| *or* Neon / Supabase free tier (both support PostGIS) | $0 if the data fits the free storage cap; ~$20–25/month on paid tiers |
| *or* run PostGIS on the same VPS as the server | included in the ~$5 VPS, but you own backups |
| **Total** | **~$0–35/month** depending on provider |

Choose this if you want the hosted server and the notebooks to query the same live database.

### Option D (alternative, not MCP): hosted chatbot page

Your own web page that calls the Claude API with these same tools. Anyone can use it without a Claude account, but **you pay for every question.**

Rough per-question estimate: ~3 tool calls, ~30k input tokens across the loop (tool definitions + results resent each turn), ~2k output. Current list prices per 1M tokens (input / output) and the resulting estimate:

| Model | $/1M in / out | ≈ per question | 1,000 questions/month |
|---|---|---|---|
| Claude Haiku 5.5 | $0.10 / $0.50 | ~$0.004 | ~$4 |
| Claude Sonnet 5.5 | $2 / $10 | ~$0.08 (less with prompt caching) | ~$80 |
| Claude Opus 5.5 | $4 / $20 | ~$0.16 | ~$160 |

Add hosting from Option B or C, plus rate limiting and a hard monthly spend cap so a bot or a viral post can't run up the bill. You'd also maintain the system prompt and the UI. **Not recommended as the first step.** If you want it later, it can reuse the MCP server's tool functions unchanged.

### Summary

| Option | Who can use it | Your monthly cost | Effort |
|---|---|---|---|
| A. Local stdio | You | $0 | Lowest |
| B. Remote + DuckDB | Anyone with an MCP client | ~$0–6 | Medium (DuckDB port + CI refresh) |
| C. Remote + managed PostGIS | Anyone with an MCP client | ~$0–35 | Medium (no port, more ops/cost) |
| D. Chatbot page | Anyone with a browser | hosting + ~$4–160 per 1k questions | Highest |

---

## 8. Architecture

```
scripts/
  crash_data_analysis.py   # existing ingest (unchanged API)
  queries/                 # NEW: pure functions, parametrized SQL, return DataFrames
    counts.py  streets.py  location.py  compare.py  crash.py
mcp_server/
  server.py                # FastMCP app: tool definitions -> queries/*
  geocode.py               # intersections table -> Nominatim -> (optional) Google
  db.py                    # engine factory: PostGIS (env PG*) or DuckDB (env DUCKDB_PATH)
  resources/               # caveats.md, data_dictionary.md (generated from data/README.md)
tests/
  test_queries.py          # golden numbers checked against notebook outputs
```

- **Library:** official MCP Python SDK (`mcp`, `FastMCP`). Transports: **stdio** (local) and **Streamable HTTP** (remote).
- **Pull the SQL out of the notebooks into `scripts/queries/`.** Then notebooks and the server share one implementation, and they stop drifting apart (the freeway list and address-correction map are already copied in three places).
- **Auth (decided: you + a few advocates).** The data is public, but the server isn't meant to be. Start with a bearer token per person, stored as server env vars, so one token can be revoked without affecting the others. Check that the clients your advocates use can send a custom header. If claude.ai custom connectors require OAuth for authenticated servers, put a small OAuth layer in front, such as a hosted identity provider's free tier or the MCP SDK's auth support. Because every user is trusted, `run_sql` stays **on** in the hosted version, still with the read-only role, timeout, and row cap. Keep per-token rate limiting (for example, 60 requests/minute) as a guard against runaway loops.
- **Response size:** cap rows (default 50, max 500) and say when output was truncated. Large tool results cost the asker's tokens and dilute answers.
- **Python:** keep the server's dependencies small: no Cartopy, matplotlib, or folium in the server image. That keeps the container small and cold starts fast.

---

## 9. Phasing

| Phase | Scope | Done when | Est. effort |
|---|---|---|---|
| 0 | Extract `scripts/queries/` from notebooks; add tests against known numbers (e.g., deadly crashes by year) | Notebooks still produce the same figures | 1 weekend |
| 1 | Local stdio server: `dataset_info`, `crash_counts`, `year_to_date_comparison`, `crashes_near_location` (intersections geocoder), `get_crash`, `recent_crashes`, street tools, `run_sql` | You can answer the Federal and Montview & Cherry questions from Claude Desktop | 1–2 weekends |
| 2 | Schema additions (§5), `breakdown`, `compare_dates`, `compare_locations` | Vehicle type, hit-and-run, and Spring Break questions answered | 1–2 weekends |
| 3 | Remote: DuckDB export (full history from the API) + GitHub Actions nightly refresh + Cloud Run/Fly deploy + per-person tokens + rate limit | An advocate adds it as a connector and answers a question on their own | 1–2 weekends |
| 4 (optional) | Chart tool for social-ready PNGs; chatbot page (Option D) | – | – |

---

## 10. Acceptance questions

Use these as the test script. Each should be answerable with ≤ 3 tool calls and match the notebook result:

1. "How many deadly crashes has Denver had so far this year, and how does that compare to this date last year?"
2. "Since 2017, how many people have been seriously injured or killed on Federal Blvd?" (needs §5 people counts; until then, answer in crashes and say so)
3. "What crashes have happened within an eighth of a mile of Montview Blvd & Cherry St in the last 5 years? Any involving bikes?"
4. "Which 10 streets have the most crashes per mile?" and "What's Denver's High Injury Network?"
5. "Which streets had more crashes than expected last month?"
6. "Do crashes drop during DPS spring break?" (should report p-values and sample sizes)
7. "Show me incident 2025274084."
8. "Are hit-and-runs increasing?" (should mention the offense-hierarchy caveat)

---

## 11. Decisions

| Question | Decision | Effect on this spec |
|---|---|---|
| Who uses the hosted version? | You plus a few advocates | Not authless: per-person tokens (OAuth if the client requires it). `run_sql` stays on. Not built for public traffic. |
| Is the current database the only copy of 2013–2020? | No. The API itself serves all history back to 2013 (checked 2026-12-20), and the old raw CSVs are a backup. | Rebuild from the API: raise the 50k-record cap for from-scratch loads (§5), and keep a nightly check that history wasn't truncated. |
| Should the hosted server use the same Postgres database the notebooks pull from? | No. The local PostGIS stays the source the notebooks and ingest use. The hosted server gets its own read-only copy. | **Option B (DuckDB file)** is the hosting plan: each night, export from the local PostGIS (or a throwaway one built in CI) to DuckDB. Expected cost is ~$0–6/month. Option C (managed Postgres) is no longer needed. |

**Resulting plan:** Phases 0–2 run locally (Option A, $0). Phase 3 deploys Option B with token auth for a small group of advocates.
