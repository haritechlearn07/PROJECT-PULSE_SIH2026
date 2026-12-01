# Technical Approach -- ProjectPulse

## 1. System Overview

ProjectPulse is proposed as an AI-assisted monitoring platform for
infrastructure projects under PAIMANA. The intended system combines
project data, data preparation, predictive analytics, explainability,
and a dashboard for monitoring officials.

The architecture described here is a proposed design. The current
repository contains documentation and an interactive HTML concept
prototype; it does not contain a deployed backend, live government-data
integration, or trained machine-learning models.

## 2. Proposed Data Sources

Subject to data availability and authorization, the system may use:

-   **PAIMANA / Centralized Unified Framework (CUF):** Project details,
    progress, expenditure, and monitoring information.
-   **OCMS historical records:** Historical project and cost
    information, including the 2006--2023 period identified in the
    project proposal.
-   **Field submissions:** Progress updates and photographs submitted
    through the proposed field workflow.

Data access, field definitions, completeness, and update frequency would
need to be validated with the relevant data owners.

## 3. Data Preparation

Before analysis, the proposed pipeline would:

1.  Import authorized project records.
2.  Standardize project identifiers, dates, costs, and progress fields.
3.  Check for missing, inconsistent, or duplicate values.
4.  Handle missing values using methods appropriate to each field.
5.  Create analytical features, such as expenditure pace and progress
    trends.
6.  Maintain data-quality indicators so users can understand
    limitations.

Missing values should not automatically be treated as evidence of
project risk. The handling method should be tested and documented.

## 4. Predictive Analytics

### 4.1 Cost-overrun risk

The proposal identifies XGBoost as a candidate model for estimating
cost-overrun risk using historical project and cost information.

Potential input features may include approved and revised costs,
expenditure trends, project characteristics, and historical patterns,
depending on which fields are available and reliable.

### 4.2 Schedule-delay risk

The proposed schedule analysis compares reported physical progress and
expenditure pace over time. Forecasting methods, including Prophet or
suitable regression baselines, may be evaluated where the available data
supports them.

### 4.3 Model evaluation

Candidate models should be compared with simple baselines, such as
linear regression and Earned Value Management (EVM)-based indicators.
Evaluation should use appropriate historical validation, avoid data
leakage, and report performance measures relevant to cost and schedule
forecasting.

## 5. Explainability

SHAP is proposed to help explain which input factors contribute to a
model's estimate. Explanations should be presented as decision-support
information, not as proof that a particular factor caused a delay or
cost increase.

## 6. Proposed Application Architecture

The following components are envisaged:

-   **Data ingestion layer:** Imports authorized PAIMANA/OCMS data and
    field submissions.
-   **Data storage:** PostgreSQL is proposed for structured project and
    monitoring records.
-   **Analytics layer:** Runs data preparation, forecasting, risk
    scoring, and model evaluation.
-   **Application/API layer:** Makes approved project information and
    analytical results available to the user interface.
-   **Dashboard:** Displays portfolio summaries, project details, and
    risk indicators.
-   **Project Assistant:** A proposed language-model-based interface for
    natural-language questions over authorized project information.
-   **Field capture:** A proposed WhatsApp Business API workflow for
    progress updates and photographs.

These are design proposals, not implemented services in this repository.

## 7. Human Review and Responsible Use

Risk scores should support, not replace, official monitoring decisions.
Users should be able to inspect source information, understand data
limitations, and review explanations before taking action. Access
controls, audit logs, data protection, and human verification would be
required before any real-world deployment.

## 8. Prototype Status

The included `projectpulse.html` file is an interactive front-end
concept using illustrative sample data. It demonstrates selected
dashboard and interaction ideas. It is not connected to PAIMANA or OCMS
and does not execute the proposed predictive models.

## 9. References and Technologies Identified in the Proposal

-   PAIMANA / Centralized Unified Framework (CUF)
-   OCMS historical project records (2006--2023)
-   XGBoost
-   Prophet
-   SHAP
-   Earned Value Management (EVM)
-   PostgreSQL
-   WhatsApp Business API

The suitability and availability of each technology or data source must
be confirmed during implementation.
