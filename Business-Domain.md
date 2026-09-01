# Page 2: Business Domain (`Business-Domain.md`)

# 🌾 Business Domain & Operational Logic

## 1. Why Country Chicken Farming is Different

Generic poultry management tools are typically built for **broiler farming**, which operates on very short 40-day cycles with fixed feed schedules and standardized pricing. 

Country chicken (*Desi/Naatu*) farming operates under fundamentally different business parameters:

- **Extended Growth Cycles**: Birds are reared over several months, making cumulative expense tracking crucial.
- **Gender-Differentiated Market Pricing**: Hens and roosters are priced differently per kg/head in local markets.
- **Batch Isolation**: Birds arrive in distinct age groups ("batches"). Profit, feed consumption, and mortality **must** be isolated per batch to calculate true ROI.

---

## 2. Financial & Operational Principles

CoopOS enforces strict operational logic:

### A. Batch Isolation vs. Farm Infrastructure
Costs are split into two categories:
1. **Batch Expenses (`BatchExpense`)**: Direct input costs tied to a specific batch (e.g., chick acquisition, specialized feed, vaccinations).
2. **Infrastructure Expenses (`InfraExpense`)**: Overhead costs for the overall farm (e.g., shed repairs, fencing, solar lighting, equipment maintenance).
   > *Rule*: Infrastructure costs are deliberately excluded from single-batch P&L calculations to prevent distorting a batch's direct profitability.

### B. Derived vs. Stored Values
To prevent data inconsistency:
- **Total Birds Sold** is computed dynamically (`no_of_hens + no_of_roosters`).
- **Batch Profitability** is calculated on demand: `Sum(Sale.amount) - (Batch.buying_price + Sum(BatchExpense.amount))`.
- **Mortality Rate** is derived as: `(Sum(MortalityRate.no_of_deaths) / Batch.no_of_chicks) * 100`.

---
