Weather Intelligence Platform

A distributed, multi-node weather intelligence system built on a Raspberry Pi cluster that ingests real-time sensor data, processes it through an event-driven pipeline, and exposes analytics, dashboards, and alerting capabilities.

🚀 Overview

This project simulates a production-style data platform, integrating multiple real-world data sources including SDR sensors, MQTT streams, and Home Assistant into a unified system.

🧱 Core Components
MQTT ingestion layer (Home Assistant, SDR)
Python-based data processing pipeline
MariaDB time-series storage
Grafana dashboards
Cloudflare Tunnel for external access
⚡ Current Capabilities
Real-time environmental data ingestion
Time-series storage and querying
Dashboard visualization
🔧 In Progress
API service (FastAPI)
Intelligent alerting engine
🌐 Live System
Dashboard: https://weather.twdhomelab.com
🧠 Architecture

See: /docs/architecture.md
