# Design Notes: Beaver's Choice Multi-Agent System

Team: option 9 (Orchestrator + Inventory + Quote + Sales, then a Business advisor later).
Status: first draft of the tool list, 2026-12-04, including the Business advisor. Business rules (section 6) are still open.

---

## 1. Orchestrator

No tools of its own. It reads the request, calls the worker agents in order
(Inventory → Quote → Sales), passes the **request date** in every message, and writes the customer reply.

Why no tools: if the orchestrator could check stock or record sales itself, its job would overlap
with the workers' (RUBRIC 2.1 asks for clear, non-overlapping roles).

---

## 2. Inventory agent

Job: turn customer wording into catalog items, check stock, and restock when needed.

| Tool name | Purpose (one line) | Helper it wraps | Returns |
|---|---|---|---|
| `match_item_name` | Map customer wording ("A4 glossy paper") to the exact catalog name (`Glossy paper`), or say it isn't in the catalog | none (custom): searches the `paper_supplies` list | `dict`: matched name (or `None`), whether it's in the catalog, close alternatives |
| `check_stock_level` | Stock of one item on the request date | `get_stock_level` | `dict`: item name, stock as a plain `int` |
| `list_inventory` | Every item in stock on the request date | `get_all_inventory` | `dict` of item name → `int` |
| `get_delivery_estimate` | When a supplier restock of N units would arrive | `get_supplier_delivery_date` | `str` date `YYYY-MM-DD` |
| `place_restock_order` | Buy stock from the supplier and record it | `create_transaction` (`"stock_orders"`), `get_supplier_delivery_date` | `dict`: transaction id, units, cost, delivery date |

Notes:
- `match_item_name` is the only tool here with no required helper; its data comes from `paper_supplies`.
  It runs first, because every other tool needs the exact name.
- `check_stock_level` converts the one-row DataFrame to an `int`. The model can't use a DataFrame
  reliably, and smolagents tools should return simple types.
- An unknown name gives stock 0 rather than an error, so always match the name first.
- `place_restock_order`: `price` is the **total** cost (units × unit price), not the unit price.
- Open: the reorder rule needs `min_stock_level`, which no required helper reads (see section 5).

---

## 3. Quote agent

Job: price the order, apply a bulk discount, and use past quotes as a guide.

| Tool name | Purpose (one line) | Helper it wraps | Returns |
|---|---|---|---|
| `get_item_price` | Unit price of an exact catalog item | none (custom): `paper_supplies` / `inventory` table | `float` |
| `search_past_quotes` | Find similar past quotes to guide pricing and wording | `search_quote_history` | `list` of short `dict`s (amount, explanation) |
| `calculate_quote` | Line totals, bulk discount tier, and final total | none (custom): uses the discount rules in section 5 | `dict`: lines, discount %, subtotal, total |

Notes:
- `get_all_inventory` returns stock counts only, so prices need their own tool.
- `search_quote_history` joins terms with **AND**: pass 1–2 terms (for example `["cardstock"]`),
  not a long list, or you'll get nothing back. Trim each result to the fields the model needs.
- Doing the arithmetic in `calculate_quote` (Python) rather than letting the model add up prices
  keeps totals correct and repeatable.

---

## 4. Sales agent

Job: record the sale and report on the money.

| Tool name | Purpose (one line) | Helper it wraps | Returns |
|---|---|---|---|
| `record_sale` | Record one sold line item on the request date | `create_transaction` (`"sales"`), `get_stock_level` (to refuse if stock is short) | `dict`: transaction id, or a plain-English reason it wasn't recorded |
| `get_current_cash` | Cash balance on a date | `get_cash_balance` | `float` |
| `get_financial_summary` | Short version of the financial report | `generate_financial_report` | `dict`: cash, inventory value, total assets, top seller names |

Notes:
- `create_transaction` doesn't check stock, so `record_sale` checks it first. Otherwise stock goes negative.
- `price` for a sale is the line total **after** discount.
- `get_financial_summary` exists so `generate_financial_report` is used even if the advisor is never built.
  Convert numpy numbers to plain `float`/`int` and drop the long per-item list.
- `create_transaction` is used twice: `"stock_orders"` on the Inventory agent (money out, stock in)
  and `"sales"` here (money in, stock out). Same helper, different roles, so no overlap.

---

## 5. Business advisor (5th agent, stand-out, RUBRIC 5)

Job: study what happened (sales, restocks, cash) and recommend business changes.
Build it **only after** the first four agents pass the full test run.

| Tool name | Purpose (one line) | Helper it wraps | Returns |
|---|---|---|---|
| `get_financial_summary` | Cash, inventory value, total assets, top sellers on a date (the same tool the Sales agent has) | `generate_financial_report` | `dict` (short, plain numbers) |
| `get_sales_by_item` | Units sold, revenue and restock cost per item between two dates | none (custom): reads the `transactions` table | `list` of `dict`s, one per item |
| `find_low_stock_items` | Items whose stock is below their minimum level on a date | `get_all_inventory`, plus `min_stock_level` from the `inventory` table | `list` of `dict`s: item, stock, minimum |
| `get_cash_trend` | Cash balance on a few dates, to show whether cash is rising or falling | `get_cash_balance` | `dict` of date → `float` |

Notes:
- **Read-only.** It never records transactions. Restocking stays with Inventory and selling with Sales,
  so the roles don't overlap (RUBRIC 2.1). It advises; the other agents act.
- **Internal only.** Its advice goes into the run output (for example printed or saved after the test run),
  **never** into a customer reply (RUBRIC 4.1).
- **When it runs:** once at the end of `run_test_scenarios()`, over the whole date range. Simple, and it
  doesn't slow down every request. (Alternative: every N requests, if you want advice to change behavior mid-run.)
- **Who calls it:** either the orchestrator as a 4th managed agent, or `run_test_scenarios()` directly at the end.
  Calling it directly is simpler and keeps it out of the customer path. Decide when you build it.
- Sharing `get_financial_summary` with the Sales agent is fine: it's read-only, and the Sales copy is what
  guarantees RUBRIC 2.2 if the advisor is never built.
- Example advice it could give: "Glossy paper sold out twice; raise its minimum stock",
  "Cardstock is requested often but discounts make it unprofitable", "Restock spending is outpacing sales."

---

## 6. Business rules (still to decide)

- [ ] Discount tiers: for example by quantity or order total. What thresholds and percentages?
- [ ] Markup: selling price and cost both use `unit_price`, so any discount sells below cost unless you add a markup.
- [ ] Reorder rule: when does the Inventory agent restock, and how many units? Where will `min_stock_level` come from?
- [ ] Deadline: what happens when the delivery date falls after the customer's deadline?
- [ ] Catalog items with no stock (for example "Standard copy paper"): refuse with a reason, or let the
      Inventory agent buy them in and quote with a delivery date?

---

## 7. Helper check (RUBRIC 2.2)

| Required helper | Used in (first four agents) | Also used by the Business advisor |
|---|---|---|
| `create_transaction` | `place_restock_order` (Inventory), `record_sale` (Sales) | no (read-only) |
| `get_all_inventory` | `list_inventory` (Inventory) | `find_low_stock_items` |
| `get_stock_level` | `check_stock_level` (Inventory), `record_sale` (Sales) | no |
| `get_supplier_delivery_date` | `get_delivery_estimate`, `place_restock_order` (Inventory) | no |
| `get_cash_balance` | `get_current_cash` (Sales) | `get_cash_trend` |
| `generate_financial_report` | `get_financial_summary` (Sales) | `get_financial_summary` |
| `search_quote_history` | `search_past_quotes` (Quote) | no |

All seven are covered by the first four agents alone, so RUBRIC 2.2 doesn't depend on the advisor. This is on paper only: RUBRIC 2.2 is met once the code uses them.

---

## 8. Data flow: what each diagram arrow carries (RUBRIC 1.1, 1.2)

The request date goes on **every** arrow. Workers never see the customer's message, only the task text.

| Arrow | Data passed |
|---|---|
| Orchestrator → Inventory | items (customer wording), quantities, request_date |
| Inventory → Orchestrator | exact names, stock per item, restock + delivery date, unavailable items and why |
| Orchestrator → Quote | exact names, quantities, request_date |
| Quote → Orchestrator | line prices, discount %, total, reason for the discount |
| Orchestrator → Sales | exact names, quantities, final line totals, request_date |
| Sales → Orchestrator | recorded yes/no + reason, new cash balance (internal) |
| Agent ↔ tool | arguments in → simple value out (e.g. item_name, date → int) |
| Test loop → Business advisor | date range of the run (once, at the end) |
| Business advisor → output | recommendations (internal, never in customer replies) |
