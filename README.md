# OBU Telemetry Pipeline (JT/T 808)

End-to-end ingestion, deduplication, storage, and visualization pipeline for city bus On-Board Unit (OBU) telemetry using the **JT/T 808** binary protocol over TCP.

## Key Features

* **JT/T 808 Binary Protocol Parser (`src/parser.py`):** Handles frame boundary detection, `0x7D` byte unescaping, checksum verification, and `0x0200` location report decoding.
* **Idempotent PostgreSQL Ingestion (`src/ingest.py`):** Safely processes multiple or overlapping packet captures without creating duplicate records.
* **REST API & Dashboard (`src/app.py`):** FastAPI backend serving telemetry queries alongside an interactive Chart.js web dashboard (`src/templates/index.html`).
* **Unit Testing (`tests/test_parser.py`):** Automated `pytest` suite covering escaping, checksum validation, and `0x0200` message decoding.
* **Containerized Setup:** Fully orchestrated with Docker and Docker Compose—no local Python or PostgreSQL installation required.

## Tech Stack

* **Backend & Parsing:** Python, FastAPI, PostgreSQL
* **Frontend:** HTML, Chart.js
* **Testing & Infra:** pytest, Docker, Docker Compose

## Project Structure

```text
├── data/
│   ├── day1/capture-14.log     # Sample telemetry capture
│   └── day2/
│       ├── capture-13.log
│       └── capture-14.log
├── sql/
│   └── schema.sql              # PostgreSQL schema definition
├── src/
│   ├── parser.py               # JT/T 808 frame unescaping, checksum & 0x0200 decoder
│   ├── ingest.py               # Idempotent CLI log ingestor
│   ├── app.py                  # FastAPI server & API routes
│   └── templates/index.html    # Chart.js telemetry dashboard
├── tests/
│   └── test_parser.py          # Unit tests for parser logic
├── NOTES.md                    # Engineering notes & fleet findings
├── PROTOCOL.md                 # JT/T 808 protocol reference
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## Quickstart

### Prerequisites

* [Docker](https://www.docker.com/) and Docker Compose

### Run in 3 Steps

1. Build the containers and initialize the PostgreSQL schema:

```bash
docker compose up -d --build db && docker compose build app
```

2. Ingest the telemetry logs into PostgreSQL (idempotent—safe to run multiple times across overlapping captures):

```bash
docker compose run --rm app python -m src.ingest --data-dir data --db-url postgresql://obu:obu_password@db:5432/telemetry
```

3. Start the web dashboard on **`http://localhost:8000`**:

```bash
docker compose up -d app
```

## Running Tests

```bash
docker compose run --rm app pytest -v
```
