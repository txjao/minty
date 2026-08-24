# Minty — instruções para agentes

Antes de propor ou alterar código:

1. Leia [`docs/context/README.md`](docs/context/README.md) e os contextos indicados para a tarefa.
2. Leia as decisões relacionadas em [`docs/decisions/README.md`](docs/decisions/README.md).
3. Explicite um plano de ação com escopo, arquivos afetados, validações, riscos, suposições e itens fora do escopo.
4. Aguarde autorização quando o plano ampliar o escopo acordado ou alterar contratos normativos.

Regras permanentes:

- O plano normativo do V1 é [`docs/context/v1-action-plan.md`](docs/context/v1-action-plan.md).
- Preserve a separação V1 versus V2; não antecipe itens futuros sem decisão explícita.
- Google Sheets é a fonte da verdade financeira. Não persista transações ou saldos no banco da aplicação.
- Não registre dados financeiros, tokens, credenciais ou payloads de integrações.
- Não dependa de nomes traduzidos, posições de células ou categorias hard-coded; use IDs/metadata estáveis e o contrato da planilha.
- Atualize primeiro o contexto responsável pela regra; registre em ADR apenas decisões arquiteturais duráveis.
- Não replique requisitos entre arquivos. Use links.

Leitura por tipo de tarefa:

| Tarefa | Contextos obrigatórios |
|---|---|
| Produto/UX/onboarding | `product.md`, `onboarding.md`, `design-brand.md`, `i18n.md` |
| Planilha/Index/categorias/fixos | `spreadsheet-contract.md`, `v1-action-plan.md`, `testing-quality.md` |
| Google/Pluggy/sincronização | `integrations.md`, `security-privacy.md`, `spreadsheet-contract.md` |
| Backend/banco/criptografia | `architecture.md`, `security-privacy.md`, `deployment.md` |
| Frontend/landing/docs | `product.md`, `design-brand.md`, `i18n.md` |
| Deploy/self-host | `deployment.md`, `self-hosting.md`, `security-privacy.md` |
| Roadmap/escopo | `roadmap.md`, `v1-action-plan.md`, `open-questions-risks.md` |

## Definition of done

- critérios de aceite do plano atendidos;
- testes proporcionais ao risco executados;
- contrato da planilha e idempotência validados quando aplicável;
- documentação normativa atualizada sem duplicação;
- nenhuma regressão de privacidade ou expansão silenciosa da trust boundary.
