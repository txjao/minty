# ADR 0006 — Self-hosting no V1

- Status: aceito

## Decisão

Docker Compose é uma forma oficial de executar Next.js, NestJS/Express e SQLite no V1, sem KMS ou serviços cloud obrigatórios além das integrações escolhidas.

## Consequências

Desenvolvedores removem a infraestrutura Minty da trust boundary, mas continuam sujeitos a Google/Pluggy. Upgrades, volumes, backup e secrets precisam de documentação e testes.
