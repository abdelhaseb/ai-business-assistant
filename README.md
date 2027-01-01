# AI Business Assistant

Structure for a ChatGPT / Claude Project assistant trained on a business knowledge base: products, policies, FAQs, tone and escalation rules.

## Layout
- `knowledge/` — product catalog, policies, FAQ (your real files go here, never secrets)
- `prompts/system-prompt.md` — assistant instructions
- `prompts/escalation.md` — when to hand over to a human

## Setup
1. Create a ChatGPT or Claude Project.
2. Upload knowledge files.
3. Paste the system prompt, test with real customer questions, fix gaps in knowledge first.
