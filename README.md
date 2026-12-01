# 🚀 ProjectPulse
### PAIMANA Predictive Monitoring | Smart India Hackathon 2026

**From Reporting to Forecasting — Predict project risks before they become critical.**

ProjectPulse is a proposed AI-powered predictive monitoring solution designed to identify potential cost overruns and schedule delays in infrastructure projects under the PAIMANA framework.

Unlike traditional monitoring systems that primarily report current project status, ProjectPulse aims to forecast where projects are heading and provide early warnings to support timely intervention.

---

## 🎯 Problem Statement

**SIH26103 – Web-based Integrated Project Monitoring Platform**

- **Organisation:** Ministry of Statistics and Programme Implementation (MoSPI)
- **Event:** Smart India Hackathon 2026
- **Theme:** Smart Automation
- **Team Name:** ProjectPulse
- **Team ID:** 26103

## 💡 Our Proposed Solution

ProjectPulse combines historical project records, monthly Common Upload Form (CUF) updates and real-time field information to predict project risks.

The solution focuses on three major capabilities:

1. Predicting potential cost overruns.
2. Forecasting project completion delays.
3. Generating early-warning alerts for responsible officers.

## ✨ Key Features

| Feature | Description |
|---|---|
| Cost Overrun Prediction | XGBoost-based cost risk estimation |
| Time Overrun Prediction | Forecasts expected project delays |
| Early-Warning Alerts | Flags projects crossing risk thresholds |
| WhatsApp Field Capture | Collects progress updates and photographs |
| Geo-Verified Proof | Uses GPS-matched milestone photographs |
| AI Project Assistant | Enables natural-language project risk queries |
| Predictive Dashboard | Displays monitoring insights and project risks |

## 🧠 Predictive Analytics

### 1. Cost Overrun Model
Uses XGBoost regression trained on historical OCMS and PAIMANA cost records.

### 2. Time Overrun Model
Uses forecasting techniques to estimate expected delays based on project progress and expenditure pace.

### 3. Explainable AI
Uses SHAP to identify the major factors contributing to individual project risk predictions.

### 4. Early-Warning System
Identifies projects requiring attention and supports nodal officers with evidence-based alerts.

## 🏗️ Proposed Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Cost Prediction | XGBoost |
| Time Forecasting | Prophet |
| Explainable AI | SHAP |
| AI Assistant | LLM-based architecture |
| Field Communication | WhatsApp Business API |
| Data Processing | Python |

*These technologies represent the proposed architecture, not a claim of completed implementation.*

## 🔄 How ProjectPulse Works

1. Historical project data is collected from OCMS and PAIMANA.
2. Monthly CUF updates provide project progress and expenditure information.
3. Field officers submit progress updates through WhatsApp.
4. GPS-matched photographs provide additional milestone evidence.
5. Predictive models analyse the available information.
6. Project risk scores and forecasts are generated.
7. High-risk projects are flagged for attention.
8. Insights are presented through a dashboard and AI assistant.

## 📊 Expected Impact

According to the proposed solution in our SIH presentation:

- 1,981 projects across 17 ministries could be risk-scored monthly.
- 22 infrastructure sectors could be covered by a shared prediction architecture.
- Early intervention could help reduce cost escalations.
- Monitoring agencies could prioritise site visits based on project risk.
- Explainable predictions could support evidence-based decisions.

These are proposal-level impact estimates, not measured implementation results.

## 📁 Repository Structure

```text
ProjectPulse-SIH2026/
│
├── README.md
├── ProjectPulse-SIH26103.pdf
├── projectpulse.html
│
├── docs/
│   ├── Problem-Statement.md
│   ├── Proposed-Solution.md
│   ├── Technical-Approach.md
│   └── Feasibility-and-Impact.md
│
├── architecture/
│   ├── System-Architecture.png
│   └── Workflow-Diagram.png
│
├── screenshots/
│
├── LICENSE
└── .gitignore
```

## 📌 Current Project Status

**Stage:** Concept Development and Solution Architecture.

This repository presents the ProjectPulse concept, proposed technical architecture, predictive monitoring approach, feasibility analysis and interactive dashboard prototype.

The production software, trained machine learning models and live PAIMANA integration have not yet been implemented.

## 📚 References

- PAIMANA Portal and Common Upload Form (CUF)
- OCMS historical project records (2006–2023)
- XGBoost
- Prophet
- SHAP
- Earned Value Management (EVM)
- Twilio WhatsApp Business API

## 🏆 Smart India Hackathon 2026

**ProjectPulse – Predicting Risks Before They Become Reality.**

---

⭐ If you find this project interesting, consider starring this repository.

#SIH2026 #ProjectPulse #SIH26103 #ArtificialIntelligence #MachineLearning #PredictiveAnalytics #SmartAutomation
