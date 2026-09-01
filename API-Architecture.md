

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
