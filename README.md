# Open Security Lakehouse

[![CI](https://github.com/jselieldo/open-security-lakehouse/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/jselieldo/open-security-lakehouse/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush)
[![Coverage](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2Fjselieldo%2Fopen-security-lakehouse%2Fcommits%2Fmain%2Fcheck-runs%3Fcheck_name%3DOSL%2520line%2520coverage%26filter%3Dlatest&query=%24.check_runs%5B0%5D.output.title&label=coverage)](https://github.com/jselieldo/open-security-lakehouse/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush)

Licensed under [Apache-2.0](LICENSE).

```mermaid
flowchart LR
    subgraph Homelab["Single-host homelab"]
        Docker["Host-side Docker collectors"] -->|"HTTP · loopback"| API["FastAPI"]
        Vector["Vector · disk buffer"] -->|"HTTP · Compose network"| API
        Keycloak["Keycloak"] --> IdentityDB["PostgreSQL · identity"]
        API --> MetadataDB["PostgreSQL · operational metadata"]
        Worker["Detection worker"] --> MetadataDB
        API -->|"S3 · telemetry and evidence"| Lake["SeaweedFS"]
        Worker -->|"S3 · read events, write evidence"| Lake
        Prometheus -->|Scrapes| API
        Prometheus -->|Scrapes| Vector
        Grafana -->|Queries| Prometheus
        Prometheus -->|Platform alerts| Alertmanager
    end

    Linux["Linux syslog"] -->|"TCP 6514 · mTLS"| Vector
    Windows["Windows Event Log"] -->|"TCP 6514 · mTLS"| Vector
    Browser["Operator browser"] -->|"OIDC + PKCE · loopback / SSH tunnel"| Keycloak
    Browser -->|"Console and API · loopback / SSH tunnel"| API
```

Milestone 12 starts an observed asset inventory. Accepted telemetry now updates
derived host/IP metadata in PostgreSQL, while complete security events remain in
object storage. The authenticated console correlates an asset across sources and
opens its event timeline. See
[the asset inventory runbook](docs/runbooks/milestone12-assets.md).

Milestone 11 introduced a source-coverage catalog, Docker container lifecycle
collection, investigation filters for hostname/application/event type, and a Docker
failure rule. Onboarding is staged; vendor-specific firewall/router and application
parsers require sanitized real samples. See
[the source onboarding runbook](docs/runbooks/milestone11-sources.md).
**Back up the running homelab before applying migration `0003_source_catalog`.**

Milestone 10 added a dedicated detection worker, Alertmanager and alert triage.
Prometheus and Grafana provide ingestion, dependency and lake metrics.

This is a development foundation, not a production-ready SIEM. The Compose topology is
single-host and has no high availability or browser-facing TLS termination.
Network syslog requires mTLS on TCP 6514. Vector accepts connections from the configured
`SYSLOG_ALLOWED_CIDR` and requires a valid client certificate. Host-side Docker
collectors send events directly to the API over loopback.

## Prerequisites

- Native Linux (x86_64 or arm64)
- Docker Engine 24+ with Docker Compose v2
- GNU Make, curl, and OpenSSL
- Python 3.12+ only when running tests outside containers
- Recommended: 4 CPU cores, 16 GB RAM, and 20 GB free disk

## Install and start

```bash
git clone <repository-url> open-security-lakehouse
cd open-security-lakehouse
cp .env.example .env
```

Edit `.env`. Replace every `CHANGE_ME` value. Generate secrets, for example:

```bash
openssl rand -hex 32
```

Generate the local collector authority and certificates before the first Compose start:

```bash
OSL_MTLS_SERVER_IP="$(hostname -I | awk '{print $1}')" ./scripts/generate-mtls-certs.sh
```

Validate and start:

```bash
docker compose config --quiet
docker compose up --build --wait
docker compose ps
```

The API is exposed on loopback at `http://127.0.0.1:8000`. Keycloak listens on
the homelab loopback port `8080` but advertises the operator-facing origin
`http://127.0.0.1:18080`, avoiding Windows-reserved port conflicts. PostgreSQL
and SeaweedFS remain private.

The single-host SeaweedFS volume server permits up to 64 one-GiB volumes by default (`SEAWEED_VOLUME_MAX`). Monitor host free space and increase this setting deliberately as retention grows. If ingestion reports `No writable volumes and no free volumes left` while the host still has free space, raise this limit and recreate only the `seaweed-volume` service; existing named-volume data is preserved.

## Validate the installation

```bash
curl --fail http://127.0.0.1:8000/health/live
curl --fail http://127.0.0.1:8000/health/ready
set -a; source .env; set +a
./scripts/smoke-test.sh
./scripts/milestone2-smoke-test.sh
docker compose exec -T api python - < scripts/verify-milestone2-storage.py
./scripts/milestone3-smoke-test.sh
./scripts/milestone4-smoke-test.sh
docker compose exec -T api python - < scripts/verify-milestone4-evidence.py
./scripts/milestone6-smoke-test.sh
./scripts/milestone7-smoke-test.sh
./scripts/milestone8-smoke-test.sh
```

Expected readiness response:

```json
{"status":"ready","database":"ok","object_storage":"ok"}
```

## Automated tests

```bash
make install
make lint
make test
```

The unit suite does not need Docker. Smoke tests require the full Compose stack and obtain an OIDC access token from Keycloak.

## Collect Windows Event Log

The Windows workstation collector uses the same pinned Vector `0.61.0` release
(MPL-2.0) as the homelab. It collects System, Application, Security and Windows
PowerShell channels with local checkpoints, rate limits and a durable buffer.
Windows records are stored under source `windows-eventlog`; the original record
is preserved while hostname, provider, channel, event ID and severity become
structured investigation fields.

The server-side Vector groups up to 100 events or two seconds of traffic per
ingestion batch. This avoids one S3 object per Windows record. Versioned rules
cover repeated logon failures, account and group changes, service installation,
audit-log clearing, Defender threats and encoded PowerShell commands.

Follow [the Windows collector runbook](docs/runbooks/windows-eventlog.md). The
collector uses mutually authenticated TLS on TCP 6514 and never receives an API
bearer token. The API remains loopback-only.

## Collect Linux/syslog events

Vector 0.61.0 accepts only authenticated TLS syslog on TCP 6514. The former plaintext
TCP 5514 migration listener and UDP are disabled. See [the collector mTLS
runbook](docs/runbooks/collector-mtls.md).

For the homelab host itself, install the versioned selective forwarding policy:

```bash
./scripts/install-homelab-autocollection.sh
```

It forwards authentication events and warning-or-higher kernel/daemon events over TCP with a persistent queue. Test messages generated by `milestone7-smoke-test.sh` are stored under `test-syslog`; operational host events use `linux-syslog`. Detection rules can therefore exclude synthetic and smoke-test sources.

Verify the path:

```bash
sudo systemctl restart rsyslog
logger -p auth.warning "OSL syslog validation"
./scripts/milestone7-smoke-test.sh
```

Vector stores pending delivery data in the `vector-data` volume. Its dedicated bearer credential maps to an `ingestor`-only machine principal; it cannot read investigations, alerts, users, or audit logs. The `/api/v1/ingestion/vector` adapter generates deterministic batch and event identifiers so HTTP retries remain idempotent.

## Observe the platform

Prometheus is available on `http://127.0.0.1:9090` and Grafana on `http://127.0.0.1:3000`. From another computer, add both ports to the SSH tunnel:

```bash
ssh \
  -L 8000:127.0.0.1:8000 \
  -L 18080:127.0.0.1:8080 \
  -L 9090:127.0.0.1:9090 \
  -L 3000:127.0.0.1:3000 \
  homelab-lan
```

Sign in to Grafana with `GRAFANA_ADMIN_USER` and `GRAFANA_ADMIN_PASSWORD` from the homelab `.env`. The **OSL / Open Security Lakehouse — Operações** dashboard and Prometheus datasource are provisioned from Git and are read-only in the UI.

Prometheus retains up to 15 days or 2 GB, whichever is reached first. Initial alert rules cover API/Vector availability, PostgreSQL or S3 readiness, failed ingestion, high quarantine ratio, storage-metric refresh failures, and Vector event drops.

Alertmanager is available on `http://127.0.0.1:9093`. It receives platform alerts from Prometheus and keeps their grouping and lifecycle visible locally. Configure an external receiver in `infrastructure/alertmanager/alertmanager.yml` when a delivery destination is chosen.

## Identity, roles, and audit

The installation creates two local test identities from `.env`: an analyst with `viewer`, `ingestor`, and `analyst` roles, and an administrator with `admin`. Change these credentials before first start.

| Role | Access |
| --- | --- |
| `viewer` | dashboards, batches, rules, alerts, and investigations |
| `ingestor` | event ingestion and batch status |
| `analyst` | investigations and detection execution |
| `admin` | all operations and audit-log access |

Tokens are verified with the realm's published signing keys plus strict issuer and audience checks. Successful authenticated requests and authorization denials are recorded in PostgreSQL. The `GET /api/v1/users/me` endpoint returns the current identity; `GET /api/v1/audit` is admin-only.

For an existing installation, set `AUTH_MODE=hybrid`, deploy once, confirm OIDC with `milestone6-smoke-test.sh`, then change it to `oidc` and recreate the API. New and upgraded deployments run `alembic upgrade head` before the API starts. To inspect migration state:

```bash
docker compose exec api alembic current
docker compose exec api alembic history
```

## Ingest the first events

Load the local environment and send a mixed synthetic batch:

```bash
set -a; source .env; set +a
./scripts/ingest-synthetic.sh --count 10 --invalid 1
```

The authenticated `POST /api/v1/ingestion/batches` endpoint stores the original JSON batch under `raw/`, writes valid normalized rows as Zstandard-compressed Parquet under `normalized/`, and writes invalid events with validation errors under `quarantine/invalid-events/`. Reusing the same `batch_id` and source returns the persisted result without writing duplicate objects.

Retrieve batch state with:

```bash
TOKEN="$(./scripts/get-access-token.sh)"
curl --fail -H "Authorization: Bearer $TOKEN" \
  http://127.0.0.1:8000/api/v1/ingestion/batches/<batch-id>
```

## Investigate normalized events

Investigations accept structured filters only; clients cannot submit arbitrary SQL:

```bash
TOKEN="$(./scripts/get-access-token.sh)"
curl --fail \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "src_ip": "198.51.100.42",
    "source": "synthetic-linux",
    "start_time": "2026-11-15T00:00:00Z",
    "min_severity": 2,
    "limit": 100
  }' \
  http://127.0.0.1:8000/api/v1/investigations/search
```

The API lists matching Parquet objects through the S3 contract, loads their Arrow tables, and executes a parameterized DuckDB query. The response includes scanned object count, duration, and matching events.

## Run detections and inspect alerts

Rules live under `detections/rules/` as reviewed YAML files. List and run them with:

```bash
TOKEN="$(./scripts/get-access-token.sh)"
curl --fail -H "Authorization: Bearer $TOKEN" \
  http://127.0.0.1:8000/api/v1/detections/rules

curl --fail -X POST -H "Authorization: Bearer $TOKEN" \
  http://127.0.0.1:8000/api/v1/detections/rules/high-severity-events/run

curl --fail -H "Authorization: Bearer $TOKEN" \
  http://127.0.0.1:8000/api/v1/alerts
```

Enabled rules run on their configured interval in the dedicated detection worker. Matching event identifiers form a deterministic alert fingerprint, preventing repeated runs from generating duplicate alerts. Full evidence is written under `artifacts/detection-evidence/` and the alert metadata is stored in PostgreSQL.

The bundled high-severity rule examines a moving 20-minute window and excludes `synthetic-linux` and `test-syslog`, so validation traffic does not create operational alerts. Additional rules detect repeated SSH authentication failures and privileged `sudo` commands.

Scheduled rules run in the dedicated `detection-worker`, isolated from API and console traffic. Security alerts support assignment, comments, and controlled transitions between open, investigating, resolved, false-positive, and reopened states. Every change is retained in the alert timeline.

To send newly created security alerts to another system, set an HTTP(S) endpoint in `.env` and recreate the worker:

```text
ALERT_WEBHOOK_URL=https://example.internal/hooks/osl
```

Webhook failures are recorded in PostgreSQL and never cancel the detection run.

## Open the web console

The console is available at `http://127.0.0.1:8000/console/`. From another computer, keep the API private and use an SSH tunnel:

```bash
ssh -L 8000:127.0.0.1:8000 -L 18080:127.0.0.1:8080 homelab-lan
```

Open `http://127.0.0.1:8000/console/`, choose **Entrar com OIDC**, and authenticate through Keycloak. The console uses Authorization Code with PKCE and keeps the access token only in browser `sessionStorage`.

## Operations

```bash
docker compose logs -f --tail=100
docker compose down                 # preserve named volumes
docker compose down --volumes       # destructive: delete all local platform data
```

Back up the named volumes before upgrades. Do not expose ports 8000 or 8080 publicly without TLS termination, hardened Keycloak production settings, rate limiting, and trusted hostname configuration. `start-dev` is appropriate only for this loopback homelab topology.

## Backup and recovery drill

Create a backup key once, outside the repository, then run an encrypted backup:

```bash
mkdir -p "$HOME/.config/osl" "$HOME/osl-backups"
openssl rand -base64 48 > "$HOME/.config/osl/backup.key"
chmod 600 "$HOME/.config/osl/backup.key"
./scripts/backup.sh
```

The archive contains custom-format dumps for the OSL and Keycloak PostgreSQL databases, an object-by-object lake export, a consistent Grafana volume snapshot, `.env`, Compose configuration, Git revision, and SHA-256 manifest. AES-256-CBC with PBKDF2 encrypts the archive; the key is never included. Backups older than 14 days are removed by default.

Test a backup without overwriting production data:

```bash
./scripts/verify-backup.sh "$HOME/osl-backups/<backup>.tar.enc"
```

The drill checks both integrity layers, restores both databases under temporary names, validates Grafana SQLite, restores the lake under an isolated temporary prefix, compares object counts and bytes, then removes all temporary resources. See [the recovery runbook](docs/runbooks/backup-restore.md) for scheduling, off-host copies, and full disaster recovery.

## Repository map

```text
apps/api/                    FastAPI control plane
infrastructure/keycloak/     OIDC realm and identity bootstrap
infrastructure/seaweedfs/    S3 gateway configuration
infrastructure/vector/       Linux/syslog collector configuration
infrastructure/vector-windows/ Windows Event Log collector configuration
infrastructure/prometheus/   scrape configuration and alert rules
infrastructure/alertmanager/ platform-alert grouping and routing
infrastructure/grafana/      provisioned datasource and dashboard
infrastructure/rsyslog/      selective homelab self-collection
docs/architecture/           current architecture
docs/adr/                    architecture decisions
scripts/                     operator smoke tests
tests/                       automated API tests
compose.yaml                 executable local topology
```

See [architecture overview](docs/architecture/overview.md), [ADR 0001](docs/adr/0001-object-storage.md), and [ADR 0002](docs/adr/0002-identity-and-migrations.md).

## Operational maintenance

### Compact normalized lake partitions

Preview completed daily partitions containing many small Parquet objects:

```bash
./scripts/compact-lake.sh plan
```

After confirming a current encrypted backup, apply non-destructive compaction:

```bash
./scripts/compact-lake.sh apply
```

After the first verified manual run, install bounded hourly compaction:

```bash
./scripts/install-lake-compaction.sh
```

Original normalized batches and raw evidence remain preserved. Investigation switches to a
compacted partition only after its output is verified and its completion manifest is written.
See [the lake compaction runbook](docs/runbooks/lake-compaction.md).

Docker application `stdout` and `stderr` collection is installed alongside lifecycle event
collection with `./scripts/install-docker-collector.sh`. The OSL stack is excluded by default
to prevent feedback loops; see [the source onboarding runbook](docs/runbooks/milestone11-sources.md).

### Plan lake retention

Retention is deliberately separate from compaction and requires a reviewed, unexpired plan:

```bash
./scripts/retention.sh plan
# Review retention-plan.json and confirm an off-host encrypted backup.
./scripts/retention.sh apply
```

The default keeps raw, normalized, and quarantine data for 90 days; detection artifacts for
365 days; and compacted source batches for 14 days. No unknown object prefix is deleted. See
[the retention runbook](docs/runbooks/lake-retention.md).

Firewall/router and application parsers remain pending real sanitized samples.
