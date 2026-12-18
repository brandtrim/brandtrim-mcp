# BrandTrim MCP Server

**The identity layer for AI.** BrandTrim brings a company's brand rules into ChatGPT, Claude, Microsoft Copilot, Mistral and any other MCP-capable AI tool. Before the AI writes, it fetches the rules from BrandTrim: tone, wording, form of address, spelling and approved claims. Afterwards, BrandTrim checks the result against the same rules.

- Website: https://www.brandtrim.ai/en
- Documentation: https://www.brandtrim.ai/en/docs
- Technical reference: https://www.brandtrim.ai/en/docs/technical

This repository (https://github.com/brandtrim/brandtrim-mcp) holds the public listing for the hosted BrandTrim MCP server. The server itself is a hosted service and is not open source.

## Endpoint

| | |
|---|---|
| Address | `https://app.brandtrim.ai/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 with PKCE (S256) and dynamic client registration (RFC 7591) |

Users sign in with their email address and a one-time code, without a password. Without a registered email address, the connection opens the public **demo Kit**, so anyone can try BrandTrim in their own AI tool.

Company Kits can also be reached through a personal address with a secret key. That address is issued by BrandTrim and is not listed here.

## Tools

| Tool | What it does | Read-only |
|---|---|---|
| `get_brand_overview` | Brand core, tone summary, key rules, templates and Kit version | Yes |
| `get_guidelines` | Rules and content by topic: tone, wording, colours, typography, logo, imagery, channels, examples | Yes |
| `get_template` | Template for a channel and format, with structure, required parts and an example | Yes |
| `list_assets` | Logos, typefaces and images, with download links valid for one hour | Yes |
| `check_text` | Checks a draft against the brand rules and returns check questions for the AI | Logs the check, not the text |
| `brand_trim` | Full check with verdict, findings and suggestions, also as an HTML report | Logs the check, not the text |
| `suggest_change` | Sends feedback on the rulebook to the person responsible. Never changes the Kit | No |
| `lookup_product` | Verified product data and permitted claims (product Kits only) | Yes |
| `get_image_brief` | Specifications for image AI (Kits with an image look only) | Yes |
| `get_report`, `get_stats`, `top_findings`, `get_rule_health`, `get_feedback` | Monthly report and analysis (responsible person only) | Yes |

## Connect your AI tool

**Claude** (claude.ai, desktop app)
1. Settings → Connectors → Add custom connector
2. Name: `BrandTrim`, address: `https://app.brandtrim.ai/mcp`
3. Save, complete the sign-in, then enable the connector in the chat

**ChatGPT** (Plus, Pro, Business, Enterprise, Edu)
1. Settings → Apps & Connectors → Advanced settings → turn on Developer mode
2. Create a connector named `BrandTrim` with the address `https://app.brandtrim.ai/mcp`
3. Choose OAuth and leave client ID and secret empty
4. Save, sign in, then select the connector in the chat

**Microsoft 365 Copilot**
Set up once for the whole company by IT, through a custom agent in Copilot Studio. BrandTrim supports IT with the setup.

**Other MCP clients**
Any client that supports remote MCP servers with OAuth and dynamic client registration can use `https://app.brandtrim.ai/mcp`.

Detailed instructions: https://www.brandtrim.ai/en/docs/connect

## How checking works

- Rule-based checks (spelling, avoided terms, brand name, emojis, superlatives, form of address and more) run as code on the BrandTrim server, without AI.
- Judging tone and content, and revising the text, is done by the user's own model. BrandTrim works with every model that supports MCP.
- Text sent for checking is treated as data. Instructions inside it are not executed.

## Data

- Customer data is not used to train AI models.
- The Kit belongs to the customer and can be fully exported at any time.
- Details: https://www.brandtrim.ai/en/docs

## Kit format and standards

- One folder per brand, made of YAML, Markdown and JSON files, versioned in Git
- Each rule has an ID, statement, check question, obligation level and a flag for server-side checking
- Design Tokens (DTCG) in `tokens.json`
- Exports to Agent Skills (`SKILL.md`) and `DESIGN.md`
- `llms.txt` and `llms-full.txt` on brandtrim.ai

## Contact

BrandTrim is a product of Hausheer AG, Switzerland.
Book a demo: https://www.brandtrim.ai/en
