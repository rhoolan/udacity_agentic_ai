# To-Do: Beaver's Choice Multi-Agent Project

Status as of 2026-12-04. Tick each box as you finish it. Rubric items are in brackets, e.g. **[2.2]**.
Time estimates assume you're new to agents. Debugging the LLM usually takes longer than writing the code.

**Total estimate: about 19–29 hours** (about 15–23 for the required work, plus 4–6 for the Business advisor).

---

## Where you are now

| Done | Item |
|---|---|
| ✅ | Environment: venv at `~/.venvs/beaver` with pandas, SQLAlchemy, openai, python-dotenv, smolagents |
| ✅ | Milestone 1: starter code read, the database was built once (`munder_difflin.db` exists) |
| ✅ | Architecture chosen (option 9): Orchestrator + Inventory + Quote + Sales, then Business advisor (5th agent). Recorded in CLAUDE.md §5 |
| ✅ | Milestone 2 (part): tools for all 5 agents (incl. Business advisor), the 7-helper check, and the arrow labels for the diagram, in `design_notes.md` |
| ✅ | Milestone 2 quiz: 9 questions answered (see session notes) |
| ⏳ | Milestone 2: business rules and the workflow diagram still to do |
| ⬜ | Everything below the `YOUR MULTI AGENT STARTS HERE` banner is still empty |

**Progress: about 13% of the project.** Setup, the starter code, the team and the tool design are done;
no code has been written yet, and coding is most of the remaining work.

### Last session (2026-12-01)

- Set up the Python environment and installed every package the project needs.
- Read the starter code (milestone 1).
- Compared 10 possible agent teams and chose option 9, recorded in CLAUDE.md §5.
- Made this to-do list and added it as a tab on `project-overview.html`.

### Session 2026-12-04

- Wrote the tool list for Inventory, Quote and Sales in `design_notes.md`, with the 7-helper check (all covered on paper).
- Added the Business advisor's tools (`design_notes.md` §5): read-only, advice is internal, runs once at the end of the test run.
- Added the data passed along each diagram arrow (`design_notes.md` §8). The request date goes on every arrow.
- Checked how the Flow kit saves: browser storage, plus "Link file…" to save to `agent-workflow.json` so nothing is lost on shutdown.
- Milestone 2 quiz (9 questions). Solid: role separation, which events change cash, why `record_sale` checks stock.
  Learned: an unknown item name gives stock 0 silently; a missing date makes the model guess one; the orchestrator
  sees only each worker's `name`/`description` and final answer, so every task message must carry the date and all details;
  what must never appear in a customer reply (RUBRIC 4.1).

**Pick up here next time:** Section 1, decide the business rules (`design_notes.md` §6).

---

## 1. Finish the design and draw the diagram (Milestone 2): 2–3 h

- [x] List every tool for each agent: name, one-line purpose, and which starter helper it wraps. *(45 min)*
  - Inventory: stock check, all inventory, **name matching**, delivery date, restock order
  - Quote: price lookup, quote history search, discount calculation
  - Sales: record sale, cash balance, financial report summary (keep this here so `generate_financial_report` is covered even if the advisor is never built)
  - Business advisor (later): sales/transaction analysis (tools designed in `design_notes.md` §5)
- [x] Check that all seven helpers appear in at least one tool. **[2.2]** *(10 min)*
- [ ] Decide your business rules and write them down: discount tiers, markup (or none), reorder rule. *(30 min)*
- [ ] Draw the first version in draw.io or Excalidraw (use the "Flow kit" tab in `project-overview.html`). *(1–1.5 h)* **[1.1, 1.2]**
  - Every agent, its tools, each tool's purpose and helper, and arrows showing the data passed (including the request date)
- [ ] Get the diagram reviewed, then take the milestone quiz.

## 2. Model setup (Milestone 3): 30 min

- [ ] Paste your Vocareum key into `.env` as `UDACITY_OPENAI_API_KEY` (it still has the placeholder). *(5 min)*
- [ ] Under the banner, load `.env` and create the `OpenAIServerModel` (CLAUDE.md §3). *(10 min)*
- [ ] Make one test call to confirm the key and proxy work. *(15 min)*

## 3. Tools (Milestone 4): 4–6 h **[2.2, 4.2]**

Write one tool at a time and test each with a direct Python call before moving on.

- [ ] Inventory tools, including the name-matching tool (the hardest one: customer wording to exact catalog names). *(2–2.5 h)*
- [ ] Quote tools: price lookup from `inventory` / `paper_supplies`, `search_quote_history` wrapper, discount logic. *(1–1.5 h)*
- [ ] Sales tools: record sale (`"sales"`), cash balance, a **short** summary of `generate_financial_report`. *(1 h)*
- [ ] Every tool has type hints, a docstring with an `Args:` section, and returns simple types (not DataFrames). *(30 min)*
- [ ] Final check: all seven helpers ticked off in `RUBRIC.md`. *(10 min)*

## 4. Worker agents (Milestone 5): 3–4 h

- [ ] Build the Inventory, Quote and Sales `ToolCallingAgent`s, each with a clear `name`, `description` and instructions. *(1 h)*
- [ ] Test each agent alone on one sample request; fix prompts and tools until the results are right. *(2–3 h)*

## 5. Orchestrator (Milestone 6): 2–3 h **[2.1, 4.1]**

- [ ] Build the orchestrator with `managed_agents=[...]` and no tools of its own. *(30 min)*
- [ ] Write its instructions: the order of steps, always pass the request date, write the customer reply. *(30 min)*
- [ ] Run one full request from start to finish and check the reply: complete, explains price/discount/unavailable items, no margins, tool names or errors. *(1–2 h)*

## 6. Full test run (Milestone 7): 2–3 h **[3.1]**

- [ ] Fix starter gotcha 1: `init_database()` needs `db_engine`. *(5 min)*
- [ ] Fix starter gotcha 2: replace the commented-out placeholder so `response` is set. *(15 min)*
- [ ] Run `run_test_scenarios()` over all of `quote_requests_sample.csv`. *(30 min per run; expect 2–3 runs)*
- [ ] Check `test_results.csv`: at least 3 cash changes, at least 3 fulfilled, some unfulfilled with a reason.

## 7. Business advisor, stand-out (optional): 4–6 h **[5]**

Only start once Section 6 passes.

- [ ] Design its tools (transaction/sales analysis) and add it to the diagram. *(1 h)*
- [ ] Build it, decide when it runs (for example once at the end of the test run), test it. *(2–3 h)*
- [ ] Re-run the full test to confirm nothing else broke. *(1–2 h)*

## 8. Reflection and final check (Milestone 8): 3–4 h **[1, 3.2, 4.2]**

- [ ] Update the diagram so it matches the final code exactly. **[2.1]** *(30 min)*
- [ ] Write `design_notes.txt` (or `README.txt`) with all three parts: *(1.5–2 h)* **[3.2]**
  - [ ] Explanation of the diagram, each agent's role and why you chose this architecture
  - [ ] Discussion of `test_results.csv` with specific strengths
  - [ ] At least two distinct improvement suggestions
- [ ] Tidy code: snake_case names, docstrings, comments where logic isn't obvious, clear sections. *(45 min)* **[4.2]**
- [ ] Go through `RUBRIC.md` line by line and tick only what you can prove. *(30 min)*

---

## Files to submit

- [ ] `project_starter.py` with all agent code
- [ ] Workflow diagram image
- [ ] `design_notes.txt` (or `README.txt`)
- [ ] `test_results.csv` from a full run

**Next step:** Section 1, decide the business rules (discount tiers, markup, reorder rule) in `design_notes.md` §6.
