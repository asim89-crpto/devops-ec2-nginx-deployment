# 🚀 DevOps Deployment — ASP.NET Core API on AWS EC2

## Overview

Production deployment of ASP.NET Core Web API using:

- AWS EC2 (Ubuntu 24.04)
- Nginx Reverse Proxy
- systemd Service
- Linux-based deployment workflow

---

## Architecture

Client → Nginx (Port 80) → Kestrel (.NET on 5000)

---

## Live Endpoint

http://13.43.92.84/health

---

## Repository Structure

- nginx/ → Reverse proxy configuration
- systemd/ → Service configuration
- docs/ → Deployment guide

---

## Author

Muhammad Asim
