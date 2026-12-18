# Sub-referência: apps - plano executável para IA, segurança e regressão

**Etapa:** contrato técnico enxuto para construção de app por IA, segurança, anti-bug e regressão | **Boca:** NÃO
**Campos obrigatórios (Criador e Juiz):** 5 contratos compactos (marcando N/A no que não existir): arquitetura/API/estados, persistência/migração/versionamento, segurança/privacidade, invariantes anti-bug e suíte de regressão + build/assinatura.

## Complemento do Criador

```text
Lente (apps - plano executável para IA, segurança e regressão): gere 2 a 3 arquiteturas enxutas (sobrescreve 5-8) sem burocracia, cobrindo 5 contratos curtos (marque N/A no que não existir):
- (1) Regras de negócio desacopladas da UI, contratos de API/schema de banco e máquinas de estado de sessão/telas;
- (2) Persistência, migração segura de banco/estado local entre versões e compatibilidade retroativa de API ou política de atualização mínima;
- (3) Segurança e privacidade: autorização/RLS no servidor, tokens/sessão em Keychain/Keystore/HttpOnly, rate limit em auth/APIs pagas, zero segredos no APK/IPA/bundle, sanitização de inputs/uploads e exclusão real de conta/dados (LGPD);
- (4) Invariantes anti-bug: sem loading infinito, idempotência contra clique duplo/reconexão em ações críticas/pagamentos e tratamento seguro de timeout/offline;
- (5) Suíte contínua de fumaça e regressão (auth, fluxo principal, pagamento, migração; todo bug corrigido vira teste permanente) + critérios de build/assinatura.
```

## Complemento do Advogado Blue

```text
Lente (apps - plano executável para IA, segurança e regressão): mostre como o contrato impede a IA de adivinhar regras de negócio, evita regressões silenciosas entre entregas, protege dados do usuário desde a v1 e facilita a auditoria na construção.
```

## Complemento do Advogado Red

```text
Lente (apps - plano executável para IA, segurança e regressão): ataque falhas reais de apps feitos por IA: especificação inchada que estoura contexto, preço/acesso validado só no cliente, tokens salvos em texto plano (localStorage/AsyncStorage) ou chaves no bundle, abuso de custo sem rate limit em auth/LLM, botão de excluir conta que deixa anexos/histórico órfãos, duplicação de cobrança sem idempotência e mudança de API quebrando binários antigos instalados.
```

## Complemento do Juiz

```text
Lente (apps - plano executável para IA, segurança e regressão): ao fechar, trave os 5 blocos aplicáveis (N/A no que não existir) para alimentar o bloco de handoff em 4 linhas, pronto para construção e auditoria.
```
