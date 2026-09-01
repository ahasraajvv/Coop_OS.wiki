

# 🗄️ Database Schema & Relational Design

All core data models reside in the `farm` app. `Batch` serves as the master entity for operational tracking.

---

## 📊 Entity-Relationship Diagram

```mermaid
erDiagram
    BATCH ||--o{ BATCH_EXPENSE : incurs
    BATCH ||--o{ MORTALITY_RATE : experiences
    BATCH ||--o{ BATCH_SALE : yields
    CUSTOMER_DETAIL ||--o{ BATCH_SALE : purchases
    INFRA_EXPENSE {
        date Date
        expense_type String
        amount Decimal
    }

    BATCH {
        int batch_no PK
        date Date
        decimal buying_price
        int no_of_chicks
    }

    BATCH_EXPENSE {
        int id PK
        int batch_id FK
        date Date
        string expense_type
        decimal amount
    }

    MORTALITY_RATE {
        int id PK
        int batch_id FK
        datetime Date
        int no_of_deaths
        string reason_of_death
    }

    BATCH_SALE {
        int id PK
        int batch_id FK
        int customer_id FK
        date Date
        int no_of_hens
        int no_of_roosters
        decimal amount
    }

    CUSTOMER_DETAIL {
        int customer_id PK
        string customer_name
        string contact_number
        string email
        string address
    }
```

---

## 📋 Table Specifications

### 1. `Batch` (Master Table)
Tracks a single intake of chicks.
- `batch_no` (`IntegerField`, `primary_key=True`): Simple integer ID for easy input by farm operators (e.g., `1`, `2`, `3`).
- `date` (`DateField`): Intake date.
- `buying_price` (`DecimalField`, `max_digits=10`, `decimal_places=2`): Acquisition cost of the chicks.
- `no_of_chicks` (`IntegerField`): Initial bird count.

### 2. `BatchExpense`
Direct operational expenses allocated to a specific batch.
- `batch` (`ForeignKey(Batch, on_delete=CASCADE)`): Linked batch.
- `date` (`DateField`): Transaction date.
- `expense_type` (`CharField`, `max_length=100`): Category (Feed, Medicine, Labor, Transport).
- `amount` (`DecimalField`): Monetary cost.

### 3. `BatchSale`
Revenue entries from selling birds from a batch.
- `batch` (`ForeignKey(Batch, on_delete=CASCADE)`): Source batch.
- `customer` (`ForeignKey(CustomerDetail, on_delete=CASCADE, null=True, blank=True)`): Buyer reference.
- `date` (`DateField`): Date of transaction.
- `no_of_hens` (`IntegerField`): Count of hens sold.
- `no_of_roosters` (`IntegerField`): Count of roosters sold.
- `amount` (`DecimalField`): Total money received.

### 4. `MortalityRate`
Individual log of death events for health pattern analysis.
- `batch` (`ForeignKey(Batch, on_delete=CASCADE)`): Affected batch.
- `date` (`DateTimeField`): Precise timestamp of occurrence.
- `no_of_deaths` (`IntegerField`): Number of birds lost.
- `reason_of_death` (`CharField`, `max_length=100`): Cause/symptoms (e.g., Ranikhet, Heat stress, Unknown).

### 5. `InfraExpense`
Farm-wide structural costs (uncoupled from specific batches).
- `date` (`DateField`): Date spent.
- `expense_type` (`CharField`): Maintenance, Fencing, Shed Repair.
- `amount` (`DecimalField`): Cost.

### 6. `CustomerDetail`
Directory of buyers (traders, consumers, restaurants).
- `customer_id` (`IntegerField`, `primary_key=True`): Customer ID.
- `customer_name` (`CharField`): Full name/business name.
- `contact_number` (`CharField`): Phone contact.
- `email` (`EmailField`): Email address.
- `address` (`TextField`): Physical address.

---
---

# Page 4: API Architecture (`API-Architecture.md`)

# 🔌 API Architecture & DRF Layer

CoopOS is exposed via Django REST Framework (DRF) endpoints using **ModelSerializers**, **ModelViewSets**, and DRF's **DefaultRouter**.

---

## 🛠️ Serialization Design

Serializers act as the bidirectional translator between JSON requests/responses and Django Model instances.

- **Primary Key Relationships**: FK fields serialize as integer IDs to ensure lightweight payloads and straightforward POST requests from mobile clients.
- **Financial Format**: Decimal fields are serialized as standard fixed-precision strings (`"500.00"`) to avoid floating-point representation bugs in client apps.

---

## 🚦 Endpoints Summary

| Endpoint | HTTP Methods | Description |
|:---|:---|:---|
| `/api/batches/` | `GET`, `POST` | List all batches / Create new batch |
| `/api/batches/{id}/` | `GET`, `PUT`, `DELETE` | Retrieve, update, or remove a batch |
| `/api/batch-expenses/` | `GET`, `POST` | Log and list batch expenses |
| `/api/batch-sales/` | `GET`, `POST` | Record sales records |
| `/api/mortality/` | `GET`, `POST` | Record death instances |
| `/api/infra-expenses/` | `GET`, `POST` | Record farm infrastructure costs |
| `/api/customers/` | `GET`, `POST` | Manage customer directory |

---
---

# Page 5: Roadmap & Future Scope (`Roadmap-&-Future-Scope.md`)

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
