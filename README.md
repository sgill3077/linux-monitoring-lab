# 📊 Linux Monitoring Lab

![Fedora](https://img.shields.io/badge/Fedora-44-294172?style=for-the-badge&logo=fedora&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Node Exporter](https://img.shields.io/badge/Node_Exporter-Metrics-FFCA28?style=for-the-badge)
![SELinux](https://img.shields.io/badge/SELinux-Enforcing-2E8B57?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-System_Monitoring-FCC624?style=for-the-badge&logo=linux&logoColor=black)

---

## 📌 Overview

This project implements a Linux monitoring stack on Fedora Linux using Node Exporter, Prometheus, and Grafana.

The solution collects, stores, and visualizes real-time system performance metrics, providing visibility into system health and resource utilization.

---

## ✨ Current Functionality

- System metrics collection with Node Exporter
- Metrics scraping and storage with Prometheus
- Grafana dashboard visualization
- CPU monitoring
- Memory monitoring
- Disk usage monitoring
- Network traffic monitoring
- System uptime monitoring
- SELinux-aware service integration

---

## 🏗️ Architecture

```text
Fedora Linux
      │
      ▼
Node Exporter (9100)
      │
      ▼
Prometheus (9090)
      │
      ▼
Grafana (3000)
```

---

## 🛠️ Technology Stack

- Fedora Linux 44
- Node Exporter
- Prometheus
- Grafana
- SELinux

---

## 📸 Screenshots

### Grafana Dashboard

![Grafana Dashboard](screenshots/grafana-dashboard.png)

### Prometheus Targets

![Prometheus Targets](screenshots/prometheus-targets.png)

### Node Exporter Service

![Node Exporter Service](screenshots/node-exporter-service.png)

---

## 🎯 Key Learning Outcomes

- Deploying monitoring services on Fedora Linux
- Configuring Prometheus data collection
- Building Grafana dashboards
- Understanding observability fundamentals
- Troubleshooting service connectivity issues
- Diagnosing and resolving SELinux policy restrictions

---

## 🔍 Troubleshooting Highlight

During deployment, Grafana was unable to connect to Prometheus due to SELinux restrictions.

### Symptom

```text
Grafana datasource test failed
Permission denied connecting to Prometheus
```

### Investigation

```bash
sudo ausearch -m AVC -ts recent
```

### Root Cause

```text
SELinux blocked Grafana from connecting to the Prometheus service on port 9090.
```

### Resolution

```bash
sudo setsebool -P grafana_can_tcp_connect_prometheus_port on
sudo systemctl restart grafana-server
```

This restored connectivity between Grafana and Prometheus while maintaining SELinux in Enforcing mode.

---

## 🚀 Verification Commands

### Verify Node Exporter

```bash
curl http://localhost:9100/metrics
```

### Verify Prometheus

```bash
curl http://localhost:9090/-/healthy
```

### Check Services

```bash
systemctl status node_exporter
systemctl status prometheus
systemctl status grafana-server
```

---

## 🔧 Future Enhancements

- Alerting with Alertmanager
- Custom Grafana dashboards
- Container monitoring
- Log aggregation
- Email notifications

---

## 📘 Purpose

This project was built for learning and portfolio demonstration, focusing on Linux monitoring, observability, metrics collection, dashboard visualization, and SELinux troubleshooting.

---

## GitHub Repository 🔗

Repository:

https://github.com/sgill3077/linux-monitoring-lab
