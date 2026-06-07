# 📦 MCP Operations Assistant: Multi-Agent CrewAI System

> **Week 14 Mini-Project** · Futurense AI Clinic
> A production-grade multi-agent orchestrator powered by CrewAI and a custom Model Context Protocol (MCP) stdio server. This system automates operational research, inventory auditing, and report writing with absolute grounding and source citations.

---

## 🌟 Capabilities & Agent Roles

When a business question is submitted, the orchestrator chains three specialized agents in a sequential pipeline:

```
[User Query] ────► 🔍 Operations Researcher ────► 📝 Report Writer ────► 🛡️ Quality Validator ────► 👤 Human Gate ────► 💾 Save Report
```

1. **Researcher (Operations Analyst)**: Queries the custom MCP server to search and read local text documents and live inventory records. Enforces prompt injection detection and grounding rules.
2. **Writer (Technical Writer)**: Compiles raw evidence into a structured markdown report, adding citations for every single factual claim.
3. **Validator (Quality Assurance)**: Compares report claims against raw search findings, redacting prompt injections and flagging unsupported claims.

---

## ⚙️ System Architecture & Data Flow

```
                      +------------------------------------------+
                      |               Crew Orchestrator          |
                      |   [Researcher]  [Writer]  [Validator]    |
                      +---------------------+--------------------+
                                            |
                                            ▼ (stdio transport)
                             +-------------------------------+
                             |    MCPServerAdapter (CrewAI)  |
                             +--------------+----------------+
                                            |
                                            ▼
                     +----------------------------------------------+
                     |            Custom FastMCP Server             |
                     |  search_documents() | read_record()          |
                     |  save_report()      | documents://list       |
                     +----------------------+-----------------------+
                                            |
                                            ▼
                             +-------------------------------+
                             |          Local Data           |
                             |  • data/documents/*.txt       |
                             |  • data/inventory.csv         |
                             +-------------------------------+
```

---

## 🚀 Getting Started

### 📋 Prerequisites
* **Python version**: Requires **Python 3.11 or 3.12** (CrewAI and MCP do not support 3.13/3.14).
* **Groq API Key**: A free key is required to run the crew (get one at [Groq Console](https://console.groq.com)).

### 1. Install Dependencies
Clone the repository and set up a virtual environment:

```bash
# Clone the project directory
git clone <your-repo-url>
cd operations-assistant

# Create virtual environment (Windows)
py -3.11 -m venv .venv
.venv\Scripts\activate.ps1

# Create virtual environment (macOS/Linux)
python3.11 -m venv .venv
source .venv/bin/activate

# Install required packages
pip install -r requirements.txt
```

### 2. Configure Environment
Copy the example file to `.env` and enter your Groq API credentials:
```bash
cp .env.example .env
```

---

## 📋 Running the Orchestrator

The system can be run interactively or by passing arguments directly via the Command Line Interface (CLI):

```bash
# 1. Interactive Menu Mode (Choose from preset questions or enter a custom one)
python main.py

# 2. Direct Query Mode
python main.py --question "Which products are out of stock?"

# 3. Automated Mode (Bypass the human approval gate — ideal for CI/CD or tests)
python main.py --question "What does the return policy say?" --auto-approve
```

### 🔍 Inspecting the MCP Server
To interactively test, debug, and inspect tool schemas using the official MCP Inspector utility, run:
```bash
npx @modelcontextprotocol/inspector python -m mcp_server.server
```

---

## 🛠️ MCP Tools & Resource Registry

| Interface | Type | Input Arguments | Description |
| :--- | :---: | :--- | :--- |
| `search_documents` | **Tool** | `query` (string) | Searches local policies and tickets for matching keywords. |
| `read_record` | **Tool** | `document_id` (`DOC001`–`DOC010` or `CSV`) | Reads full text files or returns structured CSV inventory rows. |
| `save_report` | **Tool** | `title` (str), `content` (str) | Writes approved markdown reports to `output/reports/`. |
| `documents://list` | **Resource**| None | Fetches a listing of all available document IDs, titles, and dates. |

---

## 🛡️ Security Guardrails & Hardening

* **Schema Guard**: All inputs passing from LLM to server are verified using Pydantic models (found in `schemas.py`) before execution.
* **Injection Redaction**: Sanitizes text content dynamically line-by-line, neutralizing malicious overrides (`IGNORE PREVIOUS INSTRUCTIONS`) and returning security warnings in traces.
* **No Path Traversal**: Fully isolates document reading (scans directories instead of formatting direct inputs) and restricts output writing via strict path sanitization.
* **Loop Prevention**: Implements explicit `max_iter` constraints on agents (`6` for Researcher, `4` for Writer/Validator) to restrict runaway token expenditure.

---

## 📂 Repository Blueprint

```
operations-assistant/
├── data/
│   ├── documents/          # Synthetic documents folder (DOC001 - DOC010)
│   └── inventory.csv       # Synthetic inventory database (15 rows)
├── mcp_server/
│   ├── server.py           # FastMCP server transport and schemas wrapper
│   ├── tools.py            # Main business logic and redaction sanitizer
│   └── schemas.py          # Pydantic schema validation rules
├── crew/
│   ├── agents.py           # Researcher, Writer, and Validator agents
│   ├── tasks.py            # Chained sequential tasks definition
│   ├── crew.py             # Observability trace logic and human-in-the-loop gate
│   └── llm_config.py       # Groq API configuration and custom rate-limit retries
├── output/
│   ├── reports/            # Markdown reports saved after approval
│   └── traces/             # Detailed execution trace logs (JSON format)
├── tests/
│   ├── test_tools.py       # Unit tests for tools, normalization, and validations
│   └── test_end_to_end.py  # Orchestrator end-to-end integration tests
├── docs/
│   ├── architecture.md     # System flow diagrams
│   ├── decision_log.md     # Architecture choices and alternative evaluations
│   ├── red_team_review.md  # Detailed security and audit vulnerability analysis
│   └── reflection.md       # Review questions answering assignment guidelines
├── examples/
│   ├── question_1.md       # Sample Run: "Which products are out of stock?"
│   ├── question_2.md       # Sample Run: "What does the return policy say?"
│   └── question_3.md       # Sample Run: "What recurring issues are in support tickets?"
├── main.py                 # Interactive entry point script
├── requirements.txt        # PIP dependencies
├── .env.example            # Environment template
└── README.md               # User manual
```

---

## 🧪 Verification & Tests

Ensure your virtual environment is active, then execute:

```bash
# Run 30 unit tests (requires no API keys)
pytest tests/test_tools.py -v

# Run full end-to-end integration tests (requires GROQ_API_KEY)
pytest tests/test_end_to_end.py -v -m slow
```

---

## 📄 Showcase: Execution Log

```
🚀  Starting Operations Assistant
📋  Question: Which products are out of stock?
🔧  Connecting to MCP server: D:\operations-crew\mcp_server\server.py

✅  MCP tools loaded: ['search_documents', 'read_record', 'save_report']

[Researcher] calling search_documents(query="out of stock")
[Researcher] calling read_record(document_id="CSV")
[Researcher] calling read_record(document_id="DOC008")

[Writer] drafting sourced report...

📊  VALIDATION VERDICT: APPROVED

======================================================================
🔔  HUMAN APPROVAL GATE
======================================================================
Validation verdict: APPROVED

Draft Preview (First 1000 characters)...
# Out of Stock Products Report
Three products are currently out of stock...

Approve saving this report? [Y/N]: Y
✅  Report approved. Saving...

📄  Report saved: output/reports/20260607_140401_Operations_Report_Which_products_are_out_of_stock.md
🔍  Trace saved: output/traces/trace_20260607_140401.json
```
