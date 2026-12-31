# 🔌 Model Context Protocol (MCP), Skills & Tool Interfaces

> Open standards and frameworks for connecting AI assistants to external data, tools, APIs, and agent skills.

---

## Model Context Protocol (MCP)

MCP is an open standard by Anthropic for securely connecting AI assistants to external tools and data sources using a client-server protocol.

| Resource | Description |
|---|---|
| [MCP Official Docs](https://modelcontextprotocol.io/) | The official specification and documentation for Model Context Protocol |
| [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) | Official TypeScript SDK to build MCP servers and clients |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | Official Python SDK to build MCP servers and clients |
| [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) | Community-curated directory of MCP server implementations |

## MCP Server Implementations

| Server | Connects To |
|---|---|
| [MCP GitHub](https://github.com/modelcontextprotocol/servers/tree/main/src/github) | GitHub repos, issues, PRs, and code search |
| [MCP Filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) | Local filesystem read/write access |
| [MCP Postgres](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) | PostgreSQL database querying |
| [MCP Brave Search](https://github.com/modelcontextprotocol/servers/tree/main/src/brave-search) | Brave Search API for real-time web results |
| [MCP Puppeteer](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer) | Browser automation and web scraping |
| [MCP Slack](https://github.com/modelcontextprotocol/servers/tree/main/src/slack) | Slack workspace messaging and channel history |
| [Lead Scorer MCP](https://lead-scorer.com/docs/mcp) | OAuth-connected B2B marketing and sales workspace for market monitoring, LinkedIn scheduling, prospect qualification, and opportunity tracking |
| [AutoCat MCP](https://github.com/ij8055563-wq/Autocat-mec) | Solana token risk data from free public sources: RugCheck score, risk flags, mint and freeze authority, LP lock, top holder, Token-2022 transfer fee, price and liquidity, plus decoded Solana error fixes; read-only, no wallet or API key |
| [Health Vietnam MCP](https://github.com/healthvietnam/healthvietnam.com/tree/main/mcp) | Zero-auth Streamable HTTP Remote MCP exposing medical search, knowledge-graph, and clinical calculation tools, alongside SKILL.md skills and multilingual references |
| [MartLLM MCP](https://martllm.com/docs/mcp?ref=agent:ai-tools-nh) | Video, picture, music and speech models from one prepaid key: price a request before it runs, start it and get the file, over Streamable HTTP with OAuth sign-in (`https://api.martllm.com/mcp/connect`); a keyless price catalog at `https://api.martllm.com/mcp/public` |
| [Zipline MCP](https://zipline.fast/docs/mcp) | GitHub Actions runs on Zipline runners: job logs, reruns, cancels, and costs, over Streamable HTTP with GitHub sign-in |
| [mcp-web-automation](https://github.com/nazmulhasan77/mcp-web-automation) | TypeScript &amp; Playwright MCP server (40 tools) for live browser automation, web scraping, table extraction, form filling, file/Google Drive upload &amp; download, iframe &amp; multi-tab control, network capture, PDF export, and cookies, with `auto-form-fill` &amp; `facebook-post` skills ([Docs](https://nazmulhasan77.github.io/mcp-web-automation/)) |

## Agent Skill & Orchestration Frameworks

| Tool | Description | Open Source |
|---|---|---|
| [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/overview/) | Microsoft's SDK for orchestrating AI agents with pluggable skills and memory | ✅ Yes |
| [LangChain Tools](https://python.langchain.com/docs/integrations/tools/) | Pre-built tool and function-calling wrappers for LLM agents | ✅ Yes |
| [ToolLLM / ToolBench](https://github.com/OpenBMB/ToolBench) | Framework and benchmark for evaluating LLMs on 16,000+ real REST APIs | ✅ Yes |
| [Gorilla LLM](https://gorilla.cs.berkeley.edu/) | LLM fine-tuned to call APIs correctly from HuggingFace, TensorFlow Hub, Torch Hub | ✅ Yes |

## Function Calling & Structured Outputs

| Tool | Description |
|---|---|
| [Instructor](https://python.useinstructor.com/) | Structured output extraction from LLMs using Pydantic models |
| [Outlines](https://github.com/outlines-dev/outlines) | Structured text generation library — JSON, regex, and grammar-guided output |
| [Guidance](https://github.com/guidance-ai/guidance) | Microsoft's language for controlling LLMs with interleaved generation and logic |

---

## Resources

- [MCP Community Forum](https://github.com/modelcontextprotocol/servers/discussions) – Discussions and community MCP server showcases
- [Function Calling Cookbook](https://cookbook.openai.com/examples/how_to_call_functions_with_chat_models) – OpenAI's guide to function calling patterns
