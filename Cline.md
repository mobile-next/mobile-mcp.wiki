How to setup Mobile Next - Mobile MCP with Cline: 

1. Install Cline extension to your IDE of your choice
2. Open Cline
3. Click on manage MCP Servers
4. On the MCP modal, click settings icon
5. Click Configure MCP Server
6. Add the following JSON to the settings file

```json
{
  "mcpServers": {
    "mobile-mcp": {
      "command": "npx",
      "args": ["-y", "@mobilenext/mobile-mcp@latest"]
    }
  }
}


https://github.com/user-attachments/assets/bd30e4fc-c16a-4f54-aef4-003abcbc9f0f



```
<img width="1099" alt="image" src="https://github.com/user-attachments/assets/f336cff7-c691-4bee-9776-8c880831af94" />

After configuring the MCP in cline you can see all the commands and tools it can execute:
<img width="1087" alt="image" src="https://github.com/user-attachments/assets/1165210f-7fb4-45b5-bfe3-8dbfad0062b2" />


Demo:

https://www.youtube.com/watch?v=OYuJrKQSAok


- 