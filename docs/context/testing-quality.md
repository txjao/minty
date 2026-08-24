# Testes e qualidade

## Pirâmide orientada a risco

- unitários: normalização, HMAC/crypto, diff/idempotência, matching de fixos e fórmulas;
- contract/golden: template e Index nos três locales, IDs/metadata, cores e fórmulas;
- integração: Google/Pluggy via adapters com fixtures sanitizadas e mocks oficiais;
- E2E: onboarding com/sem Pluggy, reentrada, categoria, exclusão progressiva e primeira sync;
- segurança: secrets fora de respostas/logs, nonce/tag, autorização por usuário e ranges isolados;
- deploy/self-host: migração SQLite, volume, backup/restore e Docker Compose limpo.

## Casos obrigatórios de idempotência

- mesmo transaction ID repetido;
- write concluído + resposta perdida + retry;
- `PENDING→POSTED`, valor/data alterados e transação removida;
- IndexBuilder executado repetidamente;
- rename versus delete de categoria;
- falha no meio do batch;
- duas tentativas de sync da mesma planilha (segunda bloqueada/serializada).

## Dados de teste

Somente dados sintéticos. Nunca commitar export real, spreadsheet ID, token, payload bancário ou fixture identificável. Lint/typecheck/test/build são gates mínimos; mudanças no contrato exigem golden tests e estratégia de migração.
