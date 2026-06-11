# PhoenixOps 🔥

PhoenixOps is a self-healing infrastructure project that aims to monitor containerized applications, detect failures, and automatically perform recovery actions.

## Current Status

Version 1 (In Progress)

### Completed

* Built a Flask demo application
* Containerized the application using Docker
* Created the foundation for the PhoenixOps monitoring system
* Set up project structure

### Project Structure

```text
PhoenixOps/
│
├── app/
│   ├── app.py
│   └── Dockerfile
│
└── phoenix/
    └── monitor.py
```

## Tech Stack

* Python
* Flask
* Docker

## Roadmap

### Phase 1

* [x] Dockerized application
* [x] Monitoring service setup
* [ ] Container status detection
* [ ] Automatic container restart

### Phase 2

* [ ] Incident logging
* [ ] Health checks
* [ ] Recovery history dashboard

### Phase 3

* [ ] Prometheus integration
* [ ] Grafana dashboards
* [ ] Anomaly detection

## Goal

PhoenixOps aims to simulate real-world self-healing infrastructure by automatically detecting failures and restoring services with minimal downtime.
