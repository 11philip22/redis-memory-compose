```bash
docker compose up -d redis ollama
docker compose exec ollama ollama pull llama3.1
docker compose exec ollama ollama pull nomic-embed-text
docker compose up -d api task-worker mcp
```