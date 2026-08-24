# ADR 0003 — Persistência mínima e criptografia do V1

- Status: aceito

## Decisão

Identidade por HMAC do Google `sub`; secrets/IDs necessários em AES-256-GCM no SQLite; chave fora do banco. Transações não são persistidas. KMS fica para V2.

## Consequências

Vazamento isolado do banco não expõe plaintext, mas o runtime hosted ainda consegue descriptografar. O produto não pode alegar zero knowledge.
