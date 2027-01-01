# Motor Claims Analytics Warehouse

**Analytics engineering case study · Python · PostgreSQL · dbt · SQL**

How do you compare collision severity across boroughs without giving a five-vehicle crash five times the weight of a single-vehicle crash?

I designed three fact tables around the units analysts actually count. Borough comparisons count each collision once. Vehicle analysis counts every involvement. A separate person fact supports questions about injuries and roles.

**Verified locally** — Seven Python tests passed. The validator flagged both problem records in a four-row fixture. The PostgreSQL load, dbt build and citywide results remain unverified.

> NYC Open Data records collisions. It provides no insurance payouts, policy exposure or fault determination. The rates below describe reported events and cannot establish expected claim costs.

## One crash, three ways to count

Imagine one crash involving two vehicles and three people. Joining both detail tables directly on the collision ID produces six rows. Summing the collision flag would report six crashes. Even a distinct collision count would leave a sum of injuries inflated.

| Question | Model and row grain | Measure |
|---|---|---|
| How many crashes occurred? | [fact_collision](models/marts/fact_collision.sql) · one collision | Sum `collision_count` by date or location |
| Which vehicle types were involved? | [fact_vehicle_involvement](models/marts/fact_vehicle_involvement.sql) · one vehicle involvement | Count involvements by vehicle type |
| Who was injured? | [fact_person_involvement](models/marts/fact_person_involvement.sql) · one person involvement | Sum `is_injured` by person role |

For a combined report, aggregate each detail table to one row per `collision_key` first. Left join those summaries to the collision fact and check that its row count stays unchanged. Keep missing detail distinguishable from a confirmed zero.

## Reading the metrics

The [severity model](models/intermediate/int_crashes_enriched.sql) flags a collision as severe if anyone died or at least three people were injured. Fatal takes precedence. The injury threshold measures how many people were hurt, regardless of clinical severity. A crash with one critically injured survivor and no deaths falls in the ordinary injury band.

| [SQL analysis](sql/analytics_queries.sql) | Calculation | Interpretation |
|---|---|---|
| Monthly injury burden | 1,000 × people injured ÷ collisions | Multiple injuries per crash can push the result above 1,000 |
| Borough severity | Severe collisions ÷ collisions in the borough | Compare the share alongside volume. Traffic exposure is unavailable |
| Vehicle involvement | Involvements in severe crashes ÷ matched involvements of that type | The query requires at least 100 involvements per type. Two vehicles of the same type in a crash both count |

[Crash staging](models/staging/stg_crashes.sql) converts missing injury and death totals to zero. Before comparing boroughs, measure missingness in raw records by borough and month. Uneven reporting could depress the observed severity share.

## Sources

| Dataset | NYC Open Data ID | Grain |
|---|---|---|
| Crashes | `h9gi-nx95` | One row per collision |
| Vehicles | `bm4k-52h4` | One row per vehicle involved |
| Persons | `f55k-p6yu` | One row per person involved |

The ingestion command uses the official Socrata API and supports incremental date filters and configurable limits.

## Architecture and modelling decisions

```mermaid
flowchart TD
    A["NYC Open Data API"] --> B["Python extraction to JSONL"]
    B --> C["Crash validation report"]
    B -. "Separate load step" .-> D["PostgreSQL raw tables"]
    D --> E["dbt staging views"]
    E --> F["Collision severity rules"]
    F --> G["Collision fact"]
    E --> H["Vehicle and person facts"]
    E --> I["Dimensions"]
    G --> J["Analyst SQL"]
    H --> J
    I --> J
```

The [extractor](src/motor_dwh/extract.py) stamps each row with source and ingestion metadata. The [CLI](src/motor_dwh/cli.py) reports validation errors. A load process must decide which rows to quarantine and map the remaining fields into the [raw tables](sql/raw_schema.sql).

The [dbt project](dbt_project.yml) uses staging views, ephemeral intermediate logic and table marts. The [location dimension](models/marts/dim_location.sql) stores borough, ZIP, streets and coordinates together so the borough query needs one location join. The [snowflake alternative](sql/snowflake_schema.sql) separates geography into related tables to reduce repetition at the cost of additional joins. It is a PostgreSQL schema design comparison.

## Reproduce the quality check

From the repository root with Python 3.11+ and a POSIX shell, run these offline checks.

```bash
python -m src.motor_dwh.cli validate-sample
PYTHONPATH=src python -m unittest discover -s tests -v
```

The [fixture](data/sample/crashes.jsonl) yielded **4 records, 2 valid, 2 invalid**. One repeated a collision ID. In another, the sum of pedestrian, cyclist and motorist injuries exceeded the reported total. These are deliberate test cases. The 50% validity rate says nothing about citywide data quality.

| Evidence | Coverage |
|---|---|
| [Validation tests](tests/test_quality.py) and [CLI test](tests/test_cli.py) | Record checks and duplicate detection within a file |
| [Extraction test](tests/test_extract.py) | API host, limit, offset and date filter in the generated URL |
| [dbt declarations](models/marts/schema.yml) | Unique and non-null keys for dates, locations and collisions, collision date references and allowed severity labels |

## From sample to warehouse

Download a bounded slice from the public API:

```bash
python -m src.motor_dwh.cli extract \
  --dataset crashes \
  --limit 10000 \
  --since 2025-01-01 \
  --output data/raw/crashes.jsonl
```

Start PostgreSQL:

```bash
docker compose up -d postgres
```

The extract writes a file. Starting PostgreSQL leaves the data load as a separate step.

1. Apply the raw DDL and load matching crash, vehicle and person slices. Validate crash rows before insertion and define how repeat loads handle existing keys.
2. Configure the dbt PostgreSQL profile, install dependencies with `dbt deps` and run `dbt build`. Check the generated schema names against the `marts` prefix in the analyst SQL.
3. Compare source and fact counts at each grain. Check unmatched vehicle and person collision keys and rows lost in dimension joins.
4. Publish the date window, row counts, dbt test output and monthly results together so reviewers can reproduce the analysis.

## License

MIT. Dataset terms remain governed by NYC Open Data.
