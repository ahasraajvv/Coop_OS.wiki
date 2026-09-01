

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
