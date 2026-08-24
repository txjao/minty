# ADR 0001 — Google Sheets como fonte da verdade financeira

- Status: aceito

## Decisão

Categorias, contas, transações, gastos fixos e análises vivem no Google Sheets. O banco do app não persiste dados financeiros; o dashboard é uma UI sobre o Sheets.

## Consequências

O usuário mantém propriedade/portabilidade e a trust boundary diminui. Em troca, o contrato, quotas, idempotência e edições manuais exigem disciplina. Migrar a fonte da verdade requer novo ADR.
