- [MCP (Model Context Protocol)](#mcp-model-context-protocol)
  - [MCP Server](#mcp-server)
  - [MCP Client](#mcp-client)
  - [Invoking MCP Tools](#invoking-mcp-tools)
  - [Implementation Example](#implementation-example)
# MCP (Model Context Protocol)

**Main advantage:** Dynamic tool discovery

Dynamic tool discovery is a mechanism that allows an AI agent to discover available external tools without needing hardcoded knowledge of each one. Instead of manually adding or updating every tool your agent can use, the agent queries a centralized Model Context Protocol (MCP) server.

An MCP server hosts a set of functions exposed as tools using the `@mcp.tool` decorator.

You need both:
- **MCP server** - hosts your tool catalog
- **MCP client** - connects to the server

## MCP Server

- Acts as a registry for tools your agent can use
- Initialize using `FastMCP("server-name")`
- Uses Python type hints to generate tool definitions
- Serves definitions via HTTP when requested by the MCP client

## MCP Client

- Acts as a bridge between your Azure AI Agent Service and the MCP server
- Discovers available tools from the MCP server using `session.list_tools()`
- Generates Python function stubs that wrap the tools
- Registers those functions with your agent

## Invoking MCP Tools

1. Create an `McpTool` object with server label and URL
2. Use `update_headers()` for required authentication headers
3. Set approval mode with `set_approval_mode()`:
    - `always` (default) - requires developer approval per call
    - `never` - no approval required
4. Create a `ToolSet` and add the `McpTool`
5. Create an agent run with the `toolset` property
6. View tool invocation results in the response

## Implementation Example

See [client.py](../../code/ai-agents/Labfiles/03d-use-local-mcp-server-tools/Python/client.py)

Steps:
1. Set up agent client
2. Add MCP server URL and label
3. Initialize agent MCP tool
4. Create agent with instruction to use the MCP server
5. Create thread for communication
6. Create message on thread
7. Set approval mode to `never` for auto-approval
8. Create and process agent run with MCP tools

