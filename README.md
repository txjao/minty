# Minty

Minty é um projeto open source que cria, configura e automatiza uma planilha financeira no Google Sheets por meio de um wizard acessível. Não é, em primeiro lugar, mais um dashboard financeiro: o dashboard é uma interface amigável sobre uma planilha que pertence ao usuário.

O V1 usa Next.js na Vercel, NestJS + Express e SQLite no Railway, Pluggy em modelo BYOC e Google Sheets como fonte da verdade financeira. Também haverá execução self-hosted via Docker Compose.

## Documentação de projeto

- [Mapa de contexto](docs/context/README.md)
- [Plano de ação normativo do V1](docs/context/v1-action-plan.md)
- [Decisões arquiteturais](docs/decisions/README.md)
- [Instruções para agentes](AGENTS.md)

> Estado atual: documentação/harness do V1. A implementação deve começar pelo contrato e pelo gerador da planilha, não pelo dashboard.
