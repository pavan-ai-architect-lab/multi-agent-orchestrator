# Multi-Agent Orchestrator

A modular framework for building, coordinating, and evaluating multi-agent AI workflows with structured tool calling, persistent state, and deterministic guardrails.

## Key Capabilities
- **Role-Based Agent Routing:** Delegate subtasks across planner, researcher, coder, and verifier agents.
- **Deterministic Guardrails:** Schema validation and verification checks around LLM outputs before execution.
- **Pluggable Model Backends:** Seamlessly switch between local models (Ollama) and cloud APIs.

## Architecture Overview
```text
[User Task] ──▶ [Planner Agent] ──▶ [Worker Agents + Tools] ──▶ [Verifier] ──▶ [Final Output]
```

## Roadmap
- [ ] Add structured JSON tool-calling loop
- [ ] Implement short-term & vector memory adapters
- [ ] Add execution tracing and latency benchmarks
