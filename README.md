# Autonomous Research Agent 🔬

An AI research agent that plans its own searches, reads its sources, and writes a structured report with references. Built with LangChain, LangGraph, and Groq.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mennaeldemerdash622/autonomous-research-agent/blob/main/research_agent_workshop.ipynb)

## 1. Use Case

A chatbot answers from what it memorised during training, so it cannot reliably cover recent events or show where its claims come from. This agent works like a human analyst: it decides what to look for, picks the right source, opens the pages to check the facts, and reports what it found.

Users can ask questions such as:

* What is the difference between supervised and unsupervised learning?
* What are the most important AI model releases this month?
* What is Gemini 4 Carbon and what is it designed for?

The agent chooses its own tools and number of steps. The user only provides the question.

## 2. LLM & Framework

| Component | Role |
|---|---|
| Groq | Fast inference for the language model through `langchain-groq`. |
| `openai/gpt-oss-120b` (baseline) | Default model. Chooses tools, fills their inputs, and writes the report. |
| `openai/gpt-oss-20b`, `qwen/qwen3.8-27b` | Alternative models, selectable with one setting (`MODEL_CHOICE`). |
| LangChain | Provides the model wrapper and tool interfaces. |
| LangGraph | Runs the ReAct loop with `create_react_agent` and `ToolNode`. |
| Tavily, ArXiv, Wikipedia | Data sources behind the four tools. |

`build_agent()` validates the selected model against the models available to your API key and applies model-specific options, so switching models does not change the rest of the pipeline.

## 3. Agent Workflow

1. The agent receives the question and a system prompt that includes today's date and the research rules.
2. It breaks a broad question into focused queries and selects the most suitable tool.
3. The tool runs and its output is trimmed to a safe size before returning to the model.
4. After a web search, the prompt asks the agent to open a promising result with `read_web_sources` and check facts, dates, and figures.
5. It repeats until it has enough evidence, up to 40 steps.
6. It writes the final report: executive summary, key findings, limitations, and references.

The pattern is ReAct (Reasoning + Acting). Tool errors are returned to the model with `handle_tool_errors=True`, so it can retry or switch tools instead of failing the run.

## 4. Agent Tools

| Tool | Backend | Purpose |
|---|---|---|
| `web_search` | Tavily Search, advanced depth | Recent news, announcements, and official sources. |
| `arxiv_academic_search` | ArXiv | Scientific papers and preprints. |
| `wikipedia_search` | Wikipedia | Definitions, history, and background. |
| `read_web_sources` | Tavily Extract | Opens selected URLs and reads the page to verify claims. |

`read_web_sources` is the fourth tool added to the original three. Search results are short excerpts, so this tool lets the agent confirm information on the original page.

## 5. Search-Quality Improvements

| Improvement | What it does | How it is implemented |
|---|---|---|
| Date awareness | Resolves "this month" and "latest" to the correct period. | Current date is computed at runtime and injected into the system prompt. |
| Query expansion | Replaces one vague search with focused searches. | Prompt instructs the agent to split broad questions and add exact names and dates. |
| Source verification | Confirms facts on the original page. | Fourth tool plus a mandatory verification step in the prompt. |
| Evidence rules | Keeps reports grounded in retrieved material. | Cite only retrieved links, never invent titles, IDs, dates, or statistics, and mark unseen prices as "not stated". |
| Token-budget guard | Reduces the amount of retrieved text sent to the model. | Every tool output is truncated by a `limit_output` wrapper; web search returns the top three results. |
| Resilience | Retries supported API failures and limits the length of a run. | `max_retries=6`, tool-error handling, and a 40-step limit. |
| Clean output | Displays prices and reasoning-model output correctly. | Dollar signs are escaped and `<think>` blocks are removed from the report. |

## 6. Project Structure

| File | Purpose |
|---|---|
| `research_agent_workshop.ipynb` | Setup, tools, agent, demos, and model comparison. |
| `requirements.txt` | Python dependencies. |
| `.gitignore` | Keeps API keys and local files out of the repository. |

The notebook is organised in eight steps: install, API keys, model selection, tools, system prompt, agent, execution function, and demonstration.

## 7. Run the Notebook

**Google Colab (recommended)**

1. Open the notebook with the badge above.
2. In **Secrets**, add `GROQ_API_KEY` and `TAVILY_API_KEY` and enable notebook access.
3. Run the setup cells in Steps 1–7, then run one demo cell in Step 8.
4. To reproduce the model comparison, run the comparison cell in Step 8 with `RUN_COMPARISON = True`. It makes separate API calls for all three models.

**Local**

```bash
git clone https://github.com/mennaeldemerdash622/autonomous-research-agent.git
cd autonomous-research-agent
python -m pip install -r requirements.txt notebook
export GROQ_API_KEY="your-groq-key"
export TAVILY_API_KEY="your-tavily-key"
jupyter notebook research_agent_workshop.ipynb
```

Run a question, optionally choosing the model:

```python
report = run_research("What is Gemini 4 Carbon and what is it designed for?")
report = run_research("What is Gemini 4 Carbon and what is it designed for?", model_choice="qwen")
```

Each run prints the agent's tool calls and results, then displays the final report. API keys: [Groq Console](https://console.groq.com) and [Tavily](https://tavily.com).

## 8. Evaluation

All three models answered the same question: "What is Gemini 4 Carbon and what is it designed for?"

| | `gpt-oss-120b` | `gpt-oss-20b` | `qwen3.8-27b` |
|---|---|---|---|
| Tool calls | 2 (search, read) | 2 (search, read) | 3 (two searches, one read of two pages) |
| Pages read | Official announcement | Official announcement | Official announcement and one independent source |
| Report style | Structured table with source references | Concise feature and evidence table | Detailed sections with per-claim attribution |
| Runtime errors | None | None | None |

Each model was run once on the same question. The table describes those saved runs. The comparison does not measure accuracy or latency across a benchmark. Reports cite the sources the agent retrieved; for decisions that matter, open the linked sources and confirm key figures and dates. Free-tier APIs enforce per-minute token limits, so the comparison cell waits 60 seconds between models.

## 9. Future Work

* Return reports as structured JSON for programmatic use.
* Export reports to Markdown or PDF.
* Add conversation memory for follow-up questions.
* Add tracing and automated evaluation, for example with LangSmith.
* Add further tools such as a PDF reader or a news API.
