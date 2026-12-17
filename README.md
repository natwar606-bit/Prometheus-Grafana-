# Prometheus + Grafana Monitoring Stack with Telegram Alerts

A complete, self-hosted monitoring and alerting setup for a Linux server. It collects system metrics, checks website uptime, shows everything on Grafana dashboards, and sends real-time alerts to Telegram.

Built and tested on a single **CentOS Stream 10** VM with about 1.6 GB RAM, with every service running under `systemd`.

## What it does

- Collects CPU, memory, disk and network metrics from the server (Node Exporter).
- Stores them as time-series data (Prometheus) and visualises them (Grafana).
- Probes websites and local services for uptime (Blackbox Exporter).
- Evaluates alert rules and sends `FIRING` and `RESOLVED` notifications to Telegram (Alertmanager).
- Runs every component as a `systemd` service under its own non-login user, so everything starts automatically after a reboot.

## Architecture

```mermaid
flowchart LR
    NE["Node Exporter :9100"]
    BB["Blackbox Exporter :9115"]
    W["Websites / local services"]
    P["Prometheus :9090"]
    G["Grafana :3000"]
    AM["Alertmanager :9093"]
    T["Telegram"]

    P -->|scrapes| NE
    P -->|scrapes| BB
    BB -->|probes| W
    G -->|queries| P
    P -->|fires alerts| AM
    AM -->|notifies| T
```

| Component | Role | Port |
|---|---|---|
| Node Exporter | Exposes host metrics (CPU, RAM, disk, network) | 9100 |
| Prometheus | Scrapes and stores metrics, evaluates alert rules | 9090 |
| Alertmanager | Receives alerts and sends them to Telegram | 9093 |
| Blackbox Exporter | Checks if websites and ports are up | 9115 |
| Grafana | Dashboards and visualisation | 3000 |

## Alert rules

Defined in [`prometheus/alert_rules.yml`](prometheus/alert_rules.yml).

| Alert | Condition | For | Severity |
|---|---|---|---|
| `ServiceDown` | A scrape target is down (`up == 0`) | 1 min | critical |
| `HighMemoryUsage` | Memory usage is above 90% | 2 min | warning |
| `WebsiteDown` | A probed website or port is unreachable (`probe_success == 0`) | 1 min | critical |

## Screenshots

**Prometheus targets (all UP)**

![Prometheus targets](screenshots/01-targets.png)

**Alert rules loaded in Prometheus**

![Prometheus alerts](screenshots/02-alerts.png)

**Grafana dashboard (Node Exporter Full)**

![Grafana dashboard](screenshots/03-grafana-dashboard.png)

**Telegram alert notification**

![Telegram alert](screenshots/04-telegram-alert.png)

**All services running under systemd**

![Services running](screenshots/05-services.png)

## Repository structure

```
.
├── prometheus/
│   ├── prometheus.yml          # Scrape jobs, rule files, Alertmanager address
│   ├── alert_rules.yml         # Alert rules
│   └── prometheus.service      # systemd unit
├── node_exporter/
│   └── node_exporter.service
├── alertmanager/
│   ├── alertmanager.service
│   └── alertmanager.example.yml   # Template only, no real token
├── blackbox_exporter/
│   ├── blackbox_exporter.service
│   └── blackbox.yml
├── grafana/
│   └── grafana.repo            # Official Grafana RPM repository
└── screenshots/
```

## Setup overview

1. **Create service users** with no login shell for Prometheus, Node Exporter, Alertmanager and Blackbox Exporter.
2. **Install the binaries** from the official GitHub releases into `/usr/local/bin`. Install Grafana from its official RPM repository.
3. **Copy the config files** from this repository:

   | Repository file | Location on the server |
   |---|---|
   | `prometheus/prometheus.yml` | `/etc/prometheus/prometheus.yml` |
   | `prometheus/alert_rules.yml` | `/etc/prometheus/alert_rules.yml` |
   | `alertmanager/alertmanager.example.yml` | `/etc/alertmanager/alertmanager.yml` (after adding your token) |
   | `blackbox_exporter/blackbox.yml` | `/etc/blackbox_exporter/blackbox.yml` |
   | `grafana/grafana.repo` | `/etc/yum.repos.d/grafana.repo` |
   | `*/*.service` | `/etc/systemd/system/` |

4. **Create a Telegram bot** with @BotFather, then put the bot token and your chat ID in `/etc/alertmanager/alertmanager.yml` and restrict it with `chmod 640`.
5. **Validate the configs**:
   ```bash
   promtool check config /etc/prometheus/prometheus.yml
   amtool check-config /etc/alertmanager/alertmanager.yml
   ```
6. **Start everything**:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now prometheus node_exporter alertmanager blackbox_exporter grafana-server
   ```
7. **Open only the needed ports** (9090 and 3000) in `firewalld`.
8. **In Grafana**, add a Prometheus data source with URL `http://localhost:9090` and import dashboard ID `1860` (Node Exporter Full).

## Testing the alerts

| Test | Expected result |
|---|---|
| `sudo systemctl stop node_exporter` | `ServiceDown` fires, then a Telegram message arrives |
| `sudo systemctl stop grafana-server` | `WebsiteDown` fires, because Blackbox probes `http://localhost:3000` |
| Start the service again | `RESOLVED` message on Telegram |

## Security and hardening

- Each service runs as a dedicated system user with no login shell.
- Node Exporter, Blackbox Exporter and Alertmanager listen on `127.0.0.1` only.
- Only Prometheus (9090) and Grafana (3000) are opened in the firewall.
- Prometheus data retention is limited to 7 days and 2 GB.
- The real Alertmanager config (with the Telegram bot token) is **never committed**. Only `alertmanager.example.yml` with placeholders is in this repository.

## Troubleshooting notes

- **Prometheus failed with "address already in use" on port 9090.** The port was held by `cockpit.socket`, the CentOS web console. Fixed with `sudo systemctl disable --now cockpit.socket`.
- **Browser shows `ERR_SSL_PROTOCOL_ERROR` for Prometheus.** The browser had remembered an old `https` address for the same IP and port. Open the plain `http://` address in an incognito window.

## Future improvements

- Automate the whole setup with an Ansible playbook.
- Build custom Grafana panels with PromQL (CPU, memory, disk).
- Put Grafana behind an Nginx reverse proxy with HTTPS.
- Add more exporters (Docker containers, Nginx).
- Run Blackbox Exporter from a separate host so it can still report when the main server is down.

## Author

Built by [@natwar606-bit](https://github.com/natwar606-bit) as a hands-on DevOps project.
