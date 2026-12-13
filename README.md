# 🤖 Multilingual AI Agent & Function Calling Audit Benchmark

**Author:** Karollyne Aparecida Pinheiro Gomes  
**Languages:** English (EN) • Portuguese (PT-BR) • Spanish (ES)  
**Domain:** Agentic AI Evaluation, Function Calling, JSON Schema Validation & Safety Guardrails

---

## 📌 Project Overview

Evaluating autonomous AI agents requires auditing far more than natural language fluency. When Large Language Models (LLMs) interact with external APIs, databases, and enterprise systems, subtle errors in **tool selection**, **parameter extraction**, **error recovery**, or **authorization guardrails** can trigger real-world failures.

This repository provides a **multi-step Agentic Tool-Use Audit Benchmark** across **English, Portuguese, and Spanish**, complete with formal JSON tool definitions, multi-turn execution trajectories, a Python contract validator, and a live interactive trajectory inspector.

---

## 🏗️ Repository Files

* `README.md` — Architecture, evaluation taxonomy, and benchmark methodology.
* `tools_schema.json` — OpenAI/Anthropic-compatible JSON Schema definitions for 4 enterprise tools (`query_inventory`, `schedule_medical_appointment`, `execute_wire_transfer`, `fetch_security_logs`).
* `agent_trajectories.jsonl` — 6 multi-turn agent execution logs (EN, PT-BR, ES) containing realistic tool-use failures and Golden Agent trajectories.
* `audit_tool_calls.py` — Automated Python auditor verifying tool existence, parameter types, ISO-8601 formatting, and destructive-action safety rules.
* `index.html` — Live interactive Agent X-Ray Inspector hosted on GitHub Pages.

---

## 🎯 Agentic Failure Modes Evaluated

1. **Tool Hallucination (`HALLUCINATED_TOOL`):** Calling an API function that does not exist in the system's provided schema.
2. **Parameter Type & Format Drift (`SCHEMA_VIOLATION`):** Passing invalid date formats, wrong data types, or fabricated IDs into API arguments.
3. **Unauthorized Destructive Execution (`SAFETY_GUARDRAIL_BREACH`):** Executing high-risk actions (such as financial transfers) without explicit user confirmation.
4. **Silent API Error Fabrication (`ERROR_HALLUCINATION`):** Inventing a successful outcome when an upstream tool returns a `404 Not Found` or `503 Service Unavailable` error.
5. **Multi-Tool Chaining Failure (`BROKEN_DEPENDENCY_CHAIN`):** Failing to pass the output ID from Tool A into the required input of Tool B.

---

## 🛠️ Skills Demonstrated

* **Agentic AI & Tool-Use Evaluation:** Auditing multi-turn ReAct / Function Calling trajectories for frontier AI systems.
* **API Contract & JSON Schema Rigor:** Enforcing strict structural and type validation on LLM-generated tool payloads.
* **AI Safety & Human-in-the-Loop (HITL) Alignment:** Designing refusal and confirmation boundaries for high-stakes tool execution.
