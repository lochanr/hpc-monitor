# 🖥️ HPC Cluster Monitor

A lightweight, production-ready monitoring and alerting system for HPC clusters. Tracks CPU, memory, network, temperature, and GPU metrics across 30–40 nodes in real time — with live dashboards and Slack alerts.

---

## Overview

This project sets up a full observability stack for an HPC cluster using only open-source tools and Docker. A central server scrapes metrics from all compute nodes every 15 seconds, stores them in a time-series database, visualises them in Grafana dashboards, and fires alerts to Slack when any metric crosses a defined threshold.

No custom code required — the entire system is driven by configuration files and pre-built Docker images.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     HPC Compute Nodes                   │
│                                                         │
│  node-01        node-02        node-03  ···  node-32    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │
│  │node_exp. │  │node_exp. │  │node_exp. │  │  ...   │  │
│  │dcgm_exp. │  │dcgm_exp. │  │dcgm_exp. │  │        │  │
│  │ipmi_exp. │  │ipmi_exp. │  │ipmi_exp. │  │        │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └───┬────┘  │
└───────┼─────────────┼─────────────┼─────────────┼───────┘
        │             │             │             │
        └─────────────┴──────┬──────┴─────────────┘
                    HTTP scrape every 15s
                             │
┌────────────────────────────▼────────────────────────────┐
│                     Central Server                      │
│                                                         │
│   ┌─────────────┐        ┌─────────────┐                │
│   │ Prometheus  │───────▶│   Grafana   │  :3000         │
│   │   :9090     │        │  Dashboards │                │
│   └──────┬──────┘        └─────────────┘                │
│          │ fires alert                                   │
│   ┌──────▼──────┐                                       │
│   │Alertmanager │                                       │
│   │   :9093     │                                       │
│   └──────┬──────┘                                       │
└──────────┼──────────────────────────────────────────────┘
           │
    ┌──────▼──────┐
    │    Slack    │  #hpc-alerts
    └─────────────┘
```

---

## Tech Stack

| Tool | Role | Port |
|------|------|------|
| [Prometheus](https://prometheus.io/) | Metrics scraping & storage | 9090 |
| [Grafana](https://grafana.com/) | Dashboards & visualisation | 3000 |
| [Alertmanager](https://prometheus.io/docs/alerting/alertmanager/) | Alert routing to Slack | 9093 |
| [node_exporter](https://github.com/prometheus/node_exporter) | CPU, memory, disk, network, temp | 9100 |
| [dcgm_exporter](https://github.com/NVIDIA/dcgm-exporter) | GPU metrics (NVIDIA) | 9400 |
| [ipmi_exporter](https://github.com/prometheus-community/ipmi_exporter) | Ambient temp, fans (server HW) | 9290 |
| Docker + Docker Compose | Container orchestration | — |

---

## Metrics Collected

| Metric | Source | Alert Threshold |
|--------|--------|----------------|
| CPU Usage % | node_exporter | > 85% for 2m |
| Memory Usage % | node_exporter | > 85% for 2m |
| CPU Temperature | node_exporter | > 80°C for 1m |
| Network Interface State | node_exporter | Down for 1m |
| Disk Free % | node_exporter | < 15% for 5m |
| Node Reachability | Prometheus | Down for 1m |
| GPU Temperature | dcgm_exporter | > 82°C for 1m |
| GPU Utilization % | dcgm_exporter | > 95% for 5m |
| GPU Memory Usage % | dcgm_exporter | > 90% for 2m |
| Ambient Temperature | ipmi_exporter | — |
| Fan Speeds | ipmi_exporter | — |

---

## Monitoring Flow

```
Node exporters expose metrics on HTTP
        ↓
Prometheus scrapes every 15 seconds
        ↓
Prometheus evaluates alert rules continuously
        ↓  (if rule fires)
Alertmanager receives alert → deduplicates → routes
        ↓
Slack notification sent to #hpc-alerts
        ↓
Grafana reads from Prometheus → live dashboard updates
```

---

## Setup Instructions

### Prerequisites
- Docker + Docker Compose installed
- NVIDIA drivers (for GPU nodes)
- SSH access to all compute nodes

### 1. Clone the repo
```bash
git clone https://github.com/your-username/hpc-monitor.git
cd hpc-monitor
```

### 2. Set your Slack webhook URL
```bash
# Edit alertmanager/alertmanager.yml
# Replace YOUR_SLACK_WEBHOOK_URL with your actual webhook URL
# Get one from: https://api.slack.com/apps → Incoming Webhooks
```

### 3. Start the stack
```bash
docker compose up -d
docker compose ps
```

### 4. Add your nodes
Edit `prometheus/prometheus.yml` and add your node IPs:
```yaml
- job_name: 'node'
  static_configs:
    - targets:
        - '192.168.1.1:9100'
        - '192.168.1.2:9100'
        # add all nodes
```
Then: `docker compose restart prometheus`

### 5. Install node_exporter on each node
```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.0/node_exporter-1.8.0.linux-amd64.tar.gz
tar xvf node_exporter-1.8.0.linux-amd64.tar.gz
sudo mv node_exporter-1.8.0.linux-amd64/node_exporter /usr/local/bin/
sudo systemctl enable --now node_exporter
```

### 6. Open Grafana
Go to `http://localhost:3000` — login with `admin / admin123`

Import dashboard ID **1860** (Node Exporter Full) for instant per-node visibility.

> **Automated setup:** Run `./setup-linux.sh` (Linux) or `.\setup-windows.ps1` (Windows) to do all of the above automatically.

---

## Screenshots

> _Add screenshots of your Grafana dashboard here_

| Dashboard Overview | GPU Metrics | Alert Firing |
|---|---|---|
| ![dashboard](screenshots/dashboard.png) | ![gpu](screenshots/gpu.png) | ![alert](screenshots/alert.png) |

---

## Alerting Setup

1. Go to [api.slack.com/apps](https://api.slack.com/apps) → Create New App → From Scratch
2. Enable **Incoming Webhooks** → Add New Webhook to Workspace
3. Select channel `#hpc-alerts` → copy the webhook URL
4. Paste into `alertmanager/alertmanager.yml` under `api_url`
5. Restart: `docker compose restart alertmanager`

**Test an alert:**
```bash
curl -X POST http://localhost:9093/api/v2/alerts \
  -H 'Content-Type: application/json' \
  -d '[{
    "labels": {"alertname": "TestAlert", "severity": "warning", "instance": "node-01"},
    "annotations": {"summary": "Test alert from node-01"},
    "endsAt": "2026-12-31T00:00:00Z"
  }]'
```

---

## Project Structure

```
hpc-monitor/
├── docker-compose.yml
├── prometheus/
│   ├── prometheus.yml          # scrape targets & intervals
│   └── alert.rules.yml         # alert threshold rules
├── alertmanager/
│   └── alertmanager.yml        # Slack routing config
├── grafana/
│   └── provisioning/
│       ├── datasources/
│       │   └── datasource.yml  # auto-connects to Prometheus
│       └── dashboards/
│           └── dashboard.yml   # dashboard load path
├── setup-linux.sh              # one-command Linux setup
└── setup-windows.ps1           # one-command Windows setup
```

---

## Future Improvements

- [ ] Ansible playbook for automated exporter deployment across all nodes
- [ ] IPMI ambient temperature alerts with configurable thresholds
- [ ] AI-powered anomaly detection using Isolation Forest on Prometheus data
- [ ] Natural language query interface for Grafana using LLM integration
- [ ] Intelligent alert summarisation — group cascading failures into one message
- [ ] Node selector dropdown in Grafana for per-node drill-down view
- [ ] Auto-scaling alert thresholds based on historical baselines
- [ ] Email and PagerDuty alert routing alongside Slack
- [ ] Custom branding and white-labelled Grafana login page

---

## Windows Support

This stack runs on Windows via Docker Desktop + WSL2 with minor differences — node_exporter runs without Linux-specific host mounts, and metrics reflect the WSL2 VM environment. See the [setup guide](HPC_Monitoring_Setup_Guide.docx) for full Windows instructions.

---

## License

MIT
