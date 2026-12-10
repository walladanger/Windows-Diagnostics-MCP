# AgentLink Windows MCP

A local stdio MCP server for policy-gated Windows desktop controls. It is safe to register in OpenCode and OpenBot with every capability disabled; enable only the minimum needed through environment variables.

## Tools

- `window_list` — bounded top-level window metadata.
- `window_focus` — focus one unambiguous window.
- `clipboard_read` / `clipboard_write` — bounded plain-text clipboard access.
- `ui_find` — inspect allow-listed Windows UI Automation controls.
- `ui_invoke` — invoke or toggle one matching allow-listed control.

Write operations are marked destructive in MCP metadata. Selectors are bounded and UI control types are allow-listed. Audit records omit text, title, name, and automation-ID values.

## Local setup

Requires Node.js 20 or later:

```powershell
npm test
node index.mjs
```

Copy the object in `opencode.mcp.example.json` into the `mcp` object of OpenCode's configuration. The checked-in example keeps every Windows capability disabled. Set only the required environment variable to `1`:

- `AGENTLINK_MCP_ALLOW_WINDOW_LIST`
- `AGENTLINK_MCP_ALLOW_WINDOW_MUTATION`
- `AGENTLINK_MCP_ALLOW_CLIPBOARD`
- `AGENTLINK_MCP_ALLOW_UI_AUTOMATION`

`AGENTLINK_MCP_MAX_CLIPBOARD_BYTES` defaults to 65,536 and is capped at 1 MiB. Set `AGENTLINK_MCP_AUDIT_LOG` to choose the audit-log location.

## ChatGPT and OpenBot

OpenBot can register this as a local stdio MCP with command `C:\Program Files\nodejs\node.exe` and argument `D:\GitHub\agentlink-windows-mcp\index.mjs`.

For ChatGPT, use the OpenAI Secure MCP Tunnel with this same stdio command. The tunnel keeps the local server private and requires a user-provisioned tunnel ID and runtime key; never expose this server directly to the network.
