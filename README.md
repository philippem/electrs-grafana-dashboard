# electrs Grafana Dashboard

A self-contained Grafana + Prometheus stack for monitoring [electrs](https://github.com/Blockstream/electrs), the Electrum server implementation in Rust.

## Dashboards

**Electrs** (`/d/electrs-overview`) — operational overview:
- Chain tip height, process memory, CPU usage, open file descriptors
- Indexing step rates and latencies (batch throughput, lookup time, write time)
- Bitcoind RPC call rates, average latency, and byte throughput per method

**RocksDB** (`/d/electrs-rocksdb`) — deep-dive into the three RocksDB databases (`txstore_db`, `history_db`, `cache_db`):
- Write stopped / delayed write rate / running compactions / flushes
- L0 file count (write-stall risk), files per level, pending compaction bytes
- Memtable sizes, block cache usage, SST file sizes, estimated key counts

## Requirements

- Docker with Compose (`docker compose` v2)
- electrs running and exposing its Prometheus metrics endpoint (default port `4224`)

## Quick start

```sh
cp .env.example .env
# Edit .env — at minimum set ELECTRS_TARGET to point at your electrs instance
docker compose up -d
```

Grafana is available at http://localhost:3000 (anonymous read access enabled by default).

## Configuration

All options are set in `.env` (copy from `.env.example`):

| Variable | Default | Description |
|---|---|---|
| `ELECTRS_TARGET` | `host.docker.internal:4224` | `host:port` of the electrs metrics endpoint |
| `PROMETHEUS_PORT` | `9090` | Host port to bind Prometheus on |
| `GRAFANA_PORT` | `3000` | Host port to bind Grafana on |
| `PROMETHEUS_RETENTION` | `30d` | How long Prometheus retains data |
| `GF_SECURITY_ADMIN_PASSWORD` | `admin` | Grafana admin password |

### Pointing at electrs

**Same machine as Docker:**
```
ELECTRS_TARGET=host.docker.internal:4224
```
`host.docker.internal` resolves to the host on Linux (via `extra_hosts`), macOS, and Windows automatically.

**Remote machine:**
```
ELECTRS_TARGET=192.168.1.10:4224
```

## Verifying the scrape target

Check that Prometheus can reach electrs:

```sh
curl http://localhost:9090/api/v1/targets
```

The `health` field for the `electrs` job should be `"up"`. If it shows `"down"`, check that `ELECTRS_TARGET` is reachable from the Docker host and that electrs is running with `--monitoring_addr` set.
