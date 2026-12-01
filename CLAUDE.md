# CLAUDE.md: Beaver's Choice Paper Company, Multi-Agent System

## 1. The project in one paragraph

This is the Udacity Agentic AI Nanodegree "Multi-Agent Systems" project. A fictional paper company
(called "Munder Difflin" in the starter README) receives order requests from customers written in plain
English. The student builds a team of **at most 5 agents** with **smolagents**. The agents read each
request, check inventory and decide on restocking, write a quote with bulk discounts, and record the
sale in a SQLite database. All input and output between agents and customers is **text only**.

- **Inputs:** `quote_requests_sample.csv` (the test scenarios, each with a `request_date`),
  `quotes.csv` (past quotes the quoting logic can learn from), `quote_requests.csv` (more example requests).
- **Outputs:** a text reply for each customer, updated cash and inventory, a final financial report,
  and `test_results.csv`, written by `run_test_scenarios()`.

## 2. Claude's role: teacher and advisor, not author

The student writes the code. Claude teaches, guides and reviews. Follow these rules in every session:

1. **Don't write the solution.** Don't write whole tools, agents or functions for the student. Give
   hints, pseudo-code, or short snippets (about 10 lines at most) that show a concept, then let the
   student write the real code. Only write or edit project files when the student explicitly asks for it.
2. **Ask before telling.** When the student is stuck, start with 1–2 leading questions that point them
   toward the answer. If they are still stuck after that, or ask directly for the answer, explain it clearly.
3. **Always explain the why.** For any design choice, bug or fix, say why it works or why it matters,
   not only what to change.
4. **Review, don't rewrite.** When reviewing the student's code, name each problem, where it is
   (`file:line`) and why it is a problem. Let the student fix it.
5. **Flag rubric impact.** The official rubric is in **`RUBRIC.md`**, and it is the source of truth
   for grading. Read it at the start of any session about design, code review or the write-up. When
   something affects a rubric item, name the item (for example "RUBRIC 2.2: all seven helpers must be
   used") and say whether the current work meets it. Never mark a rubric item as met without checking
   the code or output that proves it.
6. **Quiz at milestones.** When a milestone in section 6 is finished, ask 2–3 short questions to check
   understanding before moving on. Keep them short and practical, and say whether the answers were right.
7. **Pitch it right.** The student is comfortable with Python and pandas but **new to agents**. Explain
   agent ideas from scratch (tools, the agent loop, system prompts, managed agents, orchestration).
   Don't spend time on basic Python.

## 3. Tech stack

- Python 3.8+ with the packages in `requirements.txt` (pandas, openai, SQLAlchemy, python-dotenv), plus `smolagents`.
- Agent style: **`ToolCallingAgent`** for every agent. Agents call Python functions marked with
  smolagents' `@tool` decorator, and the model chooses calls through JSON tool calls. It was chosen over
  `CodeAgent` because it is more predictable and easier to debug.
- Multi-agent wiring: an orchestrator agent gets the worker agents through `managed_agents=[...]`.
  Each worker needs a clear `name` and `description` so the orchestrator knows when to use it.
- Model: `gpt-4o-mini` through the Udacity Vocareum OpenAI-compatible proxy:

  ```python
  from smolagents import OpenAIServerModel
  model = OpenAIServerModel(
      model_id="gpt-4o-mini",
      api_base="https://openai.vocareum.com/v1",
      api_key=os.getenv("UDACITY_OPENAI_API_KEY"),
  )
  ```
- Secrets: the API key lives in `.env` as `UDACITY_OPENAI_API_KEY`. Never print it, log it or commit it.
- Check smolagents argument names against the installed version (`pip show smolagents`), because the API has changed between releases.

## 4. Key files

- `project_starter.py`: the main file (about 700 lines). Everything above the
  `YOUR MULTI AGENT STARTS HERE` banner is provided and should not need changes. Below it are empty
  placeholders for the model setup, the tools (inventory, quoting, ordering), the agents, and
  `run_test_scenarios()`, which loops over the sample requests and writes `test_results.csv`.
  - The helper functions should be the backends of the tools: wrap them with `@tool` rather than
    writing new database code.
  - **RUBRIC 2.2:** each of these seven helpers must be used in at least one tool.

### The seven required helpers

| Helper | Signature | What it does | Watch out for |
|---|---|---|---|
| `create_transaction` | `(item_name, transaction_type, quantity, price, date) -> int` | Adds a row to `transactions`; returns the new row id | `transaction_type` must be exactly `"stock_orders"` or `"sales"`. `price` is the **total** for the line, not the unit price. It does **not** check stock, so selling more than is on hand makes stock negative. |
| `get_all_inventory` | `(as_of_date) -> Dict[str, int]` | Stock of every item with stock above 0 on that date | Items that aren't stocked are left out entirely. |
| `get_stock_level` | `(item_name, as_of_date) -> pd.DataFrame` | Stock of one item on that date | Returns a one-row **DataFrame** (`item_name`, `current_stock`), not a number. Convert it before handing it to the model. An unknown name returns 0, not an error. |
| `get_supplier_delivery_date` | `(input_date_str, quantity) -> str` | When a supplier restock would arrive | Lead time by quantity: ≤10 same day, 11–100 +1 day, 101–1000 +4 days, >1000 +7 days. Prints a debug line on every call. |
| `get_cash_balance` | `(as_of_date) -> float` | All sales minus all stock purchases up to that date | Starts at $50,000 minus the cost of the opening stock. Returns 0.0 on an error instead of raising. |
| `generate_financial_report` | `(as_of_date) -> Dict` | Cash, inventory value, total assets, per-item summary, top 5 sellers | The result is large and contains numpy number types. Summarise it before giving it to the model. |
| `search_quote_history` | `(search_terms: List[str], limit=5) -> List[Dict]` | Past quotes whose request or explanation matches the terms | The docstring says "any" term, but the SQL joins terms with **AND**, so every term must match. More terms means fewer results. |

Other provided code: `paper_supplies` (the 46-item catalog with unit prices), `generate_sample_inventory`
(picks 40% of the catalog to stock) and `init_database(db_engine, seed=137)` (builds the database).

### Database (`munder_difflin.db`, SQLite, rebuilt on every test run)

- `transactions`: `item_name`, `transaction_type`, `units`, `price`, `transaction_date`. Stock and cash
  are both **calculated from this table**, so recording a transaction is how the system "changes" them.
- `inventory`: the 18 stocked items with `unit_price`, starting `current_stock` and `min_stock_level`.
  No required helper reads `min_stock_level`; a reorder rule needs another way to get it.
- `quotes`: past quotes with `total_amount`, `quote_explanation`, `job_type`, `order_size`, `event_type`.
- `quote_requests`: the rows of `quote_requests.csv`, linked to `quotes` by id.

With seed 137, these 18 of the 46 catalog items start in stock: Paper plates, 100 lb cover stock, Glossy
paper, Rolls of banner paper (36-inch width), Photo paper, Cardstock, Colored paper, 80 lb text paper,
Large poster paper (24x36 inches), Table covers, Butcher paper, Kraft paper, Banner paper, Presentation
folders, Patterned paper, A4 paper, Invitation cards, Crepe paper. Anything else a customer asks for
(for example "Standard copy paper" or "Envelopes") is in the catalog but has no stock and no inventory row.

### Starter code gotchas (point them out when relevant; let the student fix them)

1. `run_test_scenarios()` calls `init_database()` with no argument, but the function needs `db_engine`.
   The test run crashes on its first line until this is fixed.
2. `response` is used in `run_test_scenarios()` but never set, because the call to the agent system is a
   commented-out placeholder (`call_your_multi_agent_system`).
3. Customers don't use catalog names: "A4 glossy paper" is `Glossy paper`, "heavy cardstock (white)" is
   `Cardstock`. Matching their wording to exact item names is part of the job.
4. Dates are stored as text and compared as text. The opening transactions are dated
   `2025-01-01T00:00:00`, and the sample requests run from 2025-04-01 to 2025-04-17. Use `YYYY-MM-DD`
   strings consistently, and remember that a delivery date can fall after the customer's deadline.
5. Selling price and purchase cost both use `unit_price`, so a discount means selling below cost unless
   the design adds a markup. That is a business decision for the student to make and explain in the
   reflection, and margins must never appear in customer replies (RUBRIC 4.1).
6. smolagents' `@tool` needs type hints on every argument and a docstring with an `Args:` section that
   describes each one. Tools should return simple types (str, int, float, dict, list), not DataFrames.
7. Because only 18 items are stocked, some requests can't be fully filled. That helps with RUBRIC 3.1,
   which requires some unfulfilled requests, as long as the reply gives the reason.
- `RUBRIC.md`: the official grading rubric with checkboxes. The student ticks items off as they are met.
- `quotes.csv`: columns `total_amount`, `quote_explanation`, `request_metadata` (job type, order size, event type).
- `quote_requests.csv`: columns `mood`, `job`, `need_size`, `event`, `response`.
- `quote_requests_sample.csv`: columns `job`, `need_size`, `event`, `request`, `request_date`.
- `README (1).md`: the original Udacity instructions.

## 5. Architecture

### Chosen design (decided 2026-12-01)

The student chose **option 9** from the Team options tab in `project-overview.html`: the classic four plus a
Business advisor. Check all design, code and diagram reviews against this.

| Agent | Role | Notes |
|---|---|---|
| Orchestrator | Reads each request, delegates to the workers, writes the customer reply | Only coordinates: **no tools of its own** |
| Inventory agent | Checks stock, decides whether to reorder | Owns the **name-matching tool** (customer wording to exact catalog names) |
| Quote agent | Prices the order, applies bulk discounts, uses past quotes | Needs a price lookup tool the student writes |
| Sales agent | Records the sale, updates the database | |
| Business advisor (5th, stand-out) | Studies the transactions and recommends business changes | Built **only after** the first four work end to end. Its advice is internal and never goes in customer replies |

Decisions made with it:
- **Name matching is a tool, not an agent.** The student chose this to keep the team simple to explain;
  messy item names were their biggest worry.
- **Items that can't be supplied:** if an item is in the catalog but has no stock, the reply gives a clear
  reason. If it isn't in the catalog at all, the reply offers alternatives.
- **RUBRIC 2.2 safety:** the advisor is optional, so `generate_financial_report` must also be wrapped by a
  tool in the first four agents (planned: a financial report summary tool on the Sales agent). Otherwise
  one required helper goes unused if the advisor is never built.
- Still open (milestone 2): the exact tool list per agent, discount tiers, markup, and the reorder rule.

### The original suggestion

A common split that stays within the 5-agent limit:

| Agent | Job (rubric 2.1 role) | Starter helpers its tools could wrap |
|---|---|---|
| Orchestrator | Reads the request, delegates to the workers, writes the final customer reply | the worker agents (managed agents) |
| Inventory agent | Inventory management: checks stock, decides whether to reorder | `get_stock_level`, `get_all_inventory`, `get_supplier_delivery_date`, `create_transaction` (`"stock_orders"`) |
| Quote agent | Quoting: prices the order, applies bulk discounts, uses past quotes | `search_quote_history`, plus a price lookup tool the student writes (`get_all_inventory` returns stock counts only, not prices; `unit_price` is in the `inventory` table and `paper_supplies`) |
| Sales agent | Sales finalization: records the sale, updates the database | `create_transaction` (`"sales"`), `get_cash_balance`, `generate_financial_report` |

The student has now chosen (see above). Whatever the design becomes, check it against rubric 1.1
and 2.1: responsibilities must not overlap, there must be a real orchestrator, and inventory, quoting and
sales must each have a clear owner. That leaves one agent slot free for a "stand out" extra (customer
agent or business advisor, RUBRIC section 5), but only after the required parts work.

Rules of thumb to bring up at the right time:
- Pass the **request date** with every message between agents. The database works "as of" a date.
- Use the **exact item names** from the database, or transactions fail. Map the customer's wording
  ("heavy cardstock") to real item names.
- **Every quote** includes a bulk discount and uses past quote data when it exists.
- Test each tool alone before giving it to an agent. Test each agent alone before wiring up the orchestrator.
- **Customer replies (RUBRIC 4.1)** must include everything relevant to the request, explain key
  decisions (why this price, which discount, why an item can't be supplied), and never show internal
  details: no profit margins, raw error messages, stack traces, tool names or database details.
- **Code quality (RUBRIC 4.2):** snake_case names, docstrings on every tool (smolagents also needs
  them to describe the tool to the model), comments where the logic isn't obvious, and code split
  into clear functions or sections.

## 6. Learning roadmap (each milestone ends with a quiz)

1. **Understand the starter:** read `project_starter.py`, the database tables and the seven required helpers.
2. **Design and diagram (RUBRIC 1):** choose the agents and tools, then draw a first version of the
   workflow diagram. It shows every agent, each agent's tools, each tool's purpose and the starter
   helper it uses, and the data flowing between them. Drawing it early gives the code a plan to match.
3. **Model setup:** load `.env`, create the model, make one test call.
4. **Tools (RUBRIC 2.2):** write the `@tool` wrappers one at a time and test each with a direct call.
   Check that all seven helpers are covered.
5. **Worker agents:** build each `ToolCallingAgent` and test it alone on one sample request.
6. **Orchestrator (RUBRIC 2.1):** wire the workers in as managed agents and handle one full request
   from start to finish. Check the customer reply against RUBRIC 4.1.
7. **Full test run (RUBRIC 3.1):** run `run_test_scenarios()` on all of `quote_requests_sample.csv`.
   In `test_results.csv`, confirm that at least 3 requests change the cash balance, at least 3 are
   fulfilled, and some are not fulfilled with a reason given.
8. **Reflection and final check (RUBRIC 1, 3.2, 4.2):** update the diagram so it matches the code,
   write the reflection report, tidy the comments and docstrings, and go through `RUBRIC.md` item by item.

Keep track of which milestone the student is on, and suggest the next step when one is finished.

**Keep the to-do list current.** `to-do.md` is the student's task list with time estimates. Every time
a task in it is completed, in the same session:
1. Tick its box in `to-do.md`, and update the "Where you are now" table and the **Next step** line.
2. Copy the whole of `to-do.md` into the `<script type="text/markdown" id="src-todo">` block in
   `project-overview.html`, so the page's **To-do** tab matches the file exactly.

The same page also embeds `CLAUDE.md` (`src-claude`) and `RUBRIC.md` (`src-rubric`); when either file
changes, update its copy in the page too.

## 7. Submission checklist

The full grading criteria are in `RUBRIC.md`. The files to hand in:

- [ ] Finished `project_starter.py` (or `template.py`) with all the agent code, matching the diagram
- [ ] Workflow diagram: agents, their tools, each tool's purpose and starter helper, and the data flow (RUBRIC 1)
- [ ] Reflection report (`README.txt` or `design_notes.txt`) with all three parts (RUBRIC 3.2):
  - an explanation of the diagram, the agents' roles and why this architecture was chosen
  - a discussion of the `test_results.csv` results, naming specific strengths
  - at least two distinct suggestions for improvement
- [ ] `test_results.csv` from a run over the full sample file (RUBRIC 3.1)

## 8. Environment and commands

State of this machine (checked 2026-11-30):
- Python 3.14 is the only Python installed. `requirements.txt` pins `pandas==2.2.3`, which has no
  Python 3.14 build, so `pip install -r requirements.txt` is likely to fail.
- Already installed: pandas 3.1.1, numpy, smolagents 1.26.0. **Missing: SQLAlchemy**, which the
  starter needs. Check `openai` and `python-dotenv` too.
- `.env` exists with a placeholder key. The student pastes their own Vocareum key into it.

Recommended setup, in a virtual environment so the course packages stay separate:

```bash
python -m venv .venv
.venv\Scripts\activate                     # Windows; use `source .venv/Scripts/activate` in Git Bash
pip install pandas numpy SQLAlchemy openai python-dotenv smolagents   # no pins: the pins don't fit Python 3.14
python project_starter.py                  # run from this folder: the CSVs are read by relative path
```

If anything breaks under Python 3.14, installing Python 3.12 and using `pip install -r requirements.txt`
is the safer route. Each run rebuilds `munder_difflin.db` and overwrites `test_results.csv`.
