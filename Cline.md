How to setup Mobile Next - Mobile MCP with Cline: 

1. Install Cline
2. Click on manage MCP Servers
3. On the MCP modal, click settings icon
4. Click Configure MCP Server
5. Add the following JSON to the settings file

```json
{
  "mcpServers": {
    "mobile-mcp": {
      "command": "npx",
      "args": ["-y", "@mobilenext/mobile-mcp@latest"]
    }
  }
}

```
<img width="1099" alt="image" src="https://github.com/user-attachments/assets/f336cff7-c691-4bee-9776-8c880831af94" />
