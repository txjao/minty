# Segurança e privacidade

## Princípio

Se não precisamos conhecer ou persistir um dado, não o coletamos. O hosted minimiza confiança; o self-hosted remove a infraestrutura do projeto da trust boundary.

## Identidade e armazenamento V1

- `user_key = HMAC-SHA-256(USER_ID_KEY, "google:" + sub)`; não persistir Google `sub`, nome ou e-mail sem nova necessidade explícita;
- AES-256-GCM para token Google, Pluggy Client ID/Secret e spreadsheet ID;
- nonce único por criptografia, authentication tag validada e contexto/versionamento do ciphertext;
- chaves fora do SQLite, em secrets do ambiente; rotação e recuperação devem ser documentadas;
- tokens de curta duração/API keys temporárias não são persistidos;
- secrets são capabilities internas: não existem endpoints de leitura/decrypt/export.

O runtime hosted consegue descriptografar para sincronizar; portanto não alegar zero knowledge ou impossibilidade de acesso pelo operador.

## Dados financeiros

Transações são processadas em memória e escritas no Sheets. Não persistir histórico, saldo, descrição, valor, conta ou categoria no banco da aplicação, caches, analytics, traces ou filas duráveis.

## Logs

O app não cria/persiste logs de negócio, atividade de usuário, payloads financeiros, tokens ou credenciais. Infraestrutura terceirizada pode manter logs técnicos conforme políticas próprias; a página de segurança deve dizer isso. Observabilidade do V1 usa health checks, métricas agregadas sem identidade/dados e erros apresentados ao usuário, quando estritamente necessários.

## Terceiros e comunicação

- Google armazena a planilha;
- Pluggy intermedeia Open Finance;
- Vercel hospeda o frontend hosted;
- Railway executa backend e SQLite hosted.

Não vender “HTTPS” como diferencial. Comunicar exatamente onde dados ficam, limitações, revogação e diferenças hosted/self-hosted. Criar `SECURITY.md`, threat model e canal privado antes de divulgação ampla.

## V2

KMS/managed keys, separação de identidade/permissão entre API e sync worker, provenance/assinatura de builds, bot independente de integridade, SBOM e hardening de releases.
