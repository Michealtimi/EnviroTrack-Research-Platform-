```markdown
# EnviroTrack

An environmental data API for collecting, organizing, and exploring air-quality observations across monitoring stations. Built with **NestJS 11**, **TypeScript**, **PostgreSQL**, and **Prisma**, EnviroTrack supports multi-source ingestion (CSV uploads and OpenAQ API synchronization), data validation and normalization, deduplication, WHO 2021 guideline exceedance flagging, reporting aggregations, and protected write operations.

---

## Ingestion Pipeline & External API Synchronisation

EnviroTrack routes both manual CSV uploads and scheduled/on-demand external pulls from the **OpenAQ API** through a unified ingestion and synchronization pipeline:

1. **Source Trigger & Sync Run Tracking**: Each CSV batch or OpenAQ synchronization creates a sync run record (`status: RUNNING`, `source`, `startedAt`) so operators have full visibility into ingestion history, fetched counts, inserted/skipped records, and failure reasons.
2. **Fetch & Parse**:
   - **CSV Ingestion**: Streams/parses uploaded rows, maps column headers, and attaches provenance metadata (`source: "CSV"`).
   - **OpenAQ Sync**: Queries OpenAQ endpoints for target stations/sensors and time windows using `OPENAQ_API_KEY`, handling pagination and cursor/date boundaries.
3. **Validation & Normalization**: Every incoming observation is validated with `class-validator` / DTO rules and normalized into canonical units, ISO-8601 UTC timestamps, and standardized pollutant/station identifiers.
4. **Deduplication & Persistence**: Incoming observations are checked against uniqueness constraints before writing to PostgreSQL. Duplicate observations are flagged or skipped rather than double-inserted.
5. **Guideline Evaluation & Sync Completion**: Readings are evaluated against reference thresholds (such as WHO 2021 air-quality guidelines) for exceedance flagging, and the sync run closes with `COMPLETED` or `FAILED` status plus summary metrics.

---

## Preventing Duplicate Records

Air-quality feeds routinely overlap across retries, overlapping sync windows, and re-uploaded CSV files. EnviroTrack prevents duplicate observations from corrupting time-series summaries through:

- **Canonical Observation Keying**: Observations are keyed around station/sensor identity, pollutant parameter, measurement timestamp, and source/provenance context so re-ingesting the same reading produces the same canonical fingerprint.
- **Database Unique Constraints & Safe Upserts / Skip Logic**: PostgreSQL unique indexes enforce uniqueness at the storage layer, paired with idempotent insert/skip or upsert handling so repeated sync runs or CSV retries do not create duplicate rows.
- **Duplicate Flagging & Audit Visibility**: Duplicate attempts are tracked in sync metrics and/or flagged on ingestion records so data engineers can distinguish clean deduplication from source anomalies.

---

## Validating & Normalising External Data

External CSV files and third-party API payloads often contain inconsistent formatting, missing fields, or non-standard units. Before persistence, records pass through validation and normalization:

- **Schema & Type Validation**: DTO validation (`class-validator` / NestJS validation pipes) enforces required station/parameter identifiers, finite numeric values, valid timestamps, and non-negative physical measurements where applicable.
- **Unit & Parameter Normalization**: Pollutant codes are standardized to consistent internal keys (for example `pm25`, `pm10`, `no2`, `so2`, `o3`), and measurement units are normalized to canonical base units before storage and WHO threshold comparison.
- **Timestamp & Geolocation Hygiene**: Timestamps are normalized to UTC (`Date` / ISO-8601) and station metadata (coordinates, city/country labels, external IDs) is trimmed and standardized.
- **Row-Level Error Isolation**: Malformed rows or invalid entries are captured with clear diagnostic context rather than silently corrupting valid observations.

---

## Database Indexes & Query Decisions

Time-series environmental queries filter heavily by station, pollutant, timestamp, and location hierarchy. Key indexing and query design choices include:

- **Composite Time-Series Indexes**: Indexing `(stationId, parameter, observedAt)` (and/or `(stationId, observedAt DESC)`) accelerates station history lookups, latest-reading queries, and date-range aggregations without full table scans.
- **Uniqueness & Lookup Indexes**: Unique indexes on natural/observation keys and external station identifiers prevent duplicates and speed up sync lookups.
- **City & Station Summary Queries**: Aggregations for station summaries, city summaries, and latest readings group and filter on indexed foreign keys and timestamps, computing averages/maxima/exceedance counts cleanly in PostgreSQL rather than pulling raw rows into application memory when avoidable.
- **Bounded Pagination & Date Ranges**: Reporting and reading endpoints enforce query limits and date filters so large observation tables stay responsive.

---

## Rate Limiting & API-Key Protection

To protect write endpoints, external sync triggers, and API availability:

- **API-Key Protection on Write & Admin/Sync Operations**: Mutating endpoints (creating/updating stations, ingesting CSV data, triggering OpenAQ syncs) require a valid API key via request header (such as `x-api-key`), validated against `ADMIN_API_KEY` using guard/middleware checks and constant-time comparison where applicable. Missing or invalid keys return `401 Unauthorized` / `403 Forbidden`.
- **Request Rate Limiting**: Rate limiting throttles excessive requests per client/IP so bursty traffic or abusive callers cannot exhaust database connections or trigger upstream OpenAQ rate limits (`429 Too Many Requests`).

---

## Handling OpenAQ Unavailability

External APIs can experience downtime, network timeouts, `429` rate limits, or `5xx` errors. EnviroTrack handles OpenAQ unavailability safely:

- **Graceful Failure & Sync Run Recording**: When OpenAQ is unreachable or returns errors, the sync job catches the failure, records the error message and `FAILED` status in the synchronization history, and exits cleanly without crashing the NestJS server.
- **Preservation of Existing Data & Local Reads**: Previously ingested observations, CSV data, station/city summaries, and reporting endpoints remain available in PostgreSQL even while OpenAQ is down.
- **Retry / Next-Run Recovery**: Subsequent scheduled or manual syncs can resume cleanly from the last recorded state once OpenAQ recovers.

---

## Sample Requests & Responses

> Exact route prefixes and field names may vary slightly depending on your controller configuration—verify against Swagger at `/docs`.

### 1. Trigger OpenAQ Synchronisation (`POST /sync/openaq`)

**Request**

```http
POST /sync/openaq HTTP/1.1
Host: localhost:3000
Content-Type: application/json
x-api-key: choose-a-long-random-secret

{
  "country": "NG",
  "limit": 100
}

```

**Response (`200 OK` / `201 Created`)**

```json
{
  "syncId": "sync_01J9X8K2M4N6P8Q0R2S4T6U8V0",
  "source": "OPENAQ",
  "status": "COMPLETED",
  "fetched": 100,
  "inserted": 84,
  "duplicatesSkipped": 16,
  "exceedancesFlagged": 19,
  "startedAt": "2026-12-12T12:00:00.000Z",
  "completedAt": "2026-12-12T12:00:03.412Z"
}

```

### 2. Fetch Latest Readings (`GET /readings/latest`)

**Request**

```http
GET /readings/latest?parameter=pm25&limit=2 HTTP/1.1
Host: localhost:3000

```

**Response (`200 OK`)**

```json
{
  "data": [
    {
      "id": "rdg_908172",
      "stationId": "stn_lagos_01",
      "stationName": "Victoria Island Monitor",
      "city": "Lagos",
      "parameter": "pm25",
      "value": 28.4,
      "unit": "ug/m3",
      "observedAt": "2026-12-12T11:30:00.000Z",
      "whoGuidelineExceeded": true
    }
  ],
  "meta": {
    "count": 1,
    "limit": 2
  }
}

```

### 3. Get City Summary Report (`GET /reports/cities`)

**Request**

```http
GET /reports/cities?city=Lagos HTTP/1.1
Host: localhost:3000

```

**Response (`200 OK`)**

```json
{
  "city": "Lagos",
  "stationsCount": 3,
  "totalReadings": 1420,
  "exceedanceCount": 318,
  "averagesByParameter": {
    "pm25": 24.6,
    "pm10": 52.1
  }
}

```

### 4. Unauthorized Write Attempt (`401 Unauthorized`)

**Request**

```http
POST /sync/openaq HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{}

```

**Response (`401 Unauthorized`)**

```json
{
  "statusCode": 401,
  "message": "Invalid or missing API key",
  "error": "Unauthorized"
}

```

---

## Features

* Monitoring-station and air-quality reading management
* CSV data ingestion
* Synchronization with the OpenAQ API
* Synchronization history and operational visibility
* Station-level and city-level summaries
* Latest readings and reporting endpoints
* Duplicate and exceedance flagging
* CSV export
* API-key-protected write operations
* Request rate limiting
* Swagger API documentation

## Technology

* Node.js and NestJS 11
* TypeScript
* PostgreSQL and Prisma
* OpenAQ integration
* class-validator
* Jest

## Getting started

### Prerequisites

* Node.js 20 or later
* PostgreSQL
* Yarn
* An OpenAQ API key for external synchronization

### Installation

```bash
git clone [https://github.com/Michealtimi/EnviroTrack-Research-Platform-.git](https://github.com/Michealtimi/EnviroTrack-Research-Platform-.git)
cd EnviroTrack-Research-Platform-
yarn install
cp .env.example .env

```

Configure the environment:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/envirotrack"
OPENAQ_API_KEY="your-openaq-api-key"
ADMIN_API_KEY="choose-a-long-random-secret"
PORT=3000

```

Optional synchronization settings are documented in the example environment file.

Generate the Prisma client, apply the project's migrations, and start the development server:

```bash
npx prisma generate
npx prisma migrate dev
yarn start:dev

```

The API is served at `http://localhost:3000`; Swagger documentation is available at `/docs`.

## Testing

```bash
yarn test
yarn test:e2e

```

See `package.json` for the complete set of available scripts.

## Scope and data interpretation

EnviroTrack is a research and data-management application. It should not be treated as a certified regulatory monitoring system. Any comparison with WHO guideline values is informational and does not constitute regulatory certification or a health assessment. Data quality, station coverage, units, timestamps, and source provenance should be checked before drawing conclusions.

## License

MIT

```

```
