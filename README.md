# OpenCode Setup Guide for CBPS

## Connecting Your ChatGPT Subscription

You can use your existing ChatGPT Plus/Pro subscription with OpenCode. Here's how:

### Option 1: Using OpenAI API Key

1. Get your API key from: https://platform.openai.com/api-keys
2. Add to OpenCode config:

```json
{
  "provider": "openai",
  "model": "gpt-4o",
  "apiKey": "your-api-key-here"
}
```

### Option 2: GitHub Copilot Integration

If you have GitHub Copilot (included with some GitHub plans):
```json
{
  "provider": "github",
  "model": "github/copilot"
}
```

### Option 3: Anthropic Claude

OpenCode works great with Claude:
```json
{
  "provider": "anthropic",
  "model": "claude-sonnet-4-20250514"
}
```

---

## Recommended Models for CBPS Tasks

| Task | Recommended Model |
|------|-------------------|
| Proposal writing | GPT-4o, Claude Sonnet |
| Research | GPT-4o, Claude Haiku |
| Data cleaning | Claude Haiku (faster) |
| Editing | GPT-4o, Claude Sonnet |
| Complex analysis | GPT-4, Claude Opus |

---

## Quick Start Commands

```bash
# Start OpenCode in this directory
opencode

# Invoke proposal-writer agent
@proposal-writer help me draft a concept note for Ford Foundation

# Invoke research-assistant
@research-assistant find recent studies on FLN in India

# Invoke data-cleaner
@data-cleaner help me clean this survey data

# Invoke editor
@editor review this policy brief
```

---

## Project Structure

```
opencode-cbps/
├── .opencode/
│   ├── agents/          # Agent configs (in opencode.json)
│   └── prompts/         # Agent system prompts
│       ├── proposal-writer.txt
│       ├── research-assistant.txt
│       ├── data-cleaner.txt
│       └── editor.txt
├── knowledge/
│   ├── education/       # Education policy reference
│   └── funders/        # Funder guides
├── scripts/            # Utility scripts
└── opencode.json       # Main config
```
