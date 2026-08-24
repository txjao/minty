# Onboarding

O wizard é a experiência central e deve esconder complexidade técnica sem esconder consequências.

Fluxo V1:

1. boas-vindas e proposta;
2. escolher idioma da estrutura da planilha;
3. conectar Google;
4. criar automaticamente a planilha;
5. configurar categorias (começa somente com Outros);
6. configurar Pluggy — opcional;
7. conectar instituições via Pluggy Connect — opcional;
8. configurar gastos fixos — opcional;
9. revisar e finalizar;
10. sucesso, abrir planilha e dashboard.

Regras:

- o usuário pode pular Pluggy e gerar uma planilha sem banco;
- Pluggy precisa estar configurada antes de qualquer instituição;
- a Application e suas credenciais são criadas manualmente no Dashboard Pluggy; o wizard guia com links e validação;
- Pluggy Connect conecta instituições, mas não cria a Application nem substitui Client ID/Secret;
- instituições nunca são cadastradas manualmente;
- erros devem ser acionáveis e podem usar códigos efêmeros, sem persistir payloads;
- exclusão de categoria usa diálogos progressivos definidos no contrato;
- o mascote orienta, explica e tranquiliza, sem bloquear nem substituir informação essencial.
