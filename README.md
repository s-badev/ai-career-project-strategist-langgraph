# 🧠 AI Career Project Strategist v2 — Multi-Agent LangGraph Workflow

<p align="left">
  <a href="https://colab.research.google.com/github/s-badev/ai-career-project-strategist-langgraph/blob/main/AI_Career_Project_Strategist_LangGraph_v2.ipynb">
    <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/>
  </a>
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Google%20Colab-Notebook-orange?logo=googlecolab" />
  <img src="https://img.shields.io/badge/LangGraph-StateGraph-purple" />
  <img src="https://img.shields.io/badge/LangChain-Tool%20Calling-green" />
  <img src="https://img.shields.io/badge/OpenAI-ChatOpenAI-black?logo=openai" />
  <img src="https://img.shields.io/badge/LangSmith-Observability-blue" />
  <img src="https://img.shields.io/badge/Human--in--the--Loop-Enabled-success" />
  <img src="https://img.shields.io/badge/Status-Corrected%20v2-success" />
</p>

A Google Colab-based **multi-agent LangGraph workflow** designed to help users choose, evaluate, improve, and finalize an AI portfolio project based on career goals, current skills, available time, target role, and assignment requirements.

This is the corrected **v2 version** of the project. It improves the original implementation by using tool-bound LLM calls, separate LLM instances, reusable prompt templates, independent test threads, and a cleaner `execute_workflow(user_request)` entry point.

---

## ✨ Highlights

- 🧠 Stateful multi-agent workflow with LangGraph `StateGraph`
- 🧰 Custom LangChain tools
- 🔗 Tool-bound LLM calls with `bind_tools`
- 🧩 Separate LLM instances for each main agent
- 📝 Reusable `ChatPromptTemplate` prompts
- 🧠 Shared `WorkflowState`
- 💾 `MemorySaver` checkpointer
- 🔁 Human-in-the-Loop interruption with `interrupt()`
- ▶️ Resume logic with `Command(resume=...)`
- 🧪 Five independent test cases
- 📊 Optional LangSmith tracing and observability
- 🎯 Career and portfolio project strategy use case

---

## 🧭 Scenario

The selected scenario is **AI Career Project Strategist**.

The workflow solves the following multi-step problem:

> How can a user choose and improve an AI portfolio project that is realistic, career-relevant, and aligned with final assignment requirements?

Instead of producing a single chatbot response, the system runs a structured agent workflow:

1. analyzes the user request;
2. evaluates skill alignment;
3. creates a project plan;
4. reviews the plan against assignment requirements;
5. pauses for human approval or revision feedback;
6. resumes execution;
7. generates the final project recommendation.

---

---

## 🧭 Workflow Overview

```mermaid
flowchart TD
    A[User Request / Career Goal] --> B[Career Analyst Agent]
    B --> C[Project Architect Agent]
    C --> D[Reviewer Agent]
    D --> E[Human-in-the-Loop Review]
    E --> F{Human Feedback}
    F -- Revision requested --> C
    F -- Approved --> G[Final Response Agent]
    G --> H[Final Project Recommendation]
```

The actual LangGraph execution order in the notebook is:

```text
__start__
   ↓
career_analyst
   ↓
project_architect
   ↓
reviewer
   ↓
human_review
   ↓
final_response
   ↓
__end__
```

This confirms that the project is not a single chatbot response, but a structured stateful workflow with multiple specialized nodes.

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| Environment | Google Colab |
| Agent Workflow | LangGraph `StateGraph` |
| LLM Framework | LangChain |
| LLM Provider | OpenAI `ChatOpenAI` |
| Prompting | `ChatPromptTemplate` |
| Tool Calling | `bind_tools` |
| Memory | LangGraph `MemorySaver` |
| HITL | `interrupt()` + `Command(resume=...)` |
| Observability | LangSmith |
| Project Type | Multi-agent AI workflow |

---

---

## 🤖 Agents

The workflow includes four agents/nodes.

### 1. Career Analyst Agent

Analyzes the user request, target role, current skills, and project direction.

Uses:

```text
skill_match_tool
```

Responsibilities:

- understand the user's goal;
- identify career direction;
- analyze relevant skills;
- connect the project idea to Junior AI Automation career preparation.

---

### 2. Project Architect Agent

Creates a structured project plan based on the career analysis.

Uses:

```text
project_complexity_tool
```

Responsibilities:

- design the project plan;
- keep the scope realistic;
- align the output with the assignment requirements;
- keep the project focused on the actual implemented architecture.

---

### 3. Reviewer Agent

Reviews the project plan against the final assignment requirements.

Uses:

```text
assignment_compliance_tool
```

Responsibilities:

- check requirement coverage;
- identify weak or unclear areas;
- validate whether the plan includes LangGraph, LangChain, agents, tools, memory, HITL, and test cases.

---

### 4. Final Response Agent

Produces the final approved recommendation after Human-in-the-Loop feedback.

Responsibilities:

- process the human approval or revision request;
- generate the final project recommendation;
- keep the final output aligned with the actual notebook implementation.

---

## 🧰 Custom Tools

The project defines three custom LangChain tools.

| Tool | Purpose |
|---|---|
| `skill_match_tool` | Evaluates how well the user's skills match the target role. |
| `project_complexity_tool` | Estimates project complexity, risk level, and feasibility. |
| `assignment_compliance_tool` | Checks whether the project plan covers the assignment requirements. |

The tools are bound to relevant LLM agents using:

```python
bind_tools(...)
```

This allows the agents to request tool calls through the LLM tool-calling mechanism.

---

## 🔗 Tool Calling Design

In the first version, tools were called directly inside agent node functions.

In the corrected v2 version, tools are bound to the relevant LLM agents:

```python
career_tool_llm = career_base_llm.bind_tools([skill_match_tool])
architect_tool_llm = architect_base_llm.bind_tools([project_complexity_tool])
reviewer_tool_llm = reviewer_base_llm.bind_tools([assignment_compliance_tool])
```

Tool calls are then executed through a helper function:

```python
run_tool_calls(...)
```

This improves the architecture by making tool usage part of the agent workflow instead of a simple direct Python function call.

---

---

## 🧠 Workflow State

The workflow uses a shared `WorkflowState` implemented with `TypedDict`.

State fields:

```text
user_request
career_analysis
project_plan
review_feedback
human_feedback
final_output
messages
tool_outputs
thread_id
```

The state is passed between graph nodes and stores:

- original user request;
- intermediate agent outputs;
- generated project plan;
- reviewer feedback;
- human feedback;
- final output;
- message history;
- tool outputs;
- test-specific thread ID.

---

## 💾 Memory and Human-in-the-Loop

The graph uses:

```python
MemorySaver()
```

as the LangGraph checkpointer.

Before producing the final result, the workflow pauses using:

```python
interrupt()
```

After human feedback is provided, the graph resumes with:

```python
Command(resume=...)
```

This demonstrates a real Human-in-the-Loop process where the user can approve the plan or request revisions before the final recommendation is generated.

---

## ▶️ Core Function

The required workflow entry point is:

```python
execute_workflow(user_request)
```

It accepts exactly one required string parameter:

```text
user_request
```

Additional helper functions are used only for testing and resume handling:

```python
resume_workflow(config, human_feedback)
run_test_case(user_request, human_feedback, thread_id)
```

This keeps the main function aligned with the assignment requirement while still allowing test cases to simulate Human-in-the-Loop approval and revision flows.

---

---

## 🧪 Test Cases

The notebook includes five independent test cases.

| Test Case | Purpose |
|---|---|
| Test Case 1 — Approval Flow | Demonstrates the complete workflow with human approval. |
| Test Case 2 — Revision Feedback Flow | Demonstrates Human-in-the-Loop revision feedback. |
| Test Case 3 — Skill Gap Analysis Flow | Demonstrates handling of skill-related user input. |
| Test Case 4 — Portfolio Alignment Flow | Connects the project recommendation to job application value. |
| Test Case 5 — Assignment Compliance Flow | Checks alignment with final assignment requirements. |

Each test case uses a separate `thread_id`, so test executions remain independent inside the checkpointer.

Example thread IDs:

```text
test_1_approval
test_2_revision
test_3_skill_gap
test_4_portfolio_alignment
test_5_assignment_compliance
```

---

## 📊 LangSmith Observability

The notebook optionally supports **LangSmith tracing**.

When `LANGSMITH_API_KEY` is available in Google Colab Secrets, workflow traces are sent to the LangSmith project:

```text
AI Career Project Strategist v2
```

LangSmith can show:

- model calls;
- prompts and responses;
- tool usage;
- agent execution steps;
- Human-in-the-Loop interruption;
- token usage;
- latency;
- cost;
- errors.

This helps inspect how the multi-agent workflow behaves internally.

---

## 📸 LangSmith Screenshots

The repository may include optional LangSmith screenshots:

```text
LangSmith_Screenshots/
```

Recommended files:

```text
01_langsmith_project_runs_v2.jpg
02_langsmith_thread_view_v2.jpg
03_langsmith_trace_steps_v2.jpg
```

These screenshots demonstrate:

1. project runs and traces;
2. thread-based execution;
3. internal agent/tool execution steps.

They are useful when the evaluator does not configure their own LangSmith API key.

---

## 📁 Repository Contents

```text
ai-career-project-strategist-langgraph/
├── AI_Career_Project_Strategist_LangGraph_v2.ipynb
├── README.md
└── LangSmith_Screenshots/
    ├── 01_langsmith_project_runs_v2.jpg
    ├── 02_langsmith_thread_view_v2.jpg
    └── 03_langsmith_trace_steps_v2.jpg
```

---

## ⚙️ How to Run

1. Open the notebook in Google Colab.

2. Add your OpenAI API key to Colab Secrets:

```text
OPENAI_API_KEY
```

3. Optional: add your LangSmith API key to Colab Secrets:

```text
LANGSMITH_API_KEY
```

4. Enable notebook access to the secrets.

5. Run all cells from top to bottom.

6. Review:

- graph visualization;
- workflow test outputs;
- final testing summary;
- optional LangSmith traces.

---

## 📦 Required Dependencies

The notebook installs the required dependencies at the top:

```python
!pip install -q langchain langchain-openai langgraph langsmith typing_extensions
```

---

---

## 🔐 Security

API keys are loaded from **Google Colab Secrets**.

No API keys or private credentials are committed to this repository.

The notebook expects:

```text
OPENAI_API_KEY

---

---

## 🎯 Project Purpose

This project was built as part of the **AI Agents and Workflows for Developers** learning path.

It demonstrates practical understanding of:

- multi-agent workflow design;
- LangGraph stateful execution;
- LangChain tool calling;
- Human-in-the-Loop review;
- memory/checkpointing;
- structured AI project planning;
- agent-based reasoning workflows;
- AI-assisted career and portfolio strategy.

---

## 🚀 Possible Future Improvements

- Add a small web interface for user inputs.
- Add persistent memory with a database-backed checkpointer.
- Add richer evaluation criteria for project plans.
- Export final recommendations as Markdown or PDF.
- Add more project domains beyond AI career strategy.
- Deploy the workflow as a small web app.

