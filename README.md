# Network Monitoring via SNMP + Prometheus + Grafana

A lightweight SNMP-based network monitoring stack that polls Cisco routers, exposes metrics to Prometheus, and visualizes them in Grafana.

## Architecture

```
Cisco Routers ──SNMP──> prometheus_exporter.py ──:8787/metrics──> Prometheus ──> Grafana
```

1. **GetSNMPdata.py** — Async SNMP poller (pysnmp) that queries scalar and per-interface OIDs from all configured routers in parallel.
2. **prometheus_exporter.py** — Wraps the SNMP poller in a 60-second loop and exposes the data as Prometheus Gauge metrics on port `8787`.
3. **Grafana dashboards** — Pre-built dashboard JSON files in `dashboards/` for per-router visualization.

## Metrics Collected

### Scalar (per device)

| Metric | OID | Description |
|---|---|---|
| `snmp_uptime_ticks` | sysUpTime | System uptime in timeticks |
| `snmp_cpu_load_5min_percent` | ciscoProcessMIB | 5-min CPU load % |
| `snmp_memory_pool_used_bytes` | ciscoMemoryPoolUsed | Memory pool used |
| `snmp_memory_pool_free_bytes` | ciscoMemoryPoolFree | Memory pool free |

### Interface-level (per device, per interface)

| Metric | OID source | Description |
|---|---|---|
| `snmp_interface_hc_in_octets_total` | ifHCInOctets | Inbound octets |
| `snmp_interface_hc_out_octets_total` | ifHCOutOctets | Outbound octets |
| `snmp_interface_in_errors_total` | ifInErrors | Inbound errors |
| `snmp_interface_in_discards_total` | ifInDiscards | Inbound discards |
| `snmp_interface_oper_status` | ifOperStatus | Oper status (1=up, 2=down) |
| `snmp_interface_admin_status` | ifAdminStatus | Admin status (1=up, 2=down) |

All metrics carry `routername` and `routerip` labels. Interface metrics additionally carry an `interface` label.

## Prerequisites

- Python 3.10+
- SNMP-enabled Cisco routers reachable from the host
- Prometheus (for scraping)
- Grafana (for dashboards)

## Setup

### 1. Install dependencies

```bash
pip install pysnmp-lextudio prometheus_client
```

### 2. Configure routers

Edit `monitoring_configs.csv` to list the routers to monitor:

```csv
routername,routerip,community,version
R1,192.168.100.1,lab123,v2c
R2,192.168.100.2,lab123,v2c
```

### 3. Configure OIDs

The OIDs to poll are defined in `monitoring_oids.csv`. The defaults cover sysUpTime, CPU, memory, and interface counters. Add or remove rows as needed.

### 4. Enable SNMP on routers

Apply the SNMP configuration on each router (see `config-snmp.txt` for a template):

```
configure terminal
snmp-server community lab123 RO
snmp-server enable traps snmp
snmp-server host <management-ip> version 2c lab123
end
write memory
```

### 5. Run the exporter

```bash
python prometheus_exporter.py
```

The metrics endpoint will be available at `http://localhost:8787/metrics`.

### 6. Configure Prometheus

Add a scrape target to your `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: "snmp_exporter"
    static_configs:
      - targets: ["localhost:8787"]
    scrape_interval: 60s
```

### 7. Import Grafana dashboards

Import the JSON files from the `dashboards/` directory into Grafana (Dashboards > Import > Upload JSON file). Make sure the Prometheus datasource UID matches your setup.

## Project Structure

```
.
├── GetSNMPdata.py          # Async SNMP data collection module
├── prometheus_exporter.py  # Prometheus metrics exporter (main entrypoint)
├── monitoring_configs.csv  # Router targets (IP, community, version)
├── monitoring_oids.csv     # SNMP OIDs to poll
├── config-snmp.txt         # Router-side SNMP configuration template
├── dashboards/
│   ├── r1.json             # Grafana dashboard for R1
│   └── r2.json             # Grafana dashboard for R2
└── rough.ipynb             # Development/testing notebook
```
