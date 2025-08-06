# System Monitoring with Prometheus + Grafana

## Project Overview
This project demonstrates how to monitor CPU, Memory, Disk, and Network usage of a Linux server using **Prometheus** for metrics collection and **Grafana** for visualization. The monitoring stack is installed on an AWS EC2 instance running Amazon Linux 2023.

---

## Architecture
- **AWS EC2** instance hosts:
  - **Node Exporter**: Collects server metrics.
  - **Prometheus**: Scrapes metrics from Node Exporter and itself.
  - **Grafana**: Visualizes metrics from Prometheus.

---

## Prerequisites
- AWS Account with EC2 permissions.
- Basic knowledge of Linux commands and SSH.
- Git installed locally (optional for pushing project to GitHub).

---

## Step-by-Step Setup

### 1. Launch AWS EC2 Instance
- Use **Amazon Linux 2023 AMI**.
- Instance Type: **t2.micro** (Free Tier).
- Security Group Ports:
  - SSH (22) - restrict to your IP.
  - HTTP (80), Grafana (3000), Prometheus (9090), Node Exporter (9100).

### 2. Connect to EC2 via SSH
```bash
ssh -i <your-key.pem> ec2-user@<EC2-Public-IP>
```
### 3. Install Prometheus
```bash
sudo yum update -y
sudo yum install wget tar -y
wget https://github.com/prometheus/prometheus/releases/download/v2.52.0/prometheus-2.52.0.linux-amd64.tar.gz
tar -xvf prometheus-2.52.0.linux-amd64.tar.gz
cd prometheus-2.52.0.linux-amd64
./prometheus --config.file=prometheus.yml &
```
- Edit prometheus.yml to add Node Exporter as a scrape target:
scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']
- Run Prometheus
```bash
./prometheus --config.file=prometheus.yml &
```
- Access Prometheus at: http://<EC2-Public-IP>:9090

### 4. Install Node Exporter
```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.0/node_exporter-1.8.0.linux-amd64.tar.gz
tar xvf node_exporter-1.8.0.linux-amd64.tar.gz
cd node_exporter-1.8.0.linux-amd64
./node_exporter &
```
### Install and Run Grafna
```bash
sudo tee /etc/yum.repos.d/grafana.repo <<EOF
[grafana]
name=grafana
baseurl=https://packages.grafana.com/oss/rpm
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://packages.grafana.com/gpg.key
EOF

sudo yum install grafana -y
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```
-Access Grafana at: http://<EC2-Public-IP>:3000
-Login: admin / admin

### 6. Configure Grafana
Add Prometheus as a data source with URL: http://localhost:9090
Import Node Exporter dashboard (ID: 1860) to visualize metrics.
Files Included
prometheus.yml — Prometheus configuration.
grafana_dashboard.json — Exported Grafana dashboard.
This README.md.
Cost Optimization Tips
Use t2.micro EC2 instance (free tier).
Stop EC2 when not in use.
Restrict security group ports to your IP.
Avoid unnecessary services.
How to Stop the Project
Kill running Prometheus and Node Exporter processes.
Stop Grafana service:

```bash
sudo systemctl stop grafana-server
```

## References
Prometheus Docs: https://prometheus.io/docs/
Node Exporter Github: https://github.com/prometheus/node_exporter
Grafana Docs: https://grafana.com/docs/


## sAuthor
Sree Harika Bhupatiraju
Email: sreeharikadatla@gmail.com