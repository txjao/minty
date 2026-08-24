# Deployment hosted

## V1

- frontend Next.js na Vercel;
- backend NestJS com adapter Express no Railway;
- SQLite em volume persistente do Railway, preferencialmente WAL e uma única instância escritora;
- scheduler diário no backend ou cron do Railway, definido durante implementação conforme confiabilidade operacional;
- secrets somente nos mecanismos do provedor, nunca no repositório/imagem;
- health/readiness sem dados sensíveis;
- commit SHA/build ID podem ser expostos como metadata simples, sem bot de integridade no V1.

## Operação

- backups criptografados do SQLite e restauração testada;
- deploy não pode inicializar SQLite em filesystem efêmero;
- migrações versionadas, compatíveis e testadas;
- limites de CPU/memória e quotas externas monitorados apenas com métricas agregadas;
- CORS, cookies/sessão, CSRF, OAuth redirects e headers precisam considerar domínios Vercel/Railway.

## V2

KMS, separação API/worker, deploy verificável, artefatos assinados, provenance e verificador independente.
