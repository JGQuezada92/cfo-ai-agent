# Workflows

This folder contains n8n workflow JSON exports.

## Current Workflows

| Workflow | Description | Status |
|----------|-------------|--------|
| `LLM-Gemini.json` | Sub-workflow for Gemini API calls | ✅ Active |
| `LLM-Claude.json` | Sub-workflow for Claude API calls | ✅ Active |
| `Model-Router.json` | Routes requests based on ACTIVE_MODEL | ✅ Active |
| `Test-Model-Router.json` | Test workflow for validation | ✅ Active |

## How to Export from n8n

1. Open the workflow in n8n
2. Click the ⋮ (three dots) menu
3. Select "Download"
4. Save to this folder with the appropriate name

## How to Import to n8n

1. In n8n, go to Workflows
2. Click "Add Workflow" → "Import from File"
3. Select the JSON file
4. Configure credentials as needed
5. Save and activate

## Naming Convention

- Use PascalCase with hyphens: `LLM-Gemini.json`
- Include version for major changes: `Model-Router-v2.json`

## After Importing

Remember to:
1. Select/create credentials for AI nodes
2. Select sub-workflows in Execute Workflow nodes
3. Verify all connections are intact
4. Test before activating
