# Riscos e pontos em aberto

| Tema | Risco/pergunta | Tratamento antes do release relacionado |
|---|---|---|
| Connector 200 | BYOC gratuito para familiares/amigos pode continuar sendo interpretado pela Pluggy como “construir para outros usuários”, mesmo sem monetização | obter confirmação escrita da Pluggy antes de habilitar segunda pessoa real; manter mock/sandbox para demo pública |
| Pluggy Connect | widget não cria Application nem Client ID/Secret | onboarding explícito e teste com conta nova |
| Cobertura | Pix/cartão/timestamps e atualizações variam por instituição/Connector 200 | spike real/sandbox e matriz de capacidades; não prometer tempo real |
| Template Google | `drive.file` pode ter restrições para copiar template não previamente autorizado | spike; fallback automático por geração/cópia autorizada, nunca busca por nome |
| Quota Sheets | limites por usuário/projeto, `429` e latência podem crescer | batch, cache efêmero, backoff+jitter, métricas agregadas e orçamento de requests |
| Idempotência | append/retry e edições manuais podem duplicar ou perder vínculo | IDs/metadata ocultos, diff antes de escrever, serialização e testes de falha |
| Contrato físico | ranges exatos e strategy metadata ainda precisam ser estabilizados | bloquear integração até Fase 1 aprovada |
| Categorias especiais | IDs/tipos internos de `Transactions`/`Saving` e seus nomes localizados precisam ser formalizados | decidir no contrato sem hard-code textual |
| Gasto fixo | matching por data/valor pode gerar falso positivo | mostrar estado revisável; adicionar merchant/método apenas com evidência |
| Logs de provedores | Vercel/Railway/Google/Pluggy podem registrar metadata técnica | revisar configurações/políticas e comunicar limite com precisão |
| AES em env | comprometimento do runtime/deploy permite uso dos secrets | minimizar permissões e superfície no V1; KMS/isolamento no V2 |
| Licença | MIT/Apache versus AGPL ainda não decidido | decisão jurídica/comunitária antes do anúncio público |
| Alteração manual | usuário é dono e pode quebrar estrutura | detectar versão/invariantes e explicar que mudanças estruturais não são suportadas |

As capacidades e quotas são temporais e devem ser reverificadas antes do release. Fontes atuais: [cobertura de conectores Pluggy](https://docs.pluggy.ai/docs/connectors-coverage), [autenticação/Connect Pluggy](https://docs.pluggy.ai/docs/setup-pluggyconnect-widget-on-your-app), [limites do Sheets](https://developers.google.com/workspace/sheets/api/limits) e [escopo `drive.file`](https://developers.google.com/workspace/drive/api/guides/api-specific-auth). A documentação pública encontrada confirma capacidades técnicas, mas não resolve a interpretação contratual específica do Connector 200 para familiares/amigos; somente uma resposta escrita da Pluggy fecha esse risco.
