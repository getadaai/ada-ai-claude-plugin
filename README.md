# ADA AI for Claude

Give a goal to a team of AI specialists without leaving Claude. ADA AI plans the work, assigns the right specialists, reviews each step and returns one report that you can keep working on in Claude.

## What you can do

- **Start a team task:** "Ask ADA AI to prepare a launch plan for my new coffee subscription."
- **Ask one specialist:** "Have the ADA AI copywriter write three subject lines for this email."
- **Read a finished report:** "Check the ADA AI task you just started and bring me the report when it is ready."

## Setup

1. Install the plugin. In Claude Code: `/plugin install getadaai --marketplace getadaai/ada-ai-claude-plugin`
2. Sign in to your ADA AI account when Claude asks, and choose what Claude may do. You can create a free account at https://getadaai.com.
3. Ask for a team task or a specialist.

Tasks and specialist runs count towards the allowance of your ADA AI plan.

## What it connects to and what it sends

The plugin contains two skills and one remote MCP server, `https://api.getadaai.com/api/v1/mcp`. It runs no local programs, scripts or hooks. When a tool is used, the text you give it (the goal, the prompt, the context and the chosen brand) is sent to ADA AI over HTTPS and processed under your ADA AI account. Sign-in uses OAuth, so the plugin holds no password or key.

- Documentation: https://getadaai.com/developers/mcp
- Privacy: https://getadaai.com/privacy
- Terms: https://getadaai.com/terms
