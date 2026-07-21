<div align="center">

# 🌏 FlowResilienceAI Enterprise v7.0

### AI-Powered Disaster Resilience & Emergency Decision Support Platform

**Artificial Intelligence × GIS × Data Engineering × Explainable AI × Large Language Model**

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)]()
[![Flask](https://img.shields.io/badge/Flask-Web_Framework-black.svg)]()
[![FastAPI](https://img.shields.io/badge/FastAPI-AI_API-green.svg)]()
[![MySQL](https://img.shields.io/badge/MySQL-Database-orange.svg)]()
[![Docker](https://img.shields.io/badge/Docker-Container-blue.svg)]()
[![License](https://img.shields.io/badge/License-MIT-success.svg)]()

---

🇹🇼 中文 ｜ 🇺🇸 English

</div>

---

# 🇹🇼 中文介紹

## 📖 專案簡介

FlowResilienceAI Enterprise v7.0 是一套結合 **人工智慧（AI）、地理資訊系統（GIS）、大型語言模型（LLM）及資料工程（Data Engineering）** 的智慧災害決策支援平台。

本平台可整合政府開放資料、IoT 感測資料及歷史災害資料，透過機器學習模型與 AI Copilot，協助防災單位進行：

- 災害風險預測
- 即時預警
- 堰塞湖分析
- 潰決時間估算
- 撤離決策支援
- 情境模擬
- GIS 視覺化
- AI 決策輔助

---

# 🎯 系統特色

✅ AI 災害風險預測

✅ Explainable AI（SHAP）

✅ 三級預警（Green / Yellow / Red）

✅ Barrier Dam Detection

✅ Failure Time Estimation

✅ Evacuation Planning

✅ Scenario Simulation

✅ GIS Dashboard

✅ AI Copilot

✅ 即時 WebSocket 推播

✅ Docker 微服務架構

---

# 🏗 系統架構

```
Government Open Data
          │
          ▼
     ETL Pipeline
          │
          ▼
      MySQL Database
          │
          ▼
 Feature Engineering
          │
          ▼
 ┌────────────────────┐
 │ LSTM               │
 │ XGBoost            │
 │ Random Forest      │
 └────────────────────┘
          │
          ▼
 Model Fusion Engine
          │
          ▼
 Explainable AI (SHAP)
          │
          ▼
 Decision Engine
          │
 ┌────────┴────────┐
 ▼                 ▼
GIS Dashboard   AI Copilot
          │
          ▼
 Emergency Operator
```

---

# 🤖 AI 模組

本系統採用 Hybrid AI 架構：

| Model | Purpose |
|--------|----------|
| LSTM | 時間序列預測 |
| XGBoost | 災害風險分類 |
| Random Forest | 輔助分類 |
| SHAP | Explainable AI |
| Groq LLM | AI Copilot |

---

# 🛰 政府資料來源

- 中央氣象署（CWA）
- 經濟部水利署（WRA）
- 農業部農村發展及水土保持署（ARDSWC）
- 地方政府 Open Data
- GIS 圖資
- IoT 感測器

---

# 🛡 資訊安全

本平台導入多層防護：

- Zero Trust
- RBAC
- ABAC
- JWT Authentication
- OAuth2
- HTTPS / TLS
- API Token
- Audit Log
- AES-256 Encryption
- Docker Isolation
- Backup & Disaster Recovery

---

# 🖥 技術架構

Frontend

- PHP
- HTML5
- JavaScript
- Bootstrap
- Leaflet
- CesiumJS

Backend

- Flask
- FastAPI
- RESTful API

AI

- Python
- LSTM
- XGBoost
- Random Forest
- SHAP

Database

- MySQL
- Redis

Infrastructure

- Docker
- Docker Compose
- Linux
- Nginx

---

# 🚀 Future Roadmap

- Digital Twin
- Satellite Image Analysis
- Multi-Hazard Prediction
- Reinforcement Learning
- Federated Learning
- Edge AI
- Mobile PWA
- Cross-agency Collaboration

---

# 🇺🇸 English

## 📖 Overview

FlowResilienceAI Enterprise v7.0 is an AI-powered disaster resilience and emergency decision support platform integrating Artificial Intelligence, GIS, Data Engineering, Explainable AI, and Large Language Models.

The platform assists emergency management agencies by combining government open data, IoT sensor information, and machine learning models to support real-time disaster response and strategic decision making.

---

# 🚀 Key Features

- AI-powered Disaster Risk Prediction
- Explainable AI (SHAP)
- Green / Yellow / Red Warning System
- Barrier Dam Detection
- Failure Time Estimation
- Evacuation Decision Support
- Scenario Simulation
- GIS Dashboard
- AI Copilot
- Real-time WebSocket Notification
- Docker-based Microservice Architecture

---

# 🧠 AI Models

| AI Model | Description |
|-----------|-------------|
| LSTM | Time-series Forecasting |
| XGBoost | Disaster Risk Classification |
| Random Forest | Ensemble Classification |
| SHAP | Explainable AI |
| Groq LLM | AI Copilot |

---

# 🛰 Data Sources

- Central Weather Administration (CWA)
- Water Resources Agency (WRA)
- Agency of Rural Development and Soil and Water Conservation (ARDSWC)
- Local Government Open Data
- GIS Spatial Data
- IoT Sensors

---

# 🔐 Security

FlowResilienceAI follows a defense-in-depth strategy:

- Zero Trust Architecture
- RBAC
- ABAC
- OAuth 2.0
- JWT Authentication
- HTTPS / TLS Encryption
- API Token Authentication
- Audit Logging
- AES-256 Encryption
- Docker Isolation
- Backup & Disaster Recovery

---

# 🏗 Technology Stack

### Frontend

- PHP
- HTML5
- JavaScript
- Bootstrap
- Leaflet
- CesiumJS

### Backend

- Flask
- FastAPI
- RESTful API

### AI

- Python
- LSTM
- XGBoost
- Random Forest
- SHAP
- Groq API

### Database

- MySQL
- Redis

### Infrastructure

- Docker
- Docker Compose
- Linux
- Nginx

---

# 📌 Future Development

- Digital Twin
- AI-powered Decision Intelligence
- Smart Evacuation
- Multi-Hazard Prediction
- Federated Learning
- Edge AI Deployment
- Real-time IoT Integration
- Cross-domain Collaboration

---
# 📜 FlowResilienceAI Enterprise Changelog

---

# v1.0 Prototype
Initial Release

### Features
- 基本 GIS 地圖
- 災害事件管理
- 使用者登入
- PHP + MySQL 架構

---

# v2.0 Data Integration

### New Features

- 政府 Open Data 串接
- 氣象資料整合
- 水位資料整合
- ETL Pipeline

### Improvements

- 資料清理
- 自動更新排程

---

# v3.0 AI Prediction

### New Features

- LSTM 時間序列預測
- XGBoost 分類
- Random Forest
- AI Risk Score

### Improvements

- 預測速度提升
- 模型管理

---

# v4.0 GIS Intelligence

### New Features

- Leaflet GIS
- Cesium 3D
- 即時事件圖層
- 熱點分析

---

# v5.0 Emergency Decision

### New Features

- Barrier Dam Detection
- Failure Time Estimation
- Evacuation Planning
- Scenario Simulation

---

# v6.0 AI Copilot

### New Features

- Groq LLM
- AI Copilot
- SHAP Explainable AI
- AI Disaster Summary
- AI Report Generation
- SOP Recommendation

---

# v7.0 Enterprise

### Major Release

#### Security

- Zero Trust
- RBAC
- ABAC
- JWT
- OAuth2
- Audit Log
- HTTPS
- Backup

#### Architecture

- Flask Modular Services
- FastAPI AI Services
- Docker
- Redis
- WebSocket
- API Gateway

#### AI

- Explainable AI
- Hybrid AI
- Model Fusion
- AI Confidence Score

#### Platform

- Public PWA
- Admin Dashboard
- GIS Dashboard
- AI Copilot
- Government Open Data
# 📄 License

MIT License

---

<div align="center">

Developed with ❤️ for Disaster Resilience, Artificial Intelligence and Smart Emergency Management.

</div>
