# PNCP Brazil public tenders & contracts | Licitações públicas Brasil

**[Run the PNCP Actor on Apify](https://apify.com/alx_yzy/pncp-licitacoes-br)** · [n8n workflow JSON](n8n-template-pncp.json)

## English
Search official PNCP procurement data for Brazilian tenders or contracts. Filter dates, UF, keywords, modalities and BRL values. Records include PNCP ID, object, agency, city, UF, value, dates and source links. Search is bounded by items/pages; always verify deadlines and eligibility on the official notice.

### Quick start
Open the Actor, set filters and review pricing. Published event prices: USD 0.005 per record and USD 0.01 per start at configured memory; other costs may apply. Example: 20 records plus start = USD 0.11 in event charges. Approve costs before running.

### API example
Set APIFY_TOKEN in your private environment and replace dates. Never publish tokens.

    curl --fail-with-body -X POST "https://api.apify.com/v2/acts/alx_yzy~pncp-licitacoes-br/run-sync-get-dataset-items?maxTotalChargeUsd=0.11&timeout=240" -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" --data '{"kind":"tenders","startDate":"2026-12-14","endDate":"2026-12-14","uf":"SP","keyword":"informatica","modalities":[6,8],"maxItems":20,"maxPages":5}'

### MCP (Claude, ChatGPT, Cursor)
Use the [official Apify MCP server](https://docs.apify.com/mcp): https://mcp.apify.com/?tools=search-actors,fetch-actor-details,call-actor . Authenticate via supported OAuth or private credential settings. Use mcp.example.json for compatible remote MCP clients such as Cursor; for Claude use remote connectors; for ChatGPT use custom MCP apps if supported by your plan and admin. Ask the client to inspect alx_yzy/pncp-licitacoes-br, show input schema and request approval and a cost ceiling before calling it. Actor is not itself an MCP server. Client authentication support varies.

### n8n
Import the JSON; configure Apify Header Auth and SMTP, replace example addresses, review filters and cap. Test once only after approving costs, then activate. Workflow is inactive by default. No cross-run deduplication.

## Português
Encontre editais e contratos do PNCP (Portal Nacional de Contratações Públicas). Filtre datas, UF, palavra-chave, modalidade e valor. Receba JSON estruturado para automação. A coleta tem limites; confira o edital oficial.

**[Abrir o Actor na Apify](https://apify.com/alx_yzy/pncp-licitacoes-br)**. Preços publicados: USD 0,005 por registro e USD 0,01 por início na memória configurada; outros custos podem existir. Exemplo: 20 registros = USD 0,11 em eventos. Consulte condições e autorize custos antes de executar.

Para monitorar diariamente, importe o JSON n8n, configure credenciais Apify e SMTP, destinatários e filtros, teste com autorização e só então ative. Para Claude, ChatGPT ou Cursor, conecte o MCP oficial Apify, autentique privadamente e solicite o Actor pelo nome. Confirme custos antes da execução.

Source / Fonte: [PNCP](https://pncp.gov.br/) · [Apify MCP documentation](https://docs.apify.com/mcp). Independent tool; not affiliated with the Brazilian government.
