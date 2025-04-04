#### Getting Started with Cursor

Adding mobile-mcp to **Cursor** is easy and should take a couple of minutes.

Steps:
1. Launch [Cursor](https://www.cursor.com/downloads)
2. Open menu `Cursor -> Settings -> Cursor Settings`
3. On the left sidebar, select `MCP`
4. Click on `Add new global MCP server` on the top right
5. You will be presented with a text editor, paste this json:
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
6. When done, restart **Cursor**

Once launched, you should be able to change *mode* from `Ask` to `Agent`.
