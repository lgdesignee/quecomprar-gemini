# Radar Folletos - Qué Comprar for Gemini CLI

Spain only. Current offers from the flyers (folletos) of Spanish supermarkets, discount
stores and electronics chains, as tools for Gemini CLI. Read-only, no account, no API key.

```bash
gemini extensions install https://github.com/lgdesignee/quecomprar-gemini
```

Or, without the extension, add the server to `~/.gemini/settings.json`:

```json
{ "mcpServers": { "quecomprar": { "httpUrl": "https://quecomprar.org/mcp" } } }
```

Then ask, for example: "¿Dónde está más barato el café esta semana en Madrid?"

- Documentation: https://quecomprar.org/conector/
- REST API (OpenAPI): https://quecomprar.org/api/v1/openapi.json
- Terms of use: https://quecomprar.org/aviso-legal/
- Privacy: https://quecomprar.org/politica-de-privacidad/#conector
