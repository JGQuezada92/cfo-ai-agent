# CFO-Level AI Financial Analyst

A model-agnostic agentic system for financial analysis built with n8n.

## Project Overview

This system provides CFO-level financial analysis capabilities using a swappable LLM architecture. Change one variable to switch between Gemini and Claude - no code changes required.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ANY AGENT WORKFLOW                       │
│         (Intern, Associate, Senior, Executive)              │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                    MODEL ROUTER                             │
│              (checks ACTIVE_MODEL variable)                 │
└─────────────────────┬───────────────────────────────────────┘
                      │
         ┌────────────┴────────────┐
         ▼                         ▼
┌─────────────────┐       ┌─────────────────┐
│   LLM - Gemini  │       │   LLM - Claude  │
└─────────────────┘       └─────────────────┘
```

## Project Structure

```
cfo-ai-agent/
├── workflows/           # n8n workflow JSON files
│   ├── LLM-Gemini.json
│   ├── LLM-Claude.json
│   ├── Model-Router.json
│   └── Test-Model-Router.json
├── prompts/             # System prompts for agents
│   ├── ANALYST_SYS.md
│   ├── REFLECT_SYS.md
│   └── JUDGE_SYS.md
├── test-cases/          # Golden dataset for evaluation
│   └── golden-dataset.csv
├── evaluation/          # Evaluation results
│   └── results/
├── config/              # Configuration files
│   └── llm-config.json
├── docs/                # Documentation
│   └── model-swap-checklist.md
└── README.md
```

## Setup

### Prerequisites

- n8n Cloud account (or self-hosted instance)
- Gemini API key
- Claude API key

### n8n Variables Required

Set these in Settings → Variables:

| Variable | Value | Description |
|----------|-------|-------------|
| `ACTIVE_MODEL` | `gemini` or `claude` | Controls which LLM is used |

### n8n Credentials Required

| Credential Name | Type |
|----------------|------|
| `Google Gemini API` | Google Gemini (PaLM) API |
| `Anthropic Claude API` | Anthropic API |

## Usage

### Switching Models

1. Go to n8n Settings → Variables
2. Change `ACTIVE_MODEL` to `gemini` or `claude`
3. All workflows automatically use the new model

### Testing

1. Open "Test - Model Router" workflow
2. Click "Test Workflow"
3. Verify output shows correct `model_used`

## Implementation Phases

- [x] **Phase 1:** Foundation - Model Router Architecture
- [ ] **Phase 2:** The Intern Agent - Basic Financial Analysis
- [ ] **Phase 3:** The Associate Agent - Tool Use (SEC EDGAR, Calculator)
- [ ] **Phase 4:** The Senior Analyst - Reflection Loop
- [ ] **Phase 5:** Evaluation Machine - LLM-as-a-Judge
- [ ] **Phase 6:** The Executive Team - Multi-Agent System

## Current Status

**Phase 1 Complete ✅**

Working components:
- LLM - Gemini sub-workflow
- LLM - Claude sub-workflow
- Model Router with variable-based switching
- Test workflow for validation

## License

Private - Internal Use Only
