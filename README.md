# Enterprise AI Governance & DLP Hardening Framework

## Overview
This repository documents a robust security framework for governing Generative AI (GenAI) within regulated environments (NIST 800-171 / CMMC Level 2). It focuses on preventing data exfiltration of CUI, FCI, and PII while maintaining executive productivity.

## Key Technical Implementations

### 1. AI-Contextual Sensitive Info Types (SIT)
Traditional SITs often fail in conversational AI contexts. This framework utilizes a **High-Confidence AI Logic** pattern:
* **Primary Element:** CUI Keywords / Regex.
* **Supporting Evidence:** AI Intent Keywords (e.g., *summarize, draft, analyze*).
* **Proximity:** Strict **150-character limit** to ensure context-aware detection in chat prompts.

### 2. Tiered Sensitivity Labels & AI "Blinding"
Implemented a tiered permission model to control AI extraction rights:
* **Standard Users (Restricted Editor):** Strips the `EXTRACT` right. Microsoft 365 Copilot is "blinded" to these files, preventing accidental leakage in AI summaries.
* **Executive Exception (Editor):** Retains AI productivity features for authorized leadership (CEO/CFO).
* **Container Governance:** Enabled `EnableMIPLabels` via PowerShell to extend protection to SharePoint and Teams containers.

### 3. Shadow AI Remediation & Data Sovereignty
Using **Microsoft Entra Global Secure Access (GSA)** and **Defender for Cloud Apps**, we enforce a "US-Sovereign Only" AI policy:
* **Hard Block:** Unsanctioned foreign-hosted AI platforms (e.g., platforms based in Spain, Israel, Sweden) are blocked at the URL level.
* **Traffic Tunneling:** All GenAI traffic is routed through a dedicated Microsoft Traffic Profile for real-time inspection.

### 4. Observability & Monitoring
* **Entra Insights:** Utilizing Generative AI Insights logs to monitor identity-based risks and Agent ID interactions.
* **Purview AI Observability:** Centralized dashboard for monitoring oversharing and sensitive data trends across sanctioned agents.

## Usage & Compliance
This framework aligns with the **SOP AI-01 (Acceptable Use of AI)**, mandating a "Human-in-the-Loop" fact-checking process and a US-based data residency requirement for all AI processing.
