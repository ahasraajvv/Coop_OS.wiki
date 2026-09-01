# 📚 CoopOS GitHub Wiki Documentation

This document contains the complete Markdown structure for your **GitHub Wiki**. You can create individual pages in your repository's Wiki tab by copying each section below.

---

# 🐔 CoopOS — Farm Management System

Welcome to the **CoopOS** documentation wiki!

**CoopOS** is a specialized backend system built for a **country chicken (desi/naatu breed)** poultry farming business. Unlike standard generic farming software or broiler templates, CoopOS is designed explicitly around the real-world operational and financial metrics of country chicken farming: batch-based intake, per-batch mortality pattern tracking, and granular profit/loss calculations.

---

## 🎯 Purpose & Philosophy

- **Real-World Application**: Built for an operational country chicken farm to digitize batch tracking, expense allocation, and sales metrics.
- **API-First Architecture**: Designed as a headless REST API (Django + DRF) to support mobile frontends, farm-worker interfaces, and analytics dashboards seamlessly.
- **Data Integrity First**: Computes dynamic financial metrics (profit/loss, mortality rate %) at query time rather than storing redundant calculated fields.

---

## 🏗️ Tech Stack

| Layer | Technology | Rationale |
|:---|:---|:---|
| **Backend** | Python / Django 6.x | Robust ORM, built-in admin, batteries-included security |
| **API Layer** | Django REST Framework (DRF) | Standardized JSON serialization, ViewSets, RESTful routing |
| **Database** | PostgreSQL (Prod) / SQLite (Dev) | Relational integrity for ForeignKeys & financial precision |
| **Localization** | API-Level English / Frontend Tamil | Clean API key contracts with localized UI translation layers |
| **AI Integration** | Google Gemini / OpenAI API | Plain-language batch financial summaries & anomaly feedback |

---

## 🗺️ Wiki Navigation

1. [[Business-Domain]] — Understand country chicken farming operations and batch metrics.
2. [[Database-Schema]] — Detailed table structures, field types, and relational rules.
3. [[API-Architecture]] — DRF serializers, viewsets, and endpoint structure.
4. [[Roadmap-&-Future-Scope]] — 15-day development plan, AI integration, and CI/CD setup.

---

