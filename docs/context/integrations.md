# Integrações: Google e Pluggy

## Google

- OAuth por usuário, não service account compartilhada;
- criar a planilha por cópia/geração automática e guardar o ID retornado; nunca procurar por nome;
- preferir o menor escopo, com spike para validar `drive.file` e acesso ao template;
- Sheets API com leituras/escritas em batch, exponential backoff e jitter para `429`/falhas transitórias;
- quotas são risco operacional: medir requests por usuário/projeto e evitar polling/round-trips por linha.

## Pluggy

Modelo BYOC: cada usuário fornece Client ID e Client Secret de sua própria Application. Fluxo:

```text
Conta Pluggy → Application → Client ID/Secret → /auth
→ API Key temporária → Connect Token → Pluggy Connect → Item/contas
```

Pluggy Connect evita manipular credenciais bancárias e oferece o fluxo de consentimento/conexão. Ele não substitui a criação manual da Application.

## Sync e idempotência

- buscar todas as movimentações suportadas: Pix, crédito, débito, transferências, boletos, estornos, tarifas etc.;
- normalizar provider data antes de escrever;
- comparar `provider_transaction_id` e versão/hash antes de inserir;
- inserir ou atualizar dados visíveis e metadata na mesma operação/batch quando possível;
- reprocessar uma janela retroativa para capturar atraso, `PENDING→POSTED`, mudanças e remoções;
- não assumir entrega em tempo real nem webhooks no Connector 200;
- manter objetivo operacional de atualização diária e, no mínimo, reconciliação completa antes do dia 5.

## Falhas

Se a gravação ocorrer e a resposta se perder, o retry lê metadata e atualiza/ignora em vez de duplicar. Sincronizações da mesma planilha não devem concorrer no V1. Credenciais e payloads nunca aparecem no frontend ou nos logs.

## Referências primárias

- [Pluggy — Authentication](https://docs.pluggy.ai/docs/authentication)
- [Pluggy — Setup do Connect Widget](https://docs.pluggy.ai/docs/setup-pluggyconnect-widget-on-your-app)
- [Pluggy — Connect Token](https://docs.pluggy.ai/reference/connect-token-create)
- [Pluggy — Connectors e orientação para buscar dados atuais](https://docs.pluggy.ai/reference/connector)
- [Google Sheets — quotas, atomicidade e backoff](https://developers.google.com/workspace/sheets/api/limits)
- [Google Sheets — batch requests](https://developers.google.com/workspace/sheets/api/guides/batch)
- [Google Drive — escopos OAuth](https://developers.google.com/workspace/drive/api/guides/api-specific-auth)
- [Google Drive — `files.copy`](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/copy)
