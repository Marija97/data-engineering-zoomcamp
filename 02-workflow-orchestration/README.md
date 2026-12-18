# Module 02 – Workflow Orchestration (Kestra)

My Module 2 work for the **DataTalks.Club Data Engineering Zoomcamp (2026 cohort)**.

This module moves the Module 1 ingestion from a one-off script to an **orchestrated, parameterized, idempotent pipeline** in [Kestra](https://kestra.io). It loads monthly NYC Taxi trip data (yellow and green) into PostgreSQL locally, and then into Google Cloud (GCS + BigQuery).

---

## What Was Built

- A local Kestra stack in Docker Compose: Kestra, its own Postgres backend, the `ny_taxi` Postgres database and pgAdmin.
- `04_postgres_taxi_from_scratch.yaml`: an end-to-end pipeline I wrote **step by step myself** instead of copying the course solution (`04_postgres_taxi.yaml`, kept for reference).
- `05_postgres_taxi_scheduled.yaml`: my 04 flow adapted to run **on a monthly schedule**, with **backfills** for historical months.
- `06_gcp_kv.yaml`: stores GCP settings (project, location, bucket, dataset) in Kestra's **KV Store**. The GCS bucket and BigQuery dataset come from my **Terraform** setup in Module 1.
- `08_gcp_taxi.yaml`: my 04 flow rebuilt for **Google Cloud**. It stores the raw CSV in GCS and loads it into partitioned BigQuery tables.
- `09_gcp_taxi_scheduled.yaml`: the GCP pipeline on a **monthly schedule**, backfilled with all green taxi data for 2020.
- Database credentials and the GCP service account key stored as **Kestra secrets** instead of being hardcoded in flows.

## Pipeline Architecture

This is the local Postgres pipeline (04 and 05). The BigQuery version is under [Moving to Google Cloud](#moving-to-google-cloud).

```mermaid
graph LR
  Start[Select Taxi, Year & Month] --> SetLabel[Set Labels]
  SetLabel --> Extract[Extract CSV Data<br/>wget, then gunzip]
  Extract -->|Taxi=Yellow| YellowFinalTable[Create Yellow Final Table]:::yellow
  Extract -->|Taxi=Green| GreenFinalTable[Create Green Final Table]:::green
  YellowFinalTable --> YellowStaging[Create Yellow Staging Table]:::yellow
  GreenFinalTable --> GreenStaging[Create Green Staging Table]:::green
  YellowStaging --> YellowTruncate[Truncate Staging Table]:::yellow
  GreenStaging --> GreenTruncate[Truncate Staging Table]:::green
  YellowTruncate --> YellowCopyIn[Load Data to Staging Table]:::yellow
  GreenTruncate --> GreenCopyIn[Load Data to Staging Table]:::green
  YellowCopyIn --> YellowRowId[Add unique_row_id & filename]:::yellow
  GreenCopyIn --> GreenRowId[Add unique_row_id & filename]:::green
  YellowRowId --> YellowMerge[Merge Distinct Yellow Rows]:::yellow
  GreenRowId --> GreenMerge[Merge Distinct Green Rows]:::green
  YellowMerge --> DropStaging
  GreenMerge --> DropStaging

  subgraph Finally[finally: always runs, even on failure]
    DropStaging[Drop Staging Table]:::cleanup --> Purge[Purge Execution Files]:::cleanup
  end

  classDef yellow fill:#FFD700,stroke:#000,stroke-width:1px,color:#000;
  classDef green fill:#32CD32,stroke:#000,stroke-width:1px,color:#000;
  classDef cleanup fill:#D3D3D3,stroke:#000,stroke-width:1px,color:#000;
```

## Design Decisions

| Decision | Why |
|---|---|
| **Load into a staging table, then `MERGE` into the final table** | Makes the flow **idempotent**: re-running the same month inserts no duplicate rows. Only rows whose `unique_row_id` isn't already in the final table are inserted. |
| **`unique_row_id` = md5 of identifying columns, joined with `\|`** | The source data has no natural primary key. Hashing vendor, pickup/dropoff times, locations, fare and distance gives a deterministic row identity. The `\|` separator (`concat_ws`) keeps different rows from producing the same string. Without it, `1` + `23` and `12` + `3` would both become `123`. |
| **`PRIMARY KEY` on `unique_row_id` in the final table** | Creates an index, so the `MERGE` join doesn't scan the whole final table on every load. It also enforces uniqueness at the database level. |
| **`SELECT DISTINCT ON (unique_row_id)` as the `MERGE` source** | Some monthly files contain identical rows. These share a `unique_row_id`, and inserting both in one `MERGE` would violate the primary key and fail the run. Deduplicating the staging rows first keeps one copy of each. |
| **Download and decompress as two separate commands** | In a pipe (`wget ... \| gunzip`), the shell only reports the last command's exit code, so a failed download didn't fail the task. As separate commands, a failed download stops the run right away. |
| **`filename` column** | Lineage: every row records which monthly file it came from. |
| **Cleanup in a `finally` block** | Dropping the staging table and purging execution files run whether the load succeeds or fails, so a failed run doesn't leave leftovers behind. |
| **`concurrency: limit 1, behavior: QUEUE`** | All runs for one taxi type share one staging table. Two parallel runs would overwrite each other's staging data, so extra runs wait in a queue. |
| **`pluginDefaults` for the Postgres connection** | Defines the connection once instead of repeating it in every SQL task. |
| **Credentials via `{{ secret(...) }}`** | No passwords in the flow file. Values come from a git-ignored `.env_encoded` file. |
| **Configuration in the KV Store, credentials in secrets** | GCP settings are defined in one place and shared by all GCP flows. The service account key stays out of Git and out of the flow code. |
| **Execution labels (`file`, `taxi`)** | Makes runs easy to find and filter in the Kestra UI. |
| **Separate yellow / green branches** | The two datasets have different schemas (`tpep_*` vs `lpep_*` timestamps, plus extra green columns like `ehail_fee` and `trip_type`). |

## Scheduling and Backfills

`05_postgres_taxi_scheduled.yaml` is the same pipeline as above, started by a schedule instead of by hand. The year and month inputs are gone: each run takes them from its **trigger date** (`trigger.date`).

| Trigger | Cron | Runs at |
|---|---|---|
| `green_schedule` | `0 9 1 * *` | 09:00 UTC on the 1st of every month |
| `yellow_schedule` | `0 10 1 * *` | 10:00 UTC on the 1st of every month |

Cron fields, left to right: minute, hour, day of month, month, day of week (`*` = every value).

**Backfill.** A backfill runs a trigger for a past date range, creating one execution per scheduled date in that range. I backfilled green taxi data for January–March 2020:

![Backfill settings: green taxi, 2020-01-01 to 2020-03-02](images/backfill_green_2020_settings.png)

All three runs succeeded, one per month. They ran **one after another, not in parallel**, because of the `concurrency: limit 1, QUEUE` setting. All runs share one staging table, so parallel runs would overwrite each other's data.

![Backfill executions: three successful green taxi runs, 2020-01 to 2020-03](images/backfill_green_2020_executions.png)

## Moving to Google Cloud

`08_gcp_taxi.yaml` loads the same taxi data into **Google Cloud Storage (data lake)** and **BigQuery (data warehouse)**. That changes the approach from ETL to ELT:

- **ETL** (Extract, Transform, Load): transform the data first, then load the result.
- **ELT** (Extract, Load, Transform): load the raw CSV into GCS first, then transform it inside BigQuery, which processes large datasets much faster than a local machine.

### GCP Setup

The GCS bucket and BigQuery dataset are created with Terraform in [Module 1](../01-docker-terraform/), so I skipped the course's `07_gcp_setup.yaml` flow. Kestra only needs to know where they are and how to authenticate:

| Value | Stored in | Why |
|---|---|---|
| Project ID, location, bucket, dataset | KV Store, set by `06_gcp_kv.yaml` | Not sensitive, and shared by all GCP flows in the `zoomcamp.masha` namespace |
| Service account key | Kestra secret `GCP_SERVICE_ACCOUNT` | Sensitive: kept in the git-ignored `.env_encoded`, never in a flow or the KV Store |

`GCP_LOCATION` is `EU`, the same location as the dataset. BigQuery jobs fail if the location doesn't match the dataset's.

### Scheduling and Backfill

`09_gcp_taxi_scheduled.yaml` runs `08_gcp_taxi.yaml` on the same monthly schedule as the Postgres version, with the year and month taken from the trigger date. I used it to backfill green taxi data for all of 2020, one run per month. The drop in April 2020 shows the start of the COVID-19 lockdown.

![BigQuery: green taxi trips per monthly file, 2020-01 to 2020-12](images/gcp_backfill_green_2020_big_query.png)

## Flows in This Folder

| Flow | What it covers |
|---|---|
| `01_hello_world.yaml` | Kestra basics: inputs, variables, outputs, concurrency limits |
| `02_python.yaml` | Running a Python script in a Docker task runner, producing outputs and metrics |
| `03_getting_started_data_pipeline.yaml` | A simple extract → transform → query pipeline |
| `04_postgres_taxi.yaml` | Course reference solution |
| `04_postgres_taxi_from_scratch.yaml` | **My own implementation** (described above) |
| `05_postgres_taxi_scheduled.yaml` | **My 04 flow on a monthly schedule**, with backfills |
| `06_gcp_kv.yaml` | GCP settings stored in the Kestra KV Store |
| `08_gcp_taxi.yaml` | **My 04 flow on Google Cloud**: GCS as data lake, BigQuery as data warehouse |
| `09_gcp_taxi_scheduled.yaml` | **My 08 flow on a monthly schedule**, with backfills |

## How to Run Locally

**1. Create the secrets.** In `02-workflow-orchestration/`, create a `.env` file (it's git-ignored):

```bash
POSTGRES_USERNAME=root
POSTGRES_PASSWORD=root
```

Kestra (open-source edition) reads secrets from `SECRET_`-prefixed, base64-encoded environment variables. Generate `.env_encoded` (also git-ignored) from it:

```bash
while IFS='=' read -r key value; do
    echo "SECRET_$key=$(echo -n "$value" | base64)";
done < .env > .env_encoded
```

For the GCP flows, also add the service account key. It's a multi-line JSON file, so it's encoded separately and appended **after** the step above (the loop overwrites `.env_encoded`):

```bash
echo "SECRET_GCP_SERVICE_ACCOUNT=$(base64 -w 0 path/to/service-account.json)" >> .env_encoded
```

**2. Start the stack:**

```bash
docker compose up -d
```

| Service | URL |
|---|---|
| Kestra UI | http://localhost:8080 (login set in `docker-compose.yaml`) |
| pgAdmin | http://localhost:8085 |
| Postgres (`ny_taxi`) | `localhost:5432` |

**3. Run the flow.** In the Kestra UI, create a new flow and paste in `flows/04_postgres_taxi_from_scratch.yaml`. Then click **Execute** and pick the taxi type, year and month.

**4. Run a backfill.** Add `flows/05_postgres_taxi_scheduled.yaml` the same way. On the flow's **Triggers** tab, choose **Backfill executions** on a trigger and pick a past date range. Kestra creates one run per month in that range.

**5. Set up GCP.** Create the bucket and dataset with Terraform (see [Module 1](../01-docker-terraform/)). Then add `flows/06_gcp_kv.yaml` to Kestra, adjust the values to your own project, and run it. The values appear under **Namespaces → zoomcamp.masha → KV Store**.

**6. Load data into BigQuery.** Add `flows/08_gcp_taxi.yaml` to Kestra, click **Execute** and pick the taxi type, year and month. To check the result, run this in the BigQuery console with your own project and dataset:

```sql
SELECT COUNT(*) AS total_rows, COUNT(DISTINCT unique_row_id) AS unique_ids
FROM `<project>.<dataset>.green_tripdata`;
```

Both numbers should be equal, and running the same month again shouldn't change them.

**7. Backfill on GCP.** Add `flows/09_gcp_taxi_scheduled.yaml` and run a backfill from its **Triggers** tab, as in step 4.

> The credentials in `docker-compose.yaml` are local development defaults only.

## Key Learnings

- Orchestration is more than scheduling. It covers parameterization, retries, concurrency, lineage and observability.
- Idempotency has to be designed in from the start, with staging tables, deterministic keys and merges.
- Keeping secrets out of code applies to pipeline definitions too, not just application code.
- A scheduled flow should get its time window from the trigger, not from inputs. The same flow then works for daily runs and for backfilling the past.
- ETL vs ELT: in the cloud it often makes sense to load raw data first and let the warehouse do the transformations.
- Separate configuration (KV Store) from credentials (secrets). Both stay out of flow code, but only secrets are encrypted.
- Moving a pipeline to another database is more than translating syntax. Postgres rejects duplicate keys, while BigQuery accepts them silently, so the pipeline itself has to guarantee uniqueness.
- Partitioning is a cost decision as well as a performance one, because BigQuery's on-demand pricing charges by the amount of data scanned.
