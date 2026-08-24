# Self-hosting

O V1 distribui o mesmo produto via Docker Compose, com Next.js, NestJS/Express e SQLite em volume local. Objetivo de experiência:

```text
git clone
cp .env.example .env
docker compose up -d
```

A documentação deve cobrir credenciais Google/Pluggy, geração de chaves, URLs OAuth, volumes, backup/restore, upgrades/migrações, health checks e desinstalação sem perda acidental.

No self-hosted, nenhuma credencial ou transação passa pela infraestrutura operada pelo projeto. Google e Pluggy continuam terceiros quando habilitados; portanto não alegar que os dados nunca deixam a máquina.

O V1 não exige KMS, IAM cloud, Redis, Postgres ou orquestrador. Configuração avançada e isolamento de chaves ficam para V2.
