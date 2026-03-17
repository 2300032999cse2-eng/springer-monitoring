# Springer Capital Monitoring Stack

## What This Does
Real time server monitoring using Prometheus and Grafana.
Monitors CPU, RAM, Disk, Network automatically.

## Tools Used
- Prometheus → collects metrics every 15 seconds
- Grafana → visualizes metrics as graphs
- Node Exporter → collects Linux system metrics
- Docker Compose → runs entire stack with one command

## How to Start
docker-compose up -d

## Access
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (admin/springer123)

## Dashboard
Import dashboard ID 1860 for full server monitoring
