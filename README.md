# ⬡ CloudOps NOC Monitoring Dashboard

A production-grade Network Operations Centre dashboard built with Flask + Chart.js,
modelled on Grafana / AWS CloudWatch. Real-time metrics, incident detection, service
monitoring, and an alert engine — all in a dark industrial UI.

---

## Architecture

```
cloudops/
├── app.py                  # Flask backend — metrics engine
├── requirements.txt
├── start.sh                # One-command launcher
├── logs/
│   └── alerts.log          # Persistent alert log (auto-created)
├── templates/
│   └── index.html          # Dashboard HTML shell
└── static/
    ├── css/
    │   └── dashboard.css   # Dark NOC theme — CSS variables, grid layout
    └── js/
        └── dashboard.js    # Chart.js + Fetch API polling loop
```

## Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Backend     | Python 3.10+ · Flask 3.x            |
| Metrics     | psutil (CPU, RAM, Disk, Net, Temp)  |
| Time-series | `collections.deque` ring buffer     |
| Frontend    | Vanilla JS ES2022 + Chart.js 4.x    |
| Fonts       | JetBrains Mono · Space Grotesk      |
| Transport   | Fetch API, JSON, polling @ 2 s      |

---

## Quick Start

### Option A — Shell script (recommended)

```bash
chmod +x start.sh
./start.sh
```

### Option B — Manual

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open **http://localhost:5000** in your browser.

---

## API Endpoints

| Endpoint    | Description                                         |
|-------------|-----------------------------------------------------|
| `GET /`     | Dashboard UI                                        |
| `GET /metrics` | CPU, RAM, disk, network history, incidents, alerts |
| `GET /services` | Service health (nginx, flask, ssh, redis, …)    |
| `GET /network`  | Traffic stats, connections, packet rates        |

### Sample `/metrics` response (abridged)

```json
{
  "timestamp": "14:32:07",
  "server": { "hostname": "ec2-prod-01", "os": "Linux 6.x", "public_ip": "…" },
  "current": {
    "cpu":  { "value": 45.2, "severity": "OK" },
    "mem":  { "value": 62.1, "severity": "WARNING", "used_gb": 10.2, "total_gb": 16.0 },
    "disk": { "value": 30.0, "severity": "OK" }
  },
  "history": { "timestamps": […], "cpu": […], "mem": […], "disk": […], "net_in": […], "net_out": […] },
  "health":  { "score": 92, "incident": "WARNING" },
  "incidents": [ { "time": "14:30:01", "severity": "WARNING", "message": "…" } ],
  "alerts":    [ { "time": "14:30:01", "level": "WARNING",  "message": "…" } ]
}
```

---

## Alert Thresholds (configurable in `app.py`)

| Metric | Warning | Critical |
|--------|---------|----------|
| CPU    | 70%     | 85%      |
| Memory | 75%     | 90%      |
| Disk   | 80%     | 90%      |

Alerts are:
- Rendered live in the **Alert Stream** panel
- Written to `logs/alerts.log` with timestamps

---

## Dashboard Sections

1. **Real-Time Charts** — CPU · RAM · Disk · Network I/O (Chart.js, 30-point rolling window)
2. **Metric Cards** — Current values, status badges, progress bars
3. **Incident Management** — Health gauge (0–100), incident timeline
4. **Service Status** — LED indicators for Nginx, Flask, SSH, Redis, PostgreSQL
5. **Network Traffic** — Inbound/outbound bars, connections, packet rates
6. **System Insights** — Load average, processes, swap, temperature, uptime
7. **Alert Stream** — Live severity-coded alert feed

---

## Production Deployment

```bash
# gunicorn (recommended)
pip install gunicorn
gunicorn -w 1 -b 0.0.0.0:5000 --timeout 30 app:app

# systemd service
# Copy cloudops.service to /etc/systemd/system/ and enable it
```

> **Note**: Use a single worker (`-w 1`) to preserve the shared deque state.
> For multi-process deployments, migrate state to Redis.

---

## Customisation

- **Thresholds**: Edit `CPU_WARN`, `CPU_CRIT` etc. at the top of `app.py`
- **History length**: Change `HISTORY_LENGTH` (default 90 = 3 minutes at 2 s intervals)
- **Services**: Add entries to the `probe()` calls in `/services` endpoint
- **Colors**: Edit CSS variables in `dashboard.css` `:root` block
- **Refresh rate**: Change `REFRESH_MS` in `dashboard.js` (default 2000 ms)
