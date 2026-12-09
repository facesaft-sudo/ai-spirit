<p align="center"><img src="assets/logo.png" alt="AI Spirit" width="140"></p>

# AI Spirit – connector for Claude, ChatGPT and Gemini CLI

[![Glama](https://img.shields.io/badge/Glama-listing-blue)](https://glama.ai/mcp/connectors/com.get-ai-spirit.relay/ai-spirit)

AI Spirit is a closed-source assistant for Windows (free beta). It keeps your notes, documents and read-only mail in a **local vault on your PC**, finds files, drafts replies and can operate the PC; risky actions (send, pay, sign in) need your OK.

This repository only holds the connector config files (`.mcp.json`, `gemini-extension.json`). It contains no Spirit software and no data.

[![AI Spirit with Claude](docs/demo.jpg)](https://get-ai-spirit.com/mit-claude/)

## Your data
Your notes stay on your PC. Questions you ask a cloud AI go to the provider you choose. Connector traffic is plain HTTPS through our relay (`relay.get-ai-spirit.com`; it stores no content) and is not end-to-end encrypted; phone traffic is end-to-end encrypted for newly paired phones.

## Connect Claude
1. Install AI Spirit on your Windows PC: https://get-ai-spirit.com
2. In the app open **Account & Connections > Connect with Claude or ChatGPT** and copy the one-time code (valid 10 minutes).
3. In claude.ai go to Settings > Connectors > Add custom connector, enter `https://relay.get-ai-spirit.com/mcp`, and type the code on the AI Spirit sign-in page.

Gemini CLI: `gemini extensions install https://github.com/facesaft-sudo/ai-spirit`

Your PC must be on and Spirit running. Disconnect any time under **My devices** in the app.

## The 5 connector tools
- **Status** – check that your Spirit is reachable
- **Search** – search notes and files you shared with Spirit
- **Read** – read one note or file
- **Knowledge map** – explore connections between your notes
- **Save draft** – put a new draft in your Spirit work folder

## What it never does
Through this connector the AI cannot delete anything, spend money, buy things, control your PC or phone, open programs or websites, or generate images, video or audio.

## Limits
Free beta, Windows only, no external security audit yet. Your PC must be on for the connector to work. Answers can be wrong: it is an AI agent and will make mistakes.

## Links
- Setup guide and demo (English and German): https://get-ai-spirit.com/mit-claude/
- Glama listing: https://glama.ai/mcp/connectors/com.get-ai-spirit.relay/ai-spirit
- Privacy: https://relay.get-ai-spirit.com/privacy · Terms: https://relay.get-ai-spirit.com/terms
- Help: https://relay.get-ai-spirit.com/support · support@get-ai-spirit.com
