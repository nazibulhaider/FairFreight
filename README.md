# FairFreight — Team Zero Demurrage

**AI-Powered Transparent Freight Bidding & Customs Pre-Check for Bangladeshi SMEs**

- **Competition:** Aethermind 2026 — The National Innovation Challenge (BRAC University Computer Club)
- **Category:** 2.5 — Industry & Enterprise Automation
- **UN SDG Alignment:** SDG 9, Target 9.3 *(Value-Chain & Market Integration for Small-Scale Enterprises)*
- **License:** MIT License

---

## Round 1 Public Submission Links

- **Live Static Frontend Prototype:** `https://fairfreight.vercel.app/`
- **Pitch Deck (PDF):** `https://drive.google.com/file/d/1_6q3tHbozmZuG4QKLGMalIWOhpt7_cOv`
- **3-Minute Video Pitch:** `https://youtu.be/uDhiOQhG2uA`

---

## Overview

Bangladeshi B2B SMEs face opaque WhatsApp freight quotes, hidden surcharges (BAF, GRI, local terminal fees), and costly port demurrage triggered by preventable Commercial Invoice, Packing List, and HS Code mismatches.

**FairFreight** is a B2B freight forwarding and customs pre-check platform designed to bring price transparency and compliance automation to Bangladesh's key trade corridors:

1. **AI-Assisted Document & HS Code Pre-Check (IDP + RAG/LLM):** Cross-verifies Commercial Invoices, Packing Lists, and Bills of Lading against a Bangladesh NBR tariff index (FAISS) to flag mismatches before port arrival, keeping final sign-off with licensed C&F agents.
2. **Explainable Fair-Rate & Delay-Risk Engine (XGBoost + SHAP):** Benchmarks standardized all-in corridor rates and estimates carrier/route delay risk (`ATA - booking ETA`) with SHAP explanations.
3. **Standardized Reverse-Bidding & Virtual LCL Pooling:** Enables verified forwarders and C&F agents to compete via itemized FCL, LCL, and Air quotes (anonymized pre-booking to prevent bypass), while batching compatible SME LCL cargo for licensed NVOCC partners issuing separate HBLs.

---

## Round 1 Compliance Notice (Sections 3.2 & 5.3)

This repository was created on or after **November 25, 2026**, and currently contains **only** the static Round 1 frontend mockup and project documentation. In strict compliance with Aethermind 2026 rules, **zero functional backend logic, database schemas, API integrations, or AI/ML code** have been written or committed prior to the Round 3 build window (**December 11, 2026 at 12:00 PM**).

All interactive states currently shown in the deployed prototype use client-side simulated/mock data solely to demonstrate the core user flows.

---

## Planned 10-Day Build Architecture (Dec 11 – Dec 20)

- **Frontend:** React / Next.js + Tailwind CSS (deployed on Vercel)
- **Backend & Database:** FastAPI + PostgreSQL (Supabase) for authentication, standardized RFQs, and itemized reverse-bidding
- **AI / ML Microservice:** PaddleOCR + local FAISS NBR HS index (~300 core HS codes) + compact LLM reasoning + XGBoost/SHAP rate & delay models calibrated on anonymized/synthetic Bangladesh corridor data (top 5 corridors) + virtual LCL matcher

---

## AI & Third-Party Tool Disclosure (Section 7.2 Compliance)

In accordance with Section 7.2 of the Aethermind 2026 Official Rulebook, the following AI tools, frameworks, and third-party libraries were used during Round 1 preparation:

| Tool / Library           | Category                  | Usage                                                                                             |
| :----------------------- | :------------------------ | :------------------------------------------------------------------------------------------------ |
| **Google Gemini (Neon)** | AI Assistant              | Ideation, business model stress-testing, and generating the Round 1 pitch deck PDF content/layout |
| **Google Antigravity**   | AI Development Tool       | Generating/refining the Round 1 pitch deck PDF and building the static HTML frontend prototype    |
| **Claude (Anthropic)**   | AI Coding Assistant       | Assisting with writing, structuring, and styling the static HTML frontend prototype               |
| **Tailwind CSS**         | Open-Source CSS Framework | Utility styling for the static frontend prototype and pitch deck layout                           |
| **Google Fonts**         | Web Font Library          | Typography (`Inter`, `Space Grotesk`, `JetBrains Mono`)                                           |
| **Vercel**               | Hosting Platform          | Deploying the static Round 1 frontend mockup                                                      |

*(Note: This section will be updated during Round 3 to list all backend packages, OCR/ML libraries, and external APIs added during the Dec 11–20 build phase.)*

---

## Team Zero Demurrage (BRAC University)

| Member                           | Role                           | Department      |
| :------------------------------- | :----------------------------- | :-------------- |
| **Nazibul Haider** *(Team Lead)* | Product & Logistics Domain     | CSE / CS (STEM) |
| **Sadman Sabab Riyan**           | Full-Stack & UI/UX Engineering | CSE / CS (STEM) |
| **Mahathir Mohammad Moon**       | AI/ML & IDP Pipeline           | CSE / CS (STEM) |

---

## License

This project is open-source and licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.
