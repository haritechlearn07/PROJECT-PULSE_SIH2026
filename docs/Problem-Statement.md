# Problem Statement -- ProjectPulse

## 1. Introduction

Infrastructure projects play an important role in national development.
Monitoring these projects requires continuous tracking of project
progress, expenditure, timelines and completion status.

The PAIMANA framework provides a platform for monitoring important
infrastructure projects. However, traditional monitoring primarily
focuses on reporting the current project status.

ProjectPulse proposes extending this approach through predictive
analytics and early-warning capabilities.

## 2. Problem Statement

**SIH Problem Statement ID: SIH26103**

The proposed solution addresses the need for a web-based integrated
project-monitoring platform that can identify potential project risks
before they become serious.

Traditional monitoring approaches may identify cost overruns and
schedule delays only after they have already developed.

This creates challenges for monitoring agencies and responsible officers
in taking timely corrective action.

## 3. Key Challenges

### 3.1 Delayed Identification of Cost Overruns

Projects may experience increasing costs due to changing requirements,
expenditure patterns and implementation challenges.

Identifying these risks at a later stage can reduce opportunities for
early intervention.

### 3.2 Schedule Delays

Differences between planned progress and actual progress can lead to
delays in project completion.

Traditional reporting may not adequately forecast the expected delay.

### 3.3 Limited Real-Time Field Information

Monthly reporting may not capture every important development occurring
at project sites.

Additional field-level information can improve monitoring and risk
assessment.

### 3.4 Lack of Predictive Insights

Monitoring project status does not necessarily indicate how a project
will perform in the future.

Predictive analytics can help estimate potential risks using historical
and current project information.

### 3.5 Transparency and Trust

Automated risk predictions need to be understandable to responsible
officers.

Without explanations for risk scores, decision-makers may find it
difficult to trust automated predictions.

## 4. Need for the Proposed Solution

An improved monitoring approach should:

-   Predict possible cost overruns before they become critical.
-   Estimate expected project completion delays.
-   Incorporate monthly project progress and expenditure information.
-   Capture additional field-level progress updates.
-   Generate early-warning alerts for high-risk projects.
-   Explain the major factors contributing to risk predictions.
-   Support evidence-based monitoring decisions.

## 5. ProjectPulse Approach

ProjectPulse proposes combining historical OCMS and PAIMANA information,
Common Upload Form (CUF) updates and WhatsApp-based field information.

The proposed system uses:

-   XGBoost regression for cost-overrun prediction.
-   Prophet for time-overrun forecasting.
-   SHAP for explaining prediction factors.
-   WhatsApp-based field capture for additional progress information.
-   A monitoring dashboard and AI assistant for presenting insights.

## 6. Expected Outcome

The proposed solution aims to transform project monitoring from reactive
reporting into proactive forecasting.

It is expected to help monitoring agencies identify projects requiring
attention, prioritise field visits and support timely intervention.

## 7. Conclusion

ProjectPulse aims to improve infrastructure project monitoring by
introducing predictive intelligence, real-time field signals and
explainable risk assessment.

**From reporting to forecasting --- identifying where a project is
heading before cost or schedule slip becomes irreversible.**

------------------------------------------------------------------------

**Project:** ProjectPulse\
**Hackathon:** Smart India Hackathon 2026\
**Problem Statement ID:** SIH26103\
**Organisation:** Ministry of Statistics and Programme Implementation
(MoSPI)
