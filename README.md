# Enterprise AI Governance &amp; DLP Hardening Framework

![Microsoft Purview](https://img.shields.io/badge/Microsoft%20Purview-5C2D91?style=flat-square) ![Microsoft 365 Copilot](https://img.shields.io/badge/Microsoft%20365%20Copilot-107C10?style=flat-square) ![Defender for Cloud Apps](https://img.shields.io/badge/Defender%20for%20Cloud%20Apps-0078D4?style=flat-square) ![Entra Global Secure Access](https://img.shields.io/badge/Entra%20Global%20Secure%20Access-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![NIST 800-171](https://img.shields.io/badge/NIST%20800--171-2E3440?style=flat-square)

A security framework for governing **generative AI** in regulated environments (NIST SP 800-171 / CMMC Level 2). It prevents CUI, FCI and PII from leaking through AI tools while keeping leadership productive.

## Key implementations

### 1. AI-aware sensitive information types

Traditional sensitive info types often miss conversational AI prompts. This framework uses a **high-confidence AI pattern**:

| Element | Configuration |
|---|---|
| **Primary element** | CUI keywords and regex |
| **Supporting evidence** | AI-intent keywords (*summarize, draft, analyze*) |
| **Proximity** | Strict 150-character window for context-aware detection in prompts |

### 2. Tiered sensitivity labels and AI "blinding"

- **Standard users (Restricted Editor):** the `EXTRACT` usage right is removed, so Microsoft 365 Copilot can't summarize those files
- **Executive exception (Editor):** keeps AI features for authorized leadership
- **Container governance:** `EnableMIPLabels` is turned on so labels extend to SharePoint sites and Teams

### 3. Shadow-AI controls and data residency

With **Entra Global Secure Access** and **Defender for Cloud Apps**, the framework enforces a US-hosted-only AI policy:

- **Hard block:** unsanctioned, non-US-hosted AI platforms are blocked at the URL level
- **Traffic tunneling:** all generative AI traffic goes through a dedicated Microsoft traffic profile for real-time inspection

### 4. Observability

- **Entra insights:** generative AI insight logs for identity-based risk and agent interactions
- **Purview AI observability:** a central view of oversharing and sensitive-data trends across sanctioned agents

## Policy alignment

The framework supports an **Acceptable Use of AI** standard operating procedure. It requires human-in-the-loop fact checking and US data residency for all AI processing.

---

<sub>Built by <b>Alejandro (Alex) Cortez</b> · Founder &amp; Chief Solutions Architect, <a href="https://syntengrovision.com">Syntengro Vision</a> · San Diego, CA</sub>
