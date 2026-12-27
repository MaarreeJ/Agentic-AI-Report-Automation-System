
# Research Workbench

An agentic AI research and report generation system built with FastAPI, React, LangGraph and SQLite. It generates research plans, runs specialized analysts in parallel, collects and verifies evidence, and exports cited reports in Markdown, PDF and DOCX.

## Architecture

```mermaid
flowchart LR
    UI[React UI] --> API[FastAPI]
    API --> DB[(SQLite)]
    API --> Worker[Background research thread]
    Worker --> Graph[LangGraph]
    Graph --> LLM[Model providers]
    Graph --> Search[Tavily / Wikipedia]
    Graph --> Checkpoints[(SQLite checkpoints)]
    Graph --> Reports[Report exports]
```

The LangGraph workflow plans research, creates analysts, pauses for user approval, searches and aggregates evidence, checks claims, writes the report and evaluates its quality. Bounded research and revision loops control time, tokens and search calls. Quick, Standard and Deep research modes are available. Deep mode also pauses for findings approval.

## Local setup

Install Python 3.11 and UV, then open PowerShell in the project root. The repository may include a pre-built UI in `frontend/dist/`; if it is not included, build the frontend using the instructions below.

### 1. Create the environment and install dependencies

**Windows (PowerShell)**

```powershell
uv venv --python 3.11
uv pip install -r requirements.txt
```

**macOS / Linux**

```bash
uv venv --python 3.12
source .venv/bin/activate
uv pip install -r requirements.txt
```

Python 3.12 can be used for local development where the project's dependencies are compatible. The current development environment was tested with Python 3.12.

### 2. Configure environment variables

Create a local `.env` if it is missing and configure the API key for the selected LLM provider.

**Windows (PowerShell)**

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

**macOS / Linux**

```bash
cp .env.example .env
```

Configure the required variables:

```env
LLM_PROVIDER=groq
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=
TAVILY_API_KEY=
```

Set `LLM_PROVIDER=openai` to make OpenAI the default. Only the selected provider's API key is required; leave unused keys empty. Leave `TAVILY_API_KEY` empty to use Wikipedia as the search fallback.

For optional LangSmith metadata tracing, configure:

```env
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=research-workbench
LANGSMITH_METADATA_TRACING=true
```

Each student should use their own provider credentials.

The app creates its local JWT signing key on first startup and stores it in `data/research.db` so sessions survive restarts. A deployment can supply its own `JWT_SECRET` through the hosting platform. If an existing local install switches from a configured key to the generated key, users sign in again once.

**Security:** Never commit `.env`, API keys, JWT secrets, or real user data to GitHub.

### 3. Run the application

```bash
uv run --no-project python main.py
```

Open the URLs corresponding to the port displayed by the running server.

For the standard port `8000`:

- React Workbench: http://127.0.0.1:8000/app/
- Swagger API: http://127.0.0.1:8000/docs

If your local server runs on `8080`, replace `8000` with `8080` in these URLs.

Press **Ctrl+C** to stop the server. SQLite is initialized automatically on startup.

### 4. Optional frontend setup and build

If you want to edit or rebuild the React UI, install a compatible version of Node.js and run these commands from the project root.

**Windows (PowerShell)**

```powershell
npm.cmd --prefix frontend ci
npm.cmd --prefix frontend run build
```

**macOS / Linux**

```bash
npm --prefix frontend ci
npm --prefix frontend run build
```

For development with the frontend's hot-reload server, run the frontend in a separate terminal while the Python API is running:

```bash
cd frontend
npm run dev
```

The Vite development server commonly runs at:

http://localhost:5173/

Use the actual URL displayed in the terminal.

### Editable package installation

`pyproject.toml` defines the Python package, its runtime dependencies, and the configuration files included by setuptools.

`requirements.txt` contains `-e .`, so `uv pip install -r requirements.txt` installs the project and its dependencies in editable mode. You can also run `uv pip install -e .` directly. Python imports resolve to the source checkout, so code changes take effect without reinstalling the project. Neither command creates a UV lock file.

The generated `*.egg-info/` package metadata is ignored by Git.

For backend development with automatic reload:

```sh
uv run --no-project uvicorn research_and_analyst.api.main:app --reload
```

SQLAlchemy creates missing tables in `data/research.db`. LangGraph stores checkpoints in `data/checkpoints.db`; reports use `generated_report/` by default. Change `DATA_DIR` and `REPORT_DIR` to configure storage. Future schema changes require explicit updates.

Use the **Manage research** menu on a session or the three-dot menu beside a research title to rename it or remove a finished session from the workspace. Renaming preserves its original question; removal hides its reports and evidence from the workspace. Drag the right edge of the left sidebar to adjust its width. The width is saved in the browser; double-click the divider to reset it.

## Model providers

Set `LLM_PROVIDER` to a profile in [configuration.yaml](research_and_analyst/config/configuration.yaml). OpenAI, Gemini and Groq have default profiles. Azure OpenAI, Anthropic and Bedrock can be configured as additional profiles. Per-agent overrides, research limits, optional fallbacks and model pricing are configured in the same file.

Each model profile declares a context window and maximum output tokens. The gateway estimates the complete request size, reserves output capacity, and batches evidence, claim verification and report outlines to fit the selected profile. Verified claim IDs and citations are merged into one report.

Optional `tokens_per_minute` and `requests_per_minute` settings pace calls within a rolling minute; Groq ships with conservative example free-tier caps of 8,000 tokens and 10 requests per minute. Adjust them to match the account's actual quota.

Estimates are conservative UTF-8 counts, reconciled with provider-reported usage after each call. A provider rate-limit response can still occur and is handled with its retry delay within the research time budget.

## Docker

The Dockerfile builds React and packages it with the API into one image.

```sh
docker build -t research-workbench .
docker run --rm --name research-workbench --env-file .env --mount source=research_data,target=/app/data -p 127.0.0.1:8000:8000 research-workbench
```

The volume persists the SQLite databases, checkpoints and reports across container restarts.

## Azure deployment

Push the Docker image to Azure Container Registry and deploy it to Azure Container Apps on port 8000. Use one replica, one Uvicorn process and a persistent volume mounted at `/app/data`.

Validate SQLite locking and persistence on the selected volume and prevent overlapping application revisions.

Use Azure app secrets for provider credentials and `JWT_SECRET`, and enable `COOKIE_SECURE=true` over HTTPS.

GitHub Actions can build, push and update the container after resource provisioning.

The GitHub Actions workflow and live deployment are pending.

## Tests and evaluation

```sh
uv pip install --group dev
uv run --no-project python -m pytest
npm --prefix frontend run test
```

For browser tests, install Chromium with Playwright and run `npm run test:e2e` from `frontend/`.

The suite uses offline model and search fixtures; opt into the live-provider test through `RUN_LIVE_RESEARCH_TEST=1` with configured credentials, pricing and budget.

The runtime measures citation coverage, supported claims, report quality, tokens, latency and estimated cost. Optional LangSmith traces contain workflow metadata.

## Security and limitations

- Passwords use bcrypt; access and refresh JWTs use HttpOnly cookies. Owned resources are checked on every API request. Rate limits are process-local.
- Keep `.env` and API credentials private. Rotate any Tavily key previously exposed in a prototype.
- Source passages are treated as untrusted data. Upload limits, structured outputs, citation validation and human approval help control research quality; fact-checking remains subject to model accuracy.
- Jobs and checkpoints persist on disk. A crash between a provider call and its checkpoint can repeat the call. Run one application process.

## Verification status

The original project verification recorded 31 backend tests passed, one opt-in live-provider test skipped, and successful React production build and Ruff checks.

A fresh Docker image build and Azure deployment still require verification. Test results should be updated when new commits are validated.

---

## Learn the Agentic AI Workflow

New to Agentic AI or LangGraph?

This beginner-friendly guide explains how the research workbench coordinates AI agents, manages approvals, collects evidence, evaluates claims, and generates reports.

### 1. Introduction to Agentic AI

Traditional LLM applications often follow a simple process:

```text
User Question
     |
     v
Large Language Model
     |
     v
Final Answer
```

Agentic AI extends this model by introducing structured planning, tool usage, state management, specialized responsibilities, and iterative execution.

Instead of generating one immediate answer, an agentic system can:

1. Understand the user's research objective.
2. Generate a structured plan.
3. Divide the work into smaller research tasks.
4. Coordinate specialist AI analysts.
5. Use external tools to collect information.
6. Review evidence and check claims.
7. Write, evaluate and revise the report.
8. Deliver the final research output.

The user remains involved at important approval checkpoints.

### 2. Complete Agentic AI Research Workflow

```mermaid
flowchart TD
    A[User] --> B[Signup / Login]
    B --> C[Research Workbench]
    C --> D[Enter Research Question]
    D --> E[Select Model and Research Mode]
    E --> F[Research Planning]
    F --> G[Create Specialized Analysts]
    G --> H{Human Approval}

    H -->|Revise| F
    H -->|Reject| X[Cancel Research]
    H -->|Approve| I[Multi-Agent Research]

    I --> J[Web Search and Document Analysis]
    J --> K[Evidence Collection and Indexing]
    K --> L[Claim and Citation Verification]
    L --> M[Report Writing]
    M --> N[Quality Evaluation]
    N --> O{Quality Sufficient?}

    O -->|Revision Required| M
    O -->|Approved| P[Final Research Report]

    P --> Q[PDF]
    P --> R[DOCX]
    P --> S[Markdown]
```

This diagram illustrates the high-level research workflow. Actual conditional transitions, revision limits and checkpoints are controlled by the implemented LangGraph workflow.

### 3. Step-by-Step Explanation

#### Step 1 — User Authentication

The user signs up or logs into the React research workbench.

The backend manages authentication, session tokens and access to the user's research resources.

#### Step 2 — Enter Research Question

The user enters a research objective.

Example:

> How is Agentic AI transforming fraud detection and risk management in banking?

The system receives the question through the FastAPI backend.

#### Step 3 — Select Model and Research Mode

The user chooses a supported AI model and research mode.

The application supports:

| Mode | Purpose |
|---|---|
| Quick | Focused research with a smaller resource budget |
| Standard | Balanced research depth and execution budget |
| Deep | More comprehensive research with additional review controls |

The mode influences the amount of research, resource usage and workflow execution limits according to configuration.

#### Step 4 — Research Planning

The planning stage transforms the broad research question into a structured investigation.

For the banking example, a conceptual research plan might include:

- Current fraud detection approaches.
- Agentic AI architecture and use cases.
- Regulatory and operational risks.
- Enterprise implementation considerations.
- Evidence, limitations and future opportunities.

The application uses its configured LLM provider to help prepare the plan.

#### Step 5 — Specialized AI Analysts

The workflow creates specialized research analysts responsible for investigating different aspects of the research plan.

For example, analysts could focus on:

| Analyst role | Example responsibility |
|---|---|
| Technology analyst | Agentic AI frameworks and architecture |
| Banking risk analyst | Fraud monitoring and risk controls |
| Compliance analyst | Regulatory considerations |
| Research analyst | Published evidence and market developments |

These are illustrative analyst responsibilities. The actual analysts are generated according to the application's workflow and prompts.

#### Step 6 — Human-in-the-Loop Approval

Before research proceeds, the user can review the proposed plan or analyst structure.

The approval process helps prevent unnecessary or misdirected research.

Possible actions include:

- Approve the proposed research.
- Request revisions.
- Reject or cancel the workflow.

Human approval is an important feature because AI-generated plans can require correction before expensive research begins.

#### Step 7 — Parallel Multi-Agent Research

After approval, specialized analysts investigate their assigned research areas.

LangGraph coordinates workflow execution and state transitions.

Parallel execution allows independent research activities to proceed concurrently where supported by the workflow.

#### Step 8 — Tool Usage and Information Retrieval

Research analysts can use configured retrieval tools, including:

- Tavily for web research when configured.
- Wikipedia as a fallback search source.
- Document or source analysis supported by the application.

The research tools collect external information relevant to the user's question.

Retrieved sources are evidence inputs, not automatically verified facts.

#### Step 9 — Evidence Collection and Verification

The application collects evidence from research results and checks claims against available sources.

Evidence verification helps determine whether the generated claims have supporting references.

The system also measures citation coverage and supported-claim quality.

Fact-checking is not infallible. Users should verify important findings independently.

#### Step 10 — Report Generation

The report-writing stage combines research findings into an organized document.

A report may contain:

- Executive summary.
- Research background.
- Key findings.
- Supporting evidence and citations.
- Analysis and implications.
- Limitations.
- Conclusions.

The exact sections depend on the research request and report-generation logic.

#### Step 11 — Quality Evaluation and Revision

The system evaluates report quality and evidence coverage.

When revision is required, the workflow may return to the report-writing stage within configured limits.

Bounded revision loops help prevent unlimited model calls, excessive token usage and unexpected provider costs.

#### Step 12 — Final Report Export

After completion, the user can export supported report formats:

| Format | Purpose |
|---|---|
| Markdown | Editable technical documentation |
| PDF | Formatted report sharing |
| DOCX | Editing in Microsoft Word |

The generated reports are stored according to the configured report directory.

### 4. Understanding LangGraph for Beginners

LangGraph provides a framework for building stateful agent workflows.

Its main concepts include:

| Concept | Meaning |
|---|---|
| State | Shared information maintained during execution |
| Node | A function or processing stage |
| Edge | Connection between workflow stages |
| Conditional edge | Routing based on a condition |
| Checkpoint | Saved workflow progress |
| Human interrupt | Pause for user input or approval |
| Tool call | Operation performed through an external service |

A simplified workflow looks like:

```mermaid
flowchart LR
    A[START] --> B[Planning Node]
    B --> C[Research Node]
    C --> D[Verification Node]
    D --> E[Report Node]
    E --> F[END]
```

Real implementations may use additional nodes, conditional branches, parallel execution and revision loops.

### 5. LangGraph State Management

State represents information shared across workflow stages.

A simplified illustrative state might look like:

```python
from typing import TypedDict

class ResearchState(TypedDict):
    question: str
    research_plan: str
    findings: list[str]
    evidence: list[str]
    report: str
```

This example is provided for learning purposes. It is not a claim about the exact state schema used by the application.

LangGraph nodes read and update the relevant workflow state.

This allows the system to preserve information as research progresses from planning through final report generation.

### 6. Human-in-the-Loop and Checkpointing

A key benefit of LangGraph is the ability to pause workflows for human input.

Conceptually:

```text
Research Plan Created
         |
         v
Workflow Paused
         |
         v
User Reviews Plan
         |
    +----+----+
    |         |
 Approve    Revise
    |         |
    v         v
 Research   Planning
```

In this project, SQLite-backed checkpoints help preserve workflow progress.

Deep research also includes a findings-approval stage.

### 7. How the Technologies Work Together

```mermaid
flowchart TD
    A[React Frontend] --> B[FastAPI Backend]
    B --> C[Application Services]
    C --> D[LangGraph Orchestration]
    D --> E[LLM Gateway]
    D --> F[Search Tools]
    D --> G[SQLite Checkpoints]
    E --> H[Research Findings]
    F --> H
    H --> I[Verification and Report Writing]
    I --> J[Report Export]
    B --> K[(SQLite Application Database)]
```

**React** provides the user interface.

**FastAPI** manages API requests, authentication, research sessions and service integration.

**LangGraph** coordinates planning, agent execution and workflow transitions.

**LLM providers** support planning, research interpretation and report writing.

**SQLite** stores application data and workflow checkpoints.

**Tavily / Wikipedia** provide research retrieval capabilities.

**Report export services** generate the final output files.

### 8. Understanding the Research Execution Lifecycle

A conceptual end-to-end execution looks like this:

```text
User submits research question
            |
            v
FastAPI receives request
            |
            v
Research session is created
            |
            v
LangGraph starts research workflow
            |
            v
Research plan is generated
            |
            v
Human approval checkpoint
            |
            v
Research analysts execute
            |
            v
Evidence is collected
            |
            v
Claims are checked
            |
            v
Report is generated
            |
            v
Quality evaluation
            |
            v
Final report export
```

Workflow progress and research artifacts are persisted according to the application's database and storage configuration.

### 9. Research Evaluation Metrics

The system tracks several useful execution and report-quality indicators.

| Metric | What it measures |
|---|---|
| Citation coverage | Whether claims are supported by citations |
| Supported claims | Claims with supporting evidence |
| Report quality | Quality evaluation results |
| Token usage | LLM token consumption |
| Latency | Execution time |
| Estimated cost | Approximate provider cost |

These metrics help developers understand research quality, resource usage and execution behavior.

### 10. LangSmith Monitoring

LangSmith can optionally collect workflow tracing metadata when configured.

Tracing can help developers investigate:

- Workflow execution.
- LLM calls.
- Tool usage.
- Errors and failed stages.
- Latency and execution metadata.

Configure the supported tracing variables in `.env` and keep the API key private.

### 11. Understanding the Source Code

Recommended beginner exploration order:

**First — Application entry point**

```text
main.py
```

Understand how the FastAPI application starts.

**Second — API layer**

```text
research_and_analyst/api/
```

Explore API endpoints, authentication and research requests.

**Third — Agentic workflow**

```text
research_and_analyst/
```

Find the LangGraph workflow construction, research planning, analyst execution, tools, evidence validation and report-generation logic.

**Fourth — Model configuration**

```text
research_and_analyst/config/configuration.yaml
```

Review model providers, research limits, model profiles and fallback behavior.

**Fifth — Frontend**

```text
frontend/src/
```

Study the React interface and its interactions with the API.

**Sixth — Tests**

```text
tests/
```

Review automated tests to understand how the application's behavior is validated.

### 12. Beginner Troubleshooting

| Problem | Possible cause | Suggested action |
|---|---|---|
| `python: command not found` | Virtual environment inactive | Activate `.venv` |
| `No module named pytest` | Test dependencies missing | Install development dependencies |
| `vite: command not found` | Frontend dependencies missing | Run `npm ci` inside `frontend/` |
| `localhost refused to connect` | Server is not running | Start the relevant backend or frontend server |
| API request fails | Wrong API URL or backend stopped | Check configured backend port |
| LLM request fails | Missing credentials or provider error | Check `.env` and provider limits |
| LangSmith trace missing | Tracing not enabled or API connection failed | Verify tracing configuration |

### 13. Learning Roadmap

For beginners who want to understand this project thoroughly:

1. Learn basic Python functions, classes and modules.
2. Learn FastAPI and REST API concepts.
3. Understand React and frontend API communication.
4. Learn how LLM prompts and model APIs work.
5. Study LangGraph nodes, edges and shared state.
6. Understand tool-calling and multi-agent coordination.
7. Learn human-in-the-loop execution and checkpoints.
8. Study source evaluation, citations and report generation.
9. Run pytest and browser tests.
10. Explore Docker deployment and production monitoring.

### 14. Useful Documentation

- [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangChain Documentation](https://docs.langchain.com/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Documentation](https://react.dev/)
- [Python Documentation](https://docs.python.org/3/)
- [LangSmith](https://smith.langchain.com/)
- [Docker Documentation](https://docs.docker.com/)

---

**Documentation note:** The beginner explanations and simplified diagrams illustrate the architecture and intended workflow. Refer to the source code for exact agent names, runtime transitions, state definitions and implementation-specific behavior.
