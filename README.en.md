# Inabilitados BACEN

### Inabilitados BACEN for Claude, ChatGPT and AI agents

Checks whether a person is on the Central Bank's general disqualified list from the CPF. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Inabilitados BACEN`, URL `https://api.mcp.ai/p_bacen_inabilitados`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=bacen_inabilitados&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9iYWNlbl9pbmFiaWxpdGFkb3MifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=bacen_inabilitados&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_bacen_inabilitados%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_bacen_inabilitados
```

---

## 1 tool

| Tool | Description |
|---|---|
| `bacen_inabilitados_consultar` | Verifica se uma pessoa consta no Quadro Geral de Inabilitados do Banco Central a partir do CPF. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_bacen_inabilitados` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
