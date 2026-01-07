# 🏗️ VitaGuard AI – Internal Architecture

This document explains how VitaGuard AI operates internally,
from data ingestion to clinical decision output.

## 1. Architectural Style

VitaGuard AI follows a **Modular Service-Oriented Architecture**
to ensure maintainability and future scalability.

### Core Layers:
- Presentation Layer (Frontend)
- Clinical API Layer (Backend)
- AI Logic Engine
- Reporting Engine
- Synthetic Data Engine

## 2. Backend Layer (FastAPI)

The backend acts as the system orchestrator:

- Receives laboratory, pharmacy, and vital sign inputs
- Manages patient identity using a unified medical ID
- Triggers AI risk evaluation pipelines
- Routes outputs to reporting and alert modules

The system is designed for **event-driven clinical processing**.

## 3. AI Logic Engine (Nephrology Module)

The AI core resides within a nephrology-focused logic engine.

### Hybrid Pattern Analysis:
- Tree-based models for structured laboratory values
- Temporal models for vital sign trends

### Multi-Dimensional Correlation:
The engine performs parallel evaluations across:
1. Laboratory results (LIS)
2. Vital signs
3. Medication profiles
4. Clinical notes and context

## 4. Explainability Layer (Rationale Trace)

Rather than producing a raw risk score, the system generates a
**clinical rationale trace**, explaining:

- Why the alert was triggered
- Which parameters contributed
- How medical thresholds were interpreted

This layer is designed to support **clinical trust and auditability**.

## 5. Data Integration Logic

- Laboratory and pharmacy data are retrieved using a unified patient ID
- Medication logic distinguishes between:
  - Scheduled pharmacy prescriptions
  - Emergency nurse-entered medications
- Vital sign monitoring includes urine output as a key nephrology indicator

## 6. Reporting Engine

The reporting module converts system output into formal medical documents.

Features include:
- Structured PDF reports
- Executive summaries for clinicians
- Embedded AI rationale explanations
- Dual-language (Arabic / English) support

## 7. Synthetic PhysioEngine

To avoid the use of real patient data, VitaGuard AI includes
a physiological simulation engine that generates:

- Synthetic patient profiles
- Chronic condition scenarios
- Realistic laboratory and vital sign patterns

This enables safe system testing without privacy risks.
