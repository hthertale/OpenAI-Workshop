# Halcyon Air code guide

## What this agent does

You can ask questions about a fictional airline’s routes, flights and passenger comments. The agent looks up records, calculates figures and estimates how passengers felt. Open **How I got this answer** to see its plan, the tools it used and a review of the answer.

## Every file in the repo

“Starter” means the file came with the workshop. Numbers show when you built parts of a file or created it.

| File | Layer | What it does | Built in stage |
| --- | --- | --- | --- |
| [`.agents/skills/explain-code/SKILL.md`](.agents/skills/explain-code/SKILL.md) | Teaching | Defines the contents and checks for this guide. | Starter |
| [`.agents/skills/preflight-check/SKILL.md`](.agents/skills/preflight-check/SKILL.md) | Publishing | Checks the project before sharing it on GitHub. | Starter |
| [`.agents/skills/tutor/SKILL.md`](.agents/skills/tutor/SKILL.md) | Teaching | Gives Codex instructions for explaining a concept. | Starter |
| [`.agents/skills/workshop-stage/SKILL.md`](.agents/skills/workshop-stage/SKILL.md) | Teaching | Restricts each build to one stage and its tests. | Starter |
| [`.agents/skills/workshop-stage/references/stage-1.md`](.agents/skills/workshop-stage/references/stage-1.md) | Specification | Lists the three table lookup tools. | Starter |
| [`.agents/skills/workshop-stage/references/stage-2.md`](.agents/skills/workshop-stage/references/stage-2.md) | Specification | Describes how the agent requests and receives tool results. | Starter |
| [`.agents/skills/workshop-stage/references/stage-3.md`](.agents/skills/workshop-stage/references/stage-3.md) | Specification | Defines planning, arithmetic and grouped summaries. | Starter |
| [`.agents/skills/workshop-stage/references/stage-4.md`](.agents/skills/workshop-stage/references/stage-4.md) | Specification | Defines comment classification and sentiment counts. | Starter |
| [`.agents/skills/workshop-stage/references/stage-5.md`](.agents/skills/workshop-stage/references/stage-5.md) | Specification | Defines the review and single retry. | Starter |
| [`.agents/skills/workshop-stage/references/stage-6.md`](.agents/skills/workshop-stage/references/stage-6.md) | Specification | Sets the scope of this guide. | Starter |
| [`.codex/hooks.json`](.codex/hooks.json) | Automation | Runs the guard at session start and before selected actions. | Starter |
| [`.codex/hooks/guard.py`](.codex/hooks/guard.py) | Automation | Checks commands and edit paths against workshop rules. | Starter |
| [`.env.example`](.env.example) | Configuration | Shows placeholder keys and model settings. | Starter |
| [`.gitattributes`](.gitattributes) | Git | Normalises line endings for text files. | Starter |
| [`.gitignore`](.gitignore) | Git | Excludes local secrets, caches and editor files. | Starter |
| [`AGENTS.md`](AGENTS.md) | Teaching | Sets repository rules for Codex. | Starter |
| [`HANDBOOK.md`](HANDBOOK.md) | Teaching | Walks through the lab, exercises and submission. | Starter |
| [`README.md`](README.md) | Introduction | Summarises the project and quick start. | Starter |
| [`SETUP.md`](SETUP.md) | Setup | Explains accounts, tools and sign-in checks. | Starter |
| [`app/__init__.py`](app/__init__.py) | Python | Marks the app folder as a Python package. | Starter |
| [`app/graph.py`](app/graph.py) | Graph | Runs the action loop, planner and judge. | 2, 3, 5 |
| [`app/llm.py`](app/llm.py) | Language model | Creates the OpenAI client and requests answers or structured replies. | Starter |
| [`app/main.py`](app/main.py) | Server | Serves the page, health check and chat endpoint. | Starter |
| [`app/predict.py`](app/predict.py) | Prediction | Classifies comments with Hugging Face or local keywords. | 4 |
| [`app/schemas.py`](app/schemas.py) | Data shapes | Defines the fields and types for requests, tools and state. | Starter |
| [`app/static/index.html`](app/static/index.html) | Browser | Displays question cards, answers and review details. | Starter |
| [`app/tools.py`](app/tools.py) | Tools | Loads tables and runs lookups, calculations and sentiment analysis. | 1, 3, 4 |
| [`data/feedback.csv`](data/feedback.csv) | Data | Contains 72 comments with flight, route and cabin details. | Starter |
| [`data/flights.csv`](data/flights.csv) | Data | Contains 120 September 2026 flights with seats, passengers, fares and delays. | Starter |
| [`data/routes.csv`](data/routes.csv) | Data | Describes eight routes, their cities, distances and aircraft. | Starter |
| [`pyproject.toml`](pyproject.toml) | Setup | Declares Python and package requirements. | Starter |
| [`submission-qr.png`](submission-qr.png) | Publishing | Shows the submission form QR code used in the handbook. | Starter |
| [`tests/test_stages.py`](tests/test_stages.py) | Tests | Checks all six stages using local data and simulated model replies. | Starter |
| [`uv.lock`](uv.lock) | Setup | Records the resolved package versions for uv. | Starter |
| `CODE_GUIDE.md` | Teaching | Connects a chat question to the code that answers it. | 6 |

**Setup note.** The example settings name `OPENROUTER_API_KEY`. The current `get_client()` in `app/llm.py` checks for `OPENAI_API_KEY` and creates an OpenAI client. Setting only the example variable leaves that check unsatisfied.

## The journey of one question

**“What is the average load factor for each route?”** Load factor means the fraction of available seats occupied. Here is one possible path through the app.

1. **Send.** In `app/static/index.html`, `ask()` sends the question to `POST /api/chat`. Only the current message travels with this request.
2. **Start.** FastAPI checks the message against `ChatRequest`. In `app/main.py`, `chat()` calls `run_graph()` in `app/graph.py`, which creates a fresh `AgentState`.
3. **Plan.** `plan_node()` calls `llm.parse()` for a plan. The model might suggest checking the flight columns with `describe_table()` before calculating the averages.
4. **Choose a tool.** `act_node()` calls `llm.respond()` with the plan and tool descriptions. When the model requests `compute`, `run_tool()` checks its arguments against `ComputeArgs`.
5. **Calculate.** In `app/tools.py`, `compute()` loads the flights and divides passengers by seats for each flight. For HA101, 276 passengers occupied 303 seats, or about **91.1%**.
6. **Group.** `_aggregate()` averages those fractions separately for each route. The 15 SIN-NRT flights average **0.8612**, or **86.12%**. Each flight has equal weight.
7. **Draft.** `act_node()` sends the results back to the model. When the model replies without requesting more tools, the reply becomes the draft.
8. **Check.** `judge_node()` asks whether the evidence supports the draft. It can send feedback back to `act_node()` once.
9. **Display.** `answer_node()` saves the final text. `chat()` returns a `ChatResponse`, and `ask()` displays the answer alongside the details built by `renderTrace()`.

## Key workflows with code

### Tools and their schemas

`TOOLS` pairs each tool name with a Python function and a model describing its inputs. `tool_schemas()` turns those models into instructions the language model can read. `run_tool()` checks the name and inputs before calling the function.

[`app/tools.py`](app/tools.py#L256) · `TOOLS`

```python
TOOLS: dict[str, Tool] = {
    t.name: t
    for t in [
        Tool(name="list_tables", description="List every table in the Halcyon Air catalogue.", args_model=ListTablesArgs, fn=list_tables),
        Tool(name="describe_table", description="Get column names, types and example values for one table.", args_model=DescribeTableArgs, fn=describe_table),
        Tool(name="read_rows", description="Read rows from a table, with optional filters.", args_model=ReadRowsArgs, fn=read_rows),
        Tool(name="compute", description="Do arithmetic feature engineering on rows in memory, then aggregate (mean, sum, min, max, count), optionally grouped.", args_model=ComputeArgs, fn=compute),
        Tool(name="predict_sentiment", description="Predict POSITIVE or NEGATIVE sentiment for passenger feedback comments with a Hugging Face model, and count the labels.", args_model=PredictSentimentArgs, fn=predict_sentiment),
    ]
}
```

[`app/tools.py`](app/tools.py#L284) · `tool_schemas`

```python
def tool_schemas() -> list[dict]:
    """The tool list in the format the OpenAI Responses API expects."""
    return [
        {
            "type": "function",
            "name": t.name,
            "description": t.description,
            "parameters": _inline_refs(t.args_model.model_json_schema()),
        }
        for t in TOOLS.values()
    ]
```

[`app/tools.py`](app/tools.py#L297) · `run_tool`

```python
def run_tool(name: str, raw_arguments: str) -> dict:
    """Validate the LLM's arguments with Pydantic, run the tool, and never crash the agent."""
    if name not in TOOLS:
        return {"error": f"Unknown tool '{name}'"}
    tool = TOOLS[name]
    try:
        args = tool.args_model.model_validate(json.loads(raw_arguments or "{}"))
        return tool.fn(args)
    except NotImplementedError:
        return {"error": f"Tool '{name}' has not been built yet. Finish its workshop stage."}
    except (ValidationError, ValueError, KeyError, json.JSONDecodeError) as exc:
        return {"error": f"{type(exc).__name__}: {exc}"}
```

### The ReAct loop

ReAct means the agent chooses an action, observes its result and decides what to do next. The `call_id` pairs each result with the request that produced it. A reply with no tool requests goes to the judge.

[`app/graph.py`](app/graph.py#L65) · `act_node`

```python
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
        state.messages.extend(response.output)
        calls = []
        for item in response.output:
            if item.type == "function_call":
                calls.append(item)

        if not calls:
            state.draft_answer = response.output_text
            state.log("act", f"answered after {round_number - 1} tool round(s)")
            return "judge"

        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
            state.messages.append({
                "type": "function_call_output",
                "call_id": call.call_id,
                "output": result_text,
            })
```

### Planning with structured output

`Plan` gives the goal and a list of steps, each with a tool and purpose. `llm.parse()` passes that shape to the model through `text_format`. `plan_node()` records the plan and includes it with the question for the action loop.

[`app/schemas.py`](app/schemas.py#L97) · `PlanStep`

```python
class PlanStep(BaseModel):
    step: int
    tool: ToolName
    purpose: str
```

[`app/schemas.py`](app/schemas.py#L103) · `Plan`

```python
class Plan(BaseModel):
    """The plan the agent writes before it touches any data."""

    goal: str
    steps: list[PlanStep]
```

[`app/llm.py`](app/llm.py#L65) · `parse`

```python
async def parse(instructions: str, user_text: str, schema: type[T]) -> T:
    """Ask for a reply that must match a Pydantic class (structured output)."""
    response = await get_client().responses.parse(
        instructions=instructions,
        input=[{"role": "user", "content": user_text}],
        text_format=schema,
        **_common_params(),
    )
    return response.output_parsed
```

[`app/graph.py`](app/graph.py#L52) · `plan_node`

```python
async def plan_node(state: AgentState) -> str:
    """Chain-of-thought made visible: write a structured plan before acting."""
    state.plan = await llm.parse(PLANNER_INSTRUCTIONS, state.question, Plan)
    state.log("plan", "; ".join(f"{s.step}. {s.tool}: {s.purpose}" for s in state.plan.steps))
    state.messages = [{
        "role": "user",
        "content": f"Question: {state.question}\n\nPlan:\n{state.plan.model_dump_json(indent=2)}",
    }]
    return "act"
```

### Feature engineering

Feature engineering means calculating a new column from existing values. `compute()` copies each filtered row so that a new column belongs only to this calculation. It processes columns in order, so a later calculation can divide newly calculated revenue by distance.

[`app/tools.py`](app/tools.py#L174) · `compute`

```python
    rows = [dict(r) for r in apply_filters(load_table(args.table), args.filters)]
    for d in args.derive:
        for row in rows:
            a = _operand(row, d.left)
            b = _operand(row, d.right)
            if d.op == "add":
                row[d.name] = a + b
            elif d.op == "subtract":
                row[d.name] = a - b
            elif d.op == "multiply":
                row[d.name] = a * b
            elif d.op == "divide":
                row[d.name] = 0.0 if b == 0 else a / b
```

### The predictive model

`predict_sentiment()` selects the comments to score and counts each label. With a token, `classify_comments()` sends each comment to Hugging Face. If the token is missing or a call fails, it scores the whole batch locally using keywords and reports `fallback` in `model_source`.

[`app/tools.py`](app/tools.py#L219) · `predict_sentiment`

```python
def predict_sentiment(args: PredictSentimentArgs) -> dict:
    """Run the sentiment model over feedback comments and summarise the labels."""
    rows = apply_filters(load_table("feedback"), args.filters)[: args.limit]
    predictions, source = classify_comments([r["comment"] for r in rows])
    per_row = []
    counts: dict[str, int] = {}
    for row, prediction in zip(rows, predictions):
        label = prediction["label"]
        per_row.append({
            "feedback_id": row["feedback_id"],
            "route": row["route"],
            "label": label,
            "score": prediction["score"],
        })
        counts[label] = counts.get(label, 0) + 1

    total = len(per_row)
    return {
        "model_source": source,
        "rows_scored": total,
        "counts": counts,
        "share_negative": round(counts.get("NEGATIVE", 0) / total, 3) if total else 0.0,
        "predictions": per_row,
    }
```

[`app/predict.py`](app/predict.py#L35) · `classify_comments`

```python
def classify_comments(comments: list[str]) -> tuple[list[dict], str]:
    """Return one {label, score} per comment, plus which model produced them."""
    token = os.getenv("HF_TOKEN", "").strip()
    if token:
        try:
            from huggingface_hub import InferenceClient

            client = InferenceClient(token=token, timeout=20)
            results = []
            for text in comments:
                top = client.text_classification(text, model=HF_MODEL)[0]
                results.append({
                    "label": top.label.upper(),
                    "score": round(float(top.score), 3),
                })
            return results, f"huggingface:{HF_MODEL}"
        except Exception as exc:
            print(f"[predict] Hugging Face call failed, using fallback: {exc}")

    return [_fallback(c) for c in comments], "fallback"
```

### LLM-as-a-judge

`judge_node()` asks for a `Verdict` using the question, draft and first 400 characters of each tool result. A long result can leave evidence outside the judge’s view. After one revision, even a rejected draft goes to the answer step, so check the badge and feedback.

[`app/schemas.py`](app/schemas.py#L110) · `Verdict`

```python
class Verdict(BaseModel):
    """LLM-as-a-judge result: is the draft answer supported by the tool results?"""

    grounded: bool
    score: int = Field(ge=1, le=5)
    feedback: str
```

[`app/graph.py`](app/graph.py#L98) · `judge_node`

```python
async def judge_node(state: AgentState) -> str:
    """LLM-as-a-judge: a second model call checks the draft against the evidence."""
    evidence = "\n".join(
        f"- {c.tool}({c.arguments}) -> {c.result_preview}" for c in state.tool_calls
    ) or "- (no tools called)"
    prompt = (
        f"Question: {state.question}\n\nTool results:\n{evidence}"
        f"\n\nDraft answer:\n{state.draft_answer}"
    )
    state.verdict = await llm.parse(JUDGE_INSTRUCTIONS, prompt, Verdict)
    state.log(
        "judge",
        f"grounded={state.verdict.grounded} score={state.verdict.score}: {state.verdict.feedback}",
    )

    if not state.verdict.grounded and state.revisions < MAX_REVISIONS:
        state.revisions += 1
        state.messages.append({
            "role": "user",
            "content": f"A reviewer rejected your answer: {state.verdict.feedback} Use the tools to fix it.",
        })
        return "act"
    return "answer"
```

### Graph orchestration and state

`AgentState` is the shared record for one question. Each node updates the record and returns the name of the next step. `run_graph()` looks up that name in `NODES` until it reaches `END` or the step limit.

[`app/schemas.py`](app/schemas.py#L122) · `AgentState`

```python
class AgentState(BaseModel):
    """Everything the agent knows during one question.

    Each node in graph.py reads this object, updates a few fields, and
    returns the name of the next node. Nothing is hidden in global variables.
    """

    question: str
    plan: Plan | None = None
    messages: list[Any] = Field(default_factory=list)  # conversation sent to the LLM
    tool_calls: list[ToolCallRecord] = Field(default_factory=list)
    draft_answer: str | None = None
    verdict: Verdict | None = None
    revisions: int = 0
    trace: list[TraceStep] = Field(default_factory=list)
    final_answer: str | None = None
```

[`app/graph.py`](app/graph.py#L134) · `NODES`

```python
NODES: dict[str, Callable[[AgentState], Awaitable[str]]] = {
    "plan": plan_node,
    "act": act_node,
    "judge": judge_node,
    "answer": answer_node,
}
```

[`app/graph.py`](app/graph.py#L142) · `run_graph`

```python
async def run_graph(question: str, start: str = "plan") -> AgentState:
    state = AgentState(question=question)
    node, steps = start, 0
    while node != "END":
        steps += 1
        if steps > MAX_GRAPH_STEPS:
            state.final_answer = state.draft_answer or "Stopped: the graph took too many steps."
            state.log("graph", "stopped: step limit reached")
            break
        node = await NODES[node](state)
    return state
```

### Async Python

`async def` defines a function that can pause at `await` while the server handles other work. In `act_node()`, `asyncio.to_thread()` runs the ordinary Python tool in a worker thread. The loop waits for that result before starting the next tool call.

[`app/graph.py`](app/graph.py#L63) · `act_node`

```python
async def act_node(state: AgentState) -> str:
    """ReAct: the model Reasons, picks a tool (Act), we run it, it reads the result (Observe). Repeat."""
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
```

[`app/graph.py`](app/graph.py#L78) · `act_node`

```python
        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
```

### Safety

Git ignores untracked local secrets while keeping the example settings available. The Codex guard checks selected actions against rules and exits with code 2 to block a match. The graph allows six rounds per visit to the action node, one revision and eight node visits overall.

[`.gitignore`](.gitignore#L1) · `ignore-patterns`

```text
# Secrets: never commit these
.env
.env.*
!.env.example
```

[`.codex/hooks/guard.py`](.codex/hooks/guard.py#L46) · `module-level-check`

```python
rules = SHELL_RULES if tool == "Bash" else PATCH_RULES if tool == "apply_patch" else []
for pattern, reason in rules:
    if re.search(pattern, command):
        print(reason, file=sys.stderr)
        sys.exit(2)
```

[`app/graph.py`](app/graph.py#L22) · `graph-limits`

```python
MAX_TOOL_ROUNDS = 6   # ReAct loop limit inside the act node
MAX_REVISIONS = 1     # how many times the judge may send the agent back
MAX_GRAPH_STEPS = 8   # safety net for the whole graph
```

## Glossary

- **Agent** — A programme that chooses tools to help answer a question.
- **Tool** — A Python function the model can request by name.
- **Schema** — A description of required fields and their allowed values.
- **Pydantic** — The Python library that checks data against those descriptions.
- **Structured output** — A model reply organised into specified fields.
- **ReAct** — A cycle of choosing an action and examining the result.
- **Derived column** — A value calculated for each row, such as passengers divided by seats.
- **Aggregate** — A summary of several values, such as their mean.
- **Sentiment** — The attitude expressed by a comment, classified here as positive or negative.
- **Fallback** — An alternative calculation used when the preferred method is unavailable.
- **Node** — One step in the graph, such as reviewing a draft.
- **State** — The information carried between steps for one question.
- **Grounded** — Supported by the evidence available to the reviewer.
- **Trace** — A record of the steps the agent took.

## Three things to try next

1. Change the load-factor question to ask for averages **by aircraft**. Open the trace and check whether `group_by` changed from `route` to `aircraft`.
2. Ask for the **maximum** delay on SIN-NRT, then change “maximum” to “mean”. Compare the two `compute` calls and see which argument changed.
3. Ask for the negative share of SIN-MNL feedback in **Business**, then switch to **Economy**. Ask for the number of comments scored in each case so you can compare the sample sizes.
