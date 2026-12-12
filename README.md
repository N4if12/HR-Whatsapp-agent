# PulseHR — Automated WhatsApp HR Management Agent

An enterprise HR automation system built with **Laravel** and integrated with the **WhatsApp Cloud API** and **LLM APIs**. Designed specifically for multi-branch retail management, enabling branch managers to submit, track, and query HR operations directly via WhatsApp while keeping core administrative workflows structured and auditable.

---

## System Architecture & Workflow

1. **Manager-Only Access Control:** Strictly restricted to verified branch managers via phone number authentication and role-based database checks.
2. **Asynchronous Webhook Processing:** Incoming WhatsApp messages are ingested through secure webhooks and dispatched to **Laravel Queue Workers** to ensure zero-latency responses and high reliability under load.
3. **Database-First Integrity:** Every request, approval status, branch mapping, and audit log is persisted in a normalized relational database (`MySQL`), ensuring human HR staff maintain a clear, structured reference for final administrative actions.
4. **AI-Powered Intent Parsing:** Utilizes LLM APIs to extract structured parameters (employee ID, request type, branch code, dates) from natural Arabic/English messages before executing database queries.

---

## Database & Backend Highlights

* **Relational Data Modeling:** Structured tables for `branches`, `managers`, `employees`, `hr_requests`, and `webhook_logs` with strict foreign key constraints and indexing for fast lookups.
* **Idempotency & Deduplication:** Prevents duplicate request processing caused by WhatsApp webhook retries using unique message ID tracking.
* **Queue & Job Management:** Background processing for API calls and database transactions to prevent timeout bottlenecks.

---

## Tech Stack

* **Backend Framework:** PHP / Laravel
* **Database:** MySQL
* **Messaging & AI Integration:** Meta WhatsApp Cloud API, LLM APIs
* **Infrastructure:** Queue Workers, Cron Jobs, Webhook Security Verification

---

> **Note:** Source code is kept private due to proprietary business logic and production credentials. Architecture diagrams, database schema samples, or a live walkthrough are available upon request during technical interviews.
>
> ## System Architecture
![PulseHR Architecture](HR-Digram.drawio.png)
