# Plano de ação normativo do V1

Esta sequência é o plano acordado. Um agente deve explicitá-la, adaptada à tarefa, antes de implementar.

## Fase 0 — baseline e decisões verificáveis

- inventariar a planilha de referência sem copiar dados/configurações pessoais;
- transformar dúvidas em testes/spikes: cópia via Google, Connector 200/Pix, metadata e quotas;
- definir identificadores estáveis, versionamento do contrato e critérios de migração.

**Saída:** riscos críticos mensuráveis e contrato preliminar revisado.

## Fase 1 — contrato da planilha e Index

- definir `__config`/metadata, abas mensais, colunas visíveis e ocultas;
- criar template limpo: nenhuma instituição, conta ou gasto fixo; apenas `system:other` (`Outros/Other/Otros`);
- implementar categorias totalmente dinâmicas com nome/cor;
- criar `IndexBuilder` idempotente: projeta meses, categorias, cores e fórmulas sem valores hard-coded;
- preservar a semântica de transferências (saída + entrada) e exclusões analíticas por tipos `Transactions`/`Saving`;
- implementar exclusão progressiva de categoria e migração para `system:other`;
- implementar gastos fixos, vencimento, pago/atrasado/valor divergente e conditional formatting;
- suportar estrutura `pt-BR`, `en-US`, `es-ES` sem depender de nomes visíveis.

**Saída:** planilha autônoma, localizada, regenerável e validada com dados sintéticos.

## Fase 2 — Google e identidade mínima

- OAuth individual e escopo mínimo viável (`drive.file`, sujeito ao spike do template);
- copiar/criar a planilha automaticamente e guardar seu ID;
- identificar usuário por HMAC do Google `sub` com namespace;
- SQLite somente para identidade pseudônima, IDs e credenciais/tokens criptografados;
- AES-256-GCM com chaves fora do banco.

**Saída:** usuário cria e reabre sua planilha sem persistência financeira no backend.

## Fase 3 — wizard e configuração

- implementar onboarding conforme `onboarding.md`;
- editar categorias e gastos fixos via dashboard → backend → Sheets;
- permitir finalizar e usar a planilha sem banco/Pluggy;
- criar landing, docs e `/security` com afirmações precisas.

**Saída:** fluxo completo manual, acessível e sem Open Finance.

## Fase 4 — Pluggy BYOC e sincronização

- configurar Application/Client ID/Secret antes de instituições;
- validar credenciais no backend; gerar Connect Token; incorporar Pluggy Connect;
- instituições e contas sempre derivadas da Pluggy;
- buscar e normalizar Pix, cartão e demais transações suportadas;
- sincronizar diariamente e reconciliar janela retroativa para dados atrasados/alterados;
- escrever em batch, deduplicar e atualizar por transaction ID/metadata ocultos;
- manter transações apenas em memória durante o processamento.

**Saída:** sincronização idempotente comprovada, inclusive retries e atualizações.

## Fase 5 — entrega e operação

- Next.js na Vercel; NestJS + Express + SQLite/volume no Railway;
- Docker Compose para self-hosted;
- testes, documentação de instalação, contribuição, segurança e recuperação;
- validar que logs da aplicação não contêm dados de negócio nem secrets.

**Saída:** V1 hosted e self-hosted reproduzíveis, com limites conhecidos documentados.

## Fora do V1

Não antecipar KMS/isolamento de processos, bot de integridade, regras automáticas de categorização, IA, personalização estrutural, fórmulas/gráficos customizáveis ou dashboard como substituto integral da planilha.
