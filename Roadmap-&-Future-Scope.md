---

# 🚀 Project Roadmap & Future Enhancements

## 🗓️ 15-Day Build Plan

```mermaid
gantt
    title CoopOS Sprint Schedule
    dateFormat YYYY-MM-DD
    section Core Backend
    Models & Serializers           :done, 2026-09-01, 1d
    ViewSets & Router Setup        :active, 2026-09-02, 1d
    Custom ORM P&L Aggregations    :2026-09-03, 1d
    section Frontend & UI
    Layout & Tamil Localization    :2026-09-04, 1d
    API Fetching (GET & POST Forms):2026-09-05, 2d
    section AI Integration
    LLM API Architecture & Endpoint :2026-09-07, 2d
    Frontend Insights Integration   :2026-09-09, 1d
    section Testing & Deployment
    DRF APITestCase Suite           :2026-09-10, 2d
    PostgreSQL & Live Hosting       :2026-09-12, 3d
```

---

## 🤖 AI Summary Feature (Planned Stretch Goal)

An automated reporting pipeline that feeds batch statistical summaries into an LLM (Google Gemini / OpenAI) to generate plain-language actionable advice for farm operations:

```
[Batch Raw Stats] ---> [Django Aggregation View] ---> [Prompt Template] ---> [Gemini API] ---> [Tamil Insight Summary UI]
```

**Sample Output Generated**:
> *"Batch 3 has a 4% higher mortality rate than average due to initial week heat stress. Feed cost accounts for 68% of total expenses. Net profit margin is currently +22%."*

---

## 🛡️ Engineering & Quality Practices
- **Automated Testing**: `APITestCase` suite testing endpoint status codes, payload validation, and ORM calculation formulas.
- **CI/CD**: GitHub Actions pipeline triggering unit tests on every push.
- **Containerization**: Optional Docker setup for reproducible PostgreSQL + Django production deployment.
