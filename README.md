# AI Agents — Concept → Prototype → Production

This repository documents my learning and hands-on work in building **AI Agents**, focusing on how to move from:

**Concept → Prototype → Production**

The goal is not only to build agents that “work”, but agents that are **reliable, controllable, and scalable** in real-world systems.

---

## Table of Contents

1. [What is an AI Agent?](#what-is-an-ai-agent)
2. [Core Building Blocks](#core-building-blocks)
3. [When to Use Agents](#when-to-use-agents)
4. [Spectrum of Agency](#spectrum-of-agency)
5. [Crews and Flows](#crews-and-flows)
6. [How Agents Think and Act (ReAct Loop)](#how-agents-think-and-act-react-loop)
7. [Production Controls: Memory, Guardrails, Hooks](#production-controls-memory-guardrails-hooks)
8. [Agent Memory and Knowledge](#agent-memory-and-knowledge)
9. [Guardrails and Structured Output](#guardrails-and-structured-output)
10. [Execution Hooks](#execution-hooks)
11. [Tools in Agents](#tools-in-agents)
12. [Model Context Protocol (MCP)](#model-context-protocol-mcp)
13. [Multi-Agent Systems](#multi-agent-systems)
14. [Agent-to-Agent (A2A) Protocol](#agent-to-agent-a2a-protocol)
15. [Orchestrating Agents with Flows](#orchestrating-agents-with-flows)
16. [Reliability Tactics (Production Checklist)](#reliability-tactics-production-checklist)
17. [Monitoring, Security, and Compliance](#monitoring-security-and-compliance)
18. [CI/CD for Agents](#cicd-for-agents)

---

## What is an AI Agent?

An **AI Agent** is an AI system that can **decide what to do next** to achieve a goal.

Unlike a normal LLM chatbot, an agent can:

- break a goal into steps
- choose actions dynamically
- use tools (APIs, database, browser, code)
- remember context
- iterate until the task is complete

**Simple idea:**

- **LLM** = creates content
- **Agent** = creates + decides + takes action

---

## Core Building Blocks

Most agent systems are made from:

- **LLM** (the reasoning engine)
- **Task** (what needs to be done)
- **Tools** (actions the agent can perform)
- **Memory** (short-term + long-term)
- **Guardrails** (safety + correctness rules)
- **Flows** (orchestration logic)

---

## When to Use Agents

Agents are most useful when work is:

- **multi-step**
- requires tool usage
- needs decision-making logic
- needs verification and refinement

### Complexity vs Precision

| Complexity | Precision | Best Approach                   |
| ---------- | --------- | ------------------------------- |
| High       | High      | AI Agents / Multi-agent systems |
| High       | Low       | Exploration / Ideation          |
| Low        | High      | Traditional automation          |
| Low        | Low       | Simple LLM response             |

---

## Spectrum of Agency

Agency means how much freedom the system has to make decisions:

```
LLM  →  Agent  →  Crew
(low agency)          (high agency)
```

- **LLM**: answer from prompt only
- **Agent**: plan + tool use + execution
- **Crew**: multiple agents collaborating with shared tasks and memory

---

## Crews and Flows

### Crew

A **Crew** is one or more agents working together using:

- tools
- tasks
- memory
- role-based coordination

### Flow

A **Flow** is orchestration logic that runs tasks in a controlled structure:

- step-by-step execution
- branching logic based on results
- shared state between steps

---

## How Agents Think and Act (ReAct Loop)

A common agent execution pattern is **ReAct** (Reason + Act):

```
Plan → Thought → Action → Observation → Answer → Reflection
```

Why this is useful:

- agent works step-by-step
- tool results update decisions
- supports debugging and reliability

---

## Production Controls: Memory, Guardrails, Hooks

LLMs are **probabilistic** (not fully predictable).
Production agents need control systems to behave reliably.

The 3 key controls are:

✅ **Memory**
✅ **Guardrails**
✅ **Hooks**

These make agent behavior more stable and repeatable.

---

## Agent Memory and Knowledge

### Agentic Memory

Memory helps agents stay consistent over time.

**Types of memory:**

- **Short-term memory**: session context + intermediate steps
- **Long-term memory**: saved preferences + repeated patterns
- **Entity memory**: facts about people, companies, systems

Example operation:

- `crew.reset_memory` (clear memory when needed)

### Agentic Knowledge

Knowledge is grounding data like:

- documents
- databases
- structured records
- retrieval (RAG)

**Best systems use both:**

- memory for continuity
- knowledge for correctness

---

## Guardrails and Structured Output

Guardrails reduce risk and improve correctness.

### Deterministic vs Probabilistic Guardrails

**Deterministic (hard rules):**

- schema validation
- tool access restrictions
- format enforcement
- length limits

**Probabilistic (LLM-based judgment):**

- “LLM as a judge”
- safety and relevance checks

### Best Practice

✅ Use **both**:

- **Code guardrails** for strict rules
- **LLM guardrails** for quality checks

---

## Enforcing Structured Output

Production systems require predictable output.

✅ Common method:

- **Structured Output + Pydantic validation**
- strict JSON formatting
- retry if validation fails

This reduces parsing errors and enables automation pipelines.

---

## Execution Hooks

Hooks give control before and after steps run.

### Hook Architecture

```
Hooks (Before) ↔ ReAct Loop → Agent → Agent → Agent → Hooks (After)
```

Hooks are used to:

- inject missing context
- validate tool calls
- log observations and actions
- apply compliance and safety checks
- enforce output formatting

---

## Tools in Agents

Tools allow agents to access external resources and execute actions.

### Examples of Tools

- web browsing + scraping
- file & folder operations
- database queries
- code execution
- external APIs

### Key Notes

- too many tools can reduce agent performance
- tool error handling matters
- caching improves reliability
- rate limiting must be handled

### Custom Tool Example

```python
from crewai_tools import tool

@tool("my_custom_tool")
def my_custom_tool(input_text: str) -> str:
    return f"Processed: {input_text}"
```

---

## Model Context Protocol (MCP)

### Why MCP Exists

Without MCP, tool integrations become messy:

- everyone exposes tools differently
- each integration needs a custom adapter
- tools are hard to share across agents

### What is MCP?

MCP is an **open protocol** for:

- tools
- resources
- prompts

Architecture:

```
Agent → MCP Client → MCP Server → Tool
```

### Scaling Advantage

- Without MCP: **M × N connections**
- With MCP: **M + N connections**

MCP helps standardize tool access across frameworks and teams.

---

## Multi-Agent Systems

A multi-agent system is a set of agents with:

- different roles
- shared goal
- coordinated execution

### Why Multi-Agent?

✅ Specialists > Generalists
Specialized agents usually deliver more precise outputs.

### Agent Setup Example

An agent typically includes:

- role
- goal
- backstory
- model (LLM)
- tools + memory

---

## Process Types (Coordination Models)

Common multi-agent orchestration strategies:

- **Sequential process**
- **Parallel process**
- **Hierarchical process**
- **Hybrid process**

Memory often supports coordination:

- short-term memory
- long-term memory
- entity memory

### Common Issues

1. Redundant work (agents repeat same tasks)
2. Slow serial chains (too many dependent steps)

---

## Agent-to-Agent (A2A) Protocol

A2A is an open standard for **agent communication** across vendors/frameworks.

Key benefits:

- simplicity
- standardization
- security

### A2A Components

- Agent Card
- Task
- Message
- Artifact

### A2A vs MCP

They solve different problems:

- **MCP** = agent ↔ tools
- **A2A** = agent ↔ agent

They are complementary, not competing.

---

## Orchestrating Agents with Flows

Flows are a modular orchestration layer connecting:

- LLMs
- code
- agents (memory + guardrails)
- crews (hooks + coordination)

### Opt-in Agency Model

Use only as much agency as needed:

> “What is the minimum agency required for this use case?”

### Building Blocks of a Flow

- `@start`
- `@listen`
- `@router`

CLI examples:

```bash
crewai flow plot
crewai create flow deep_research
```

---

## Adding State to Flows

State provides shared context across steps:

- during execution
- after execution

### Persistent State

Persistent state enables:

- pause and resume
- failure recovery
- long-running flows

Persistence options:

- class-level persistence
- method-level persistence

---

## Reliability Tactics (Production Checklist)

To make agents reliable:

✅ Flows
✅ Guardrails
✅ Reasoning mode
✅ Human-in-the-loop oversight
✅ Testing + validation sets
✅ Training and improvement cycles
✅ Structured output

### Helpful Options

Reasoning:

- `reasoning=True`

Training:

```bash
crewai train
```

Safe code execution:

- `code_execution_tool=True`
- `code_execution_mode="safe"`

---

## Monitoring, Security, and Compliance

Building agents you can trust requires:

- debug-ability
- quality monitoring
- data governance
- PII protection
- prompt injection protection
- secure code generation

Tracing example:

- `verbose=True`
- `tracing=True`

---

## CI/CD for Agents

Production agent development should support:

- switching models safely
- controlled rollouts
- regression testing
- continuous monitoring

Recommended process:

1. map the workflow
2. build version 1
3. create a validation set
4. implement guardrails
5. monitor continuously and improve
