# Help usage

Run `uv run make help` to see options.

```
uv run make help
Vision RAG - Available Make Targets
====================================

Development:
  make install     - Install dependencies with uv
  make verify      - Run verification script
  make test        - Run tests with coverage report

Services (detached mode):
  make up-api      - Start FastAPI service in background
  make up-mcp      - Start MCP server in background
  make up-both     - Start both services in background
  make down        - Stop all running services
  make status      - Check status of running services

Examples:
  make examples       - List available example scripts
  make example-main   - Run main demo script
  make example-client - Run client demo (requires service)

Demonstrations:
  make demo           - List available demonstrations
  make demo-simple    - Run simple visualization demo (fast, 50 images)
  make demo-full      - Run full visualization demo (1000 images)
  make demo-multi     - Run multi-dataset demonstration

Cleanup:
  make clean         - Remove cache and temporary files
  make clean-rag     - Remove RAG database directories
  make clean-images  - Remove image store directories
  make clean-output  - Remove visualization output directories
```

Project help and build were automated with [uv](https://github.com/ktdiedrich/vision-rag/blob/main/README.md#activating-the-uv-environment), [TOML](https://github.com/ktdiedrich/vision-rag/blob/main/pyproject.toml) and [make](https://github.com/ktdiedrich/vision-rag/blob/main/Makefile). 