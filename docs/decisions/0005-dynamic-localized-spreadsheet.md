# ADR 0005 — Planilha dinâmica e localizada

- Status: aceito

## Decisão

O template nasce sem configurações pessoais, apenas com `system:other`. Categorias/cores e Index são dinâmicos. A estrutura suporta `pt-BR`, `en-US`, `es-ES` e usa IDs/metadata independentes da tradução.

## Consequências

Não podem existir categorias, ranges ou nomes de abas hard-coded na lógica. A integração só começa após estabilizar o contrato e o IndexBuilder.
