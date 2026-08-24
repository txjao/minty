# Arquitetura

## Topologia V1 hosted

```text
Browser → Next.js/Vercel → NestJS + Express/Railway
                               ├── SQLite em volume persistente
                               ├── Google OAuth/Drive/Sheets
                               └── Pluggy API
Google Sheets ← fonte da verdade e destino financeiro
```

O frontend consome contratos de domínio; não conhece ranges como `I42`. O backend encapsula Sheets em adapters/repositories e separa domínio, aplicação e infraestrutura. Pluggy fica atrás de uma interface de provedor para permitir mock/sandbox e possível substituição futura.

## Propriedade dos dados

- **Sheets:** categorias, contas/instituições projetadas, métodos, gastos fixos, transações, Index e análises.
- **SQLite:** `user_key` pseudônimo, token Google, credenciais Pluggy, spreadsheet ID e timestamps operacionais mínimos, preferencialmente em uma única estrutura simples.
- **Memória transitória:** payloads financeiros durante normalização/sync.
- **Nunca no SQLite:** transações, saldos, receitas, despesas ou histórico financeiro.

## Sincronização

Um job diário no backend percorre usuários sequencialmente, autentica com as credenciais próprias, busca uma janela retroativa, normaliza e aplica um diff em batch. O V1 não precisa de Redis, BullMQ, SQS, Lambda, microserviços ou Postgres.

Timestamps distintos quando disponíveis: ocorrência, postagem, coleta e processamento. A data financeira deriva da ocorrência/postagem do provedor, nunca do horário do job. A observação de madrugada só pode ser gerada quando o horário real de ocorrência existir.

## Invariantes

- o app não inventa instituições;
- nomes traduzidos e posições físicas não são identidade;
- reexecução produz o mesmo estado desejado;
- falha parcial não duplica transações;
- ampliar persistência financeira exige nova decisão arquitetural.
