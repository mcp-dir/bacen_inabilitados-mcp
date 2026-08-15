---
name: bacen_inabilitados-mcp
description: Skill da REST API do Inabilitados BACEN na MCP.AI: 1 endpoint em /api/bacen_inabilitados. Verifica se uma pessoa consta no Quadro Geral de Inabilitados do Banco Central a partir do CPF. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Inabilitados BACEN — REST API skill

Você tem acesso à **Inabilitados BACEN** REST API na MCP.AI.

> Verifica se uma pessoa consta no Quadro Geral de Inabilitados do Banco Central a partir do CPF. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/bacen_inabilitados
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/bacen_inabilitados/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"Cpf":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/bacen_inabilitados/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `bacen_inabilitados_consultar`

Verifica se uma pessoa consta no Quadro Geral de Inabilitados do Banco Central a partir do CPF. _(POST /api/bacen_inabilitados/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Cpf` | string | Sim | Parâmetro de consulta "Cpf". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_bacen_inabilitados` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
