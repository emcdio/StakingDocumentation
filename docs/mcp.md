---
title: "Using MCP to Read API Docs"
slug: mcp
---

# Using MCP to Read API Docs

Read the EMCD API documentation using our MCP server



The EMCD Model Context Protocol (MCP) server connects AI-powered coding tools like Cursor or Claude Code to EMCD’s API documentation, giving LLMs context for the entire API documentation. This enables developers to easily explore APIs, clarify technical questions, and streamline integrations with confidence.
## Exploring the Model Context Protocol (MCP)

MCP is an open-source standard that enables AI systems to securely engage with external services and data. By leveraging the EMCD MCP server, AI tools can provide context-aware support that simplifies integration and enhances development efficiency. Key benefits include:
- Providing rich context to AI systems for accurate interaction with EMCD’s platform.
- Simplifying the process of clarifying and answering technical questions about APIs and features.
- Facilitating smoother and faster integration with EMCD’s ecosystem through tailored support.

**Note **: The EMCD MCP server currently supports only read and search functionalities. Direct API execution is not yet available.
## Configuring the EMCD MCP Server

To connect your AI tools to EMCD’s resources, direct your AI tools to the MCP server at
- `https://docs.emcd.io/mcp `

EMCD hosts a remote MCP server at this URL. Configure your AI development tools to connect to this server: Cursor Windsurf Claude Desktop

**Add to `~/.cursor/mcp.json `: **JSON
```
{
 "mcpServers": {
 "p2p-staking": {
 "url": "https://docs.emcd.io/mcp"
 }
 }
}
```

### Testing Your EMCD MCP Setup

Once configured, you can test your MCP server connection:
- **Open your AI editor **(Cursor, Windsurf, etc.)
- **Start a new chat **with the AI assistant
- **Ask about EMCD **- try questions like:
 - "How do I [common use case]?"
 - "Show me an example of [API functionality]"
 - "Create a [integration type] using EMCD"

The AI should now have access to your EMCD account data and documentation through the MCP server.
## Alternative: Using Context7 MCP

Context7 MCP setup: Alternatively, you can reference our API documentation directly using the Context7 MCP:
- See setup instructions here: [https://github.com/upstash/context7](https://github.com/upstash/context7)
- Reference our documentation: [Context7 - EMCD API Documentation Hub](https://context7.com/context7/p2p)

### Testing Your Context7 MCP Setup

Once you have set up Context7 MCP, you can ask your LLM to use it to check the EMCD documentation. Here are some prompt examples:
- `Please read the EMCD API documentation with context7 MCP and prepare for any questions I might have. `
- `Please read the EMCD API documentation with context7 MCP and tell me what are the two different ways to integrate with SSV. Make a concise table overview. `
- `Please read the EMCD API documentation with context7 MCP and tell me how many networks are supported in the Unified API. Make a concise table overview. `

---

AI tools can make mistakes, so double-check the answer, and in case of doubt contact us: [Contacts](contacts).

