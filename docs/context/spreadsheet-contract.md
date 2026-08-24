# Contrato da planilha

## Objetivo

Definir um modelo lógico versionado. A posição exata de células será definida/validada na Fase 1 e não deve vazar para o frontend.

## Template inicial

- 12 abas mensais + `Index` + aba estrutural oculta `__config`/metadata;
- zero instituições, contas, métodos e gastos fixos;
- única categoria de sistema: ID `system:other`, visível como `Outros`, `Other` ou `Otros`;
- nenhuma configuração ou dado pessoal da planilha de referência.

## Configuração e identidade

Categorias têm `id`, `name`, `color`, `active/system`. Nome e cor vêm do dashboard. Instituições e contas têm IDs externos/estáveis e são projeções da Pluggy. Abas/ranges usam `sheetId`, developer metadata ou named ranges, nunca somente nomes localizados.

## Abas mensais

Preservar a estrutura funcional de referência:

- gastos fixos: nome, vencimento, valor esperado, estado/pago;
- saídas;
- entradas;
- análises derivadas.

Transferência interna é registrada como duas movimentações: saída em uma conta e entrada na outra. Categorias/tipos analíticos equivalentes a `Transactions` e `Saving` controlam se movimentos entram em receitas/despesas efetivas. Os nomes visíveis podem ser localizados, mas os IDs/tipos internos são estáveis.

## Index dinâmico

`Index` é uma projeção derivada, nunca fonte primária. `IndexBuilder`:

- lê config e contrato mensal;
- cria/remove/reordena colunas de categorias por ID;
- aplica nome, cor e fórmulas para todos os meses;
- atualiza ranges, validações e gráficos suportados;
- é idempotente e não duplica estruturas;
- não contém lista hard-coded de categorias.

## Exclusão de categoria

`system:other` não pode ser excluída. Para qualquer outra:

1. confirmar intenção;
2. verificar referências;
3. se existirem, avisar em novo passo que serão movidas para Outros;
4. em batch, mover referências, remover/desativar a categoria e reconstruir o Index.

Renomear é edição do mesmo ID, não exclusão + criação.

## Gastos fixos

Estados mínimos: aguardando, vence em breve (opcional), pago corretamente, atrasado e pago com valor divergente. Matching inicial considera janela de data configurável (ponto de partida: vencimento ±2 dias) e valor; merchant/método podem refinar depois. Estado deve ser legível por texto/ícone e conditional formatting, não apenas cor.

## Metadata de sync

Reservar colunas/ranges ocultos ou developer metadata para, no mínimo:

- `provider_transaction_id`;
- `provider_updated_at`;
- `sync_hash`/versão.

A estratégia física final é ponto de validação da Fase 1. O usuário pode editar o arquivo, mas mudanças estruturais fora do contrato não são suportadas no V1.
