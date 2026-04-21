# multi-agent-shopping-assistant

Practice project on LLM agents: a tool-calling shopping assistant, a memory-based shopping agent, and a multi-agent system for product search, analysis, ranking, and cart actions.

## Overview

This repository contains a notebook-based project focused on practical agent design for e-commerce workflows. The project simulates an AI shopping assistant that can:

- search a product catalog with tools;
- add products to a shopping cart;
- remember user preferences across turns and sessions;
- coordinate several specialized agents to retrieve, analyze, rank, and select products.

The implementation is built as a compact agent practice project rather than a large production system, but it covers several core ideas behind modern LLM agents: tool use, ReAct loops, memory, orchestration, and role-based multi-agent design.

## What the project does

The notebook implements three increasingly advanced agent setups.

### 1. Tool-calling shopping agent

The first part builds a `ReAct`-style shopping agent that:

- receives a user request;
- calls an LLM with tool schemas;
- decides when to use tools;
- executes tool calls in a loop;
- updates the shopping state with search results and cart changes;
- returns a final natural-language answer when no more tools are needed.

Available tools in this stage:

- `search_products(...)`
- `add_to_cart(...)`

This gives a simple but realistic example of tool-driven agent behavior.

### 2. Memory agent

The second part extends the shopping agent with memory.

It combines two kinds of memory:

- short-term memory: conversation history from previous turns;
- long-term memory: saved user profile in `JSON`.

The memory agent can:

- store preferences like preferred brand, budget, category, or user name;
- reuse those preferences in later turns;
- remember previous search results through conversation history;
- continue a multi-turn shopping flow without losing context.

This turns a stateless assistant into a more personalized shopping agent.

### 3. Multi-agent shopping system

The third part implements a role-based multi-agent workflow.

Instead of having one agent do everything, the system separates responsibilities into specialized agents:

- `RetrieverAgent` — finds candidate products using tools;
- `ProsAgent` — writes concise advantages for each candidate;
- `ConsAgent` — writes concise disadvantages for each candidate;
- `RankerAgent` — picks the best product using deterministic logic;
- `CoordinatorAgent` — orchestrates the full pipeline and optionally adds the best product to cart.

This stage demonstrates how a larger task can be decomposed into smaller agent roles with a shared context object.

## Architecture

```mermaid
flowchart TD
    A[User request] --> B[Shopping state]
    A --> C[LLM]
    C --> D[Tool calling loop]
    D --> E[search_products]
    D --> F[add_to_cart]
    E --> B
    F --> B

    A --> G[Memory agent]
    G --> H[Short-term history]
    G --> I[Long-term profile JSON]

    A --> J[CoordinatorAgent]
    J --> K[RetrieverAgent]
    K --> L[Candidates]
    L --> M[ProsAgent]
    L --> N[ConsAgent]
    M --> O[Shared AgentContext]
    N --> O
    O --> P[RankerAgent]
    P --> Q[Best product]
    Q --> R[Optional cart action]
    R --> S[Final response]
```

## Core components

The notebook relies on a few key ideas and abstractions.

### Product catalog and tools

A fixed product catalog is used as the environment. The agent interacts with it only through tool interfaces, not by directly inventing answers.

Main operations:

- product retrieval with filters such as query, category, brand, price, and sorting;
- cart manipulation by product identifier.

### Shared shopping state

The project keeps a structured state that stores things like:

- the latest search results;
- current shopping cart contents.

This makes the agent behavior traceable and testable.

### Tool tracer

A tracer is used to record which tools or agent actions were called. This helps verify that the system is not just producing plausible text, but is actually using the expected workflow.

### Agent context

The multi-agent stage uses a shared `AgentContext` object to pass information between agents, such as:

- original query;
- candidates;
- pros and cons;
- budget extracted from the request;
- best selected product.

## Tech stack

The notebook uses:

- `Python`
- `LangChain Core`
- `langchain-openai`
- tool-calling / function-calling style interaction
- `Yandex Cloud` chat model endpoint
- notebook-based experimentation and open tests

## Why this project is useful

This repository is a strong practice case for understanding how agent systems evolve step by step.

It demonstrates:

- how to wrap a model with tools;
- how to implement a simple `ReAct` loop;
- how to add memory without overcomplicating the system;
- how to split a complex workflow into multiple agents;
- how to keep agent behavior testable through explicit state and tracing.

In other words, this is not just a toy chat demo. It is a compact educational project on practical agent design patterns.

## Repository structure

```text
multi-agent-shopping-assistant/
├── README.md
└── Agent_code.ipynb
```

## Main file

- [Agent_code.ipynb](/Users/kite/multi-agent-shopping-assistant/Agent_code.ipynb) — the full notebook with template setup, implementation, and open examples for all three tasks.

## What is implemented inside the notebook

The notebook includes:

- tool schema generation from Python function docstrings;
- a shopping agent with iterative tool use;
- profile loading and saving through JSON memory;
- multi-turn history-aware behavior;
- a multi-agent orchestration pattern for retrieval, qualitative analysis, ranking, and cart action;
- open example tests that validate the expected behavior.

## Example capabilities

With the implemented logic, the system can handle requests such as:

- finding wireless headphones under a given budget;
- selecting and adding the cheapest matching mouse to cart;
- remembering the user's preferred brand and budget;
- answering profile-related questions in a later session;
- comparing product pros and cons before selecting the best option;
- ranking candidates under price constraints.

## Project type

This is best understood as:

- an agent practice project;
- a notebook-based mini-system for e-commerce workflows;
- a portfolio piece showing progression from single-agent tool use to memory and multi-agent orchestration.

## Future improvements

If this project is later expanded into a full repository, natural next steps would be:

1. move notebook logic into `src/` modules;
2. add a small `requirements.txt` or `pyproject.toml`;
3. separate tools, memory, and agents into standalone files;
4. add unit tests for ranking, profile updates, and tool execution;
5. replace the toy catalog with an external data source or API.
