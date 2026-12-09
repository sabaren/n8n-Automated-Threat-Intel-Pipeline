# Automated OSINT & Threat Intelligence Briefing Pipeline

**Status:** Active  
**Host:** Raspberry Pi 5 (Self-Hosted Docker Stack)  
**Stack:** n8n · RSS/Atom Feeds (The Hacker News, BleepingComputer, Vendor Security Advisories) · Local LLM / Structured Prompting · Cron Scheduling · Webhook / Email Delivery

---

## 1. The Problem

Staying current on emerging vulnerabilities, active exploit campaigns, and phishing trends normally requires manually checking multiple security feeds every morning—creating alert fatigue and eating into operational time:

* Raw RSS feeds contain high-volume noise, duplicate vendor announcements, and marketing posts mixed in with critical zero-day disclosures.
* Traditional SOC and security awareness workflows need concise, severity-ranked takeaways that translate directly into actionable defensive checks or timely phishing simulation pretexts.

The goal was to automate daily OSINT ingestion, deduplication, AI summarization, and severity scoring so high-priority advisories surface automatically in a single morning digest.

---

## 2. Architecture & Security Controls

* **Scheduled Feed Ingestion:** Configured self-hosted **n8n** workflows running on a Raspberry Pi 5 to poll curated cybersecurity RSS feeds (including The Hacker News and BleepingComputer) on a fixed daily schedule.
* **Deduplication & Filtering:** Normalized incoming article metadata (URLs, timestamps, and titles) within n8n transformation nodes to strip duplicate cross-posts and filter out non-actionable noise before LLM processing.
* **AI Summarization & Severity Triage:** Passed sanitized article text through structured LLM prompts to extract three standardized outputs per item: a plain-English technical summary, affected platforms/technologies, and a baseline severity/relevance score.
* **Actionable Delivery & Isolation:** Formatted the triaged output into a structured daily briefing delivered privately without exposing the n8n instance or webhook endpoints to the public internet (restricted behind local network segmentation and Tailscale).

---

## 3. Hurdles & Takeaway

* **Technical Hurdle Resolved:** Unstructured RSS descriptions caused inconsistent LLM formatting and occasional token bloat when full HTML payloads were passed directly into the summarization node. Adding a pre-processing step in n8n to strip HTML tags, enforce character limits, and require strict JSON schema output stabilized the pipeline and eliminated malformed digest entries.
* **Production Takeaway:** Lightweight SOAR-style automation does not require an enterprise budget. Pairing deterministic workflow orchestration (n8n) with structured AI triage turns noisy open-source threat feeds into a reliable daily briefing that supports both vulnerability prioritization and timely security awareness campaigns.
