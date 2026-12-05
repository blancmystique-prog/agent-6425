# agent-6425
Local-first privacy &amp; digital clarity audit pipeline (Law 25) powered by ultra-low-latency LLM inference.
# Agent 6425 — Local-First Digital Clarity & Compliance Pipeline

**Agent 6425** is a lightweight, local-first diagnostic and triage architecture built to help small organizations and non-profits audit peripheral digital clutter and strengthen data governance (Quebec Law 25 / privacy-by-design) without exposing raw sensitive files to the cloud.

## Why Groq?
Traditional compliance audits are slow and manual. Agent 6425 uses **Groq's ultra-low-latency inference** to perform real-time metadata classification, risk triage, and structured remediation mapping across local directory snapshots—delivering instant, interactive diagnostic feedback while keeping raw documents strictly on-premise.

## Architecture (`Audit -> Scan` Pipeline)

1. **Local Metadata Harvester (`Audit`)**
   - Scans local storage structures, file types, and access-sharing patterns without uploading raw file contents.
   - Redacts personally identifiable information (PII) locally before any inference step.
2. **High-Speed Inference Triage (`Scan` via Groq)**
   - Uses Groq API (`llama-3.3-70b-versatile` / fast tool-calling models) to categorize structural risks, detect orphaned sensitive archives, and generate actionable hygiene rules in milliseconds.
3. **Verifiable Cryptographic Trail**
   - Logs every diagnostic step into a local SQLite database (`audit.db`).
   - Generates a **SHA-256 cryptographic seal** for each diagnostic report to guarantee immutability and due diligence.

## Tech Stack
- **Language:** Python 3.11+
- **Inference:** Groq API (low-latency structured JSON classification)
- **Persistence & Integrity:** SQLite (`audit.db`) + `hashlib` (SHA-256)
- **Interface:** CLI / Streamlit local dashboard

## Quickstart

```bash
git clone [https://github.com/blancmystique-prog/agent-6425.git](https://github.com/blancmystique-prog/agent-6425.git)
cd agent-6425
pip install groq
export GROQ_API_KEY="your_api_key_here"
python audit_scan.py ./sample_workspace
