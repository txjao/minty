# Mapa de contexto

Estes arquivos são a fonte normativa do projeto. Cada assunto tem um único responsável:

| Arquivo | Responsabilidade |
|---|---|
| [`product.md`](product.md) | propósito, público, princípios e superfície do produto |
| [`v1-action-plan.md`](v1-action-plan.md) | ordem de execução e critérios de saída do V1 |
| [`architecture.md`](architecture.md) | limites, componentes, dados e fluxos |
| [`spreadsheet-contract.md`](spreadsheet-contract.md) | schema lógico, Index, categorias, transações e fixos |
| [`onboarding.md`](onboarding.md) | wizard e estados opcionais/obrigatórios |
| [`integrations.md`](integrations.md) | contratos Google e Pluggy, sync e idempotência |
| [`security-privacy.md`](security-privacy.md) | threat boundary, persistência, criptografia e logs |
| [`design-brand.md`](design-brand.md) | identidade visual, mascote e experiência |
| [`i18n.md`](i18n.md) | locales e invariantes de localização |
| [`deployment.md`](deployment.md) | topologia hosted e operação |
| [`self-hosting.md`](self-hosting.md) | distribuição local e trust boundary |
| [`roadmap.md`](roadmap.md) | escopo V1 versus V2/futuro |
| [`testing-quality.md`](testing-quality.md) | estratégia e gates de qualidade |
| [`open-questions-risks.md`](open-questions-risks.md) | riscos, hipóteses e decisões pendentes |

ADRs explicam por que decisões duráveis foram tomadas, sem substituir os contratos acima.

## Precedência

1. decisão explícita mais recente registrada nestes contextos;
2. ADR aceito;
3. implementação existente;
4. conversa histórica.

Contradições devem ser resolvidas na documentação antes de implementar.
