# AI Agent clients

Agent clients can connect to the Vision-RAG MCP server.

AI Agents such as Claude Desktop can connect to the Vision-RAG MCP service.
<img width="933" height="703" alt="Claude-Desktop-local-MCP-servers" src="https://github.com/user-attachments/assets/a7eabaf3-bc47-4397-879c-925808982d14" />

Configuration: 

`"C:\Users\%USERNAME%\AppData\Roaming\Claude\claude_desktop_config.json"`
```
{
  "mcpServers": {
    "vision-rag": {
      "command": "wsl",
      "args": [
        "-e",
        "/home/$USERNAME/code/medical-research-workspace/vision-rag/.venv/bin/python3",
        "/home/$USERNAME/code/medical-research-workspace/vision-rag/scripts/run_service.py",
        "--mode",
        "mcp"
      ]
    }
  }
}
```
The agent can list available tools from Vision-RAG.

<img width="735" height="345" alt="vision-rag-tools" src="https://github.com/user-attachments/assets/097745a2-271e-49ab-9d9d-dc02f0822526" />

Agents can pull data such as listing available image labels.

<img width="810" height="643" alt="vision-rag-list-available-labels" src="https://github.com/user-attachments/assets/c45f0f5e-2995-4019-9123-2afaa84279ff" />

