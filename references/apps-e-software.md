# Apps e Software (5 Etapas)

Carregue apenas a faixa de linhas da etapa em debate usando o Sumário abaixo.

## Sumário

- Sub-referência: apps - conceito, MVP e justificativa (L13-L41)
- Sub-referência: apps - fluxos, onboarding e retenção (L43-L70)
- Sub-referência: apps - monetização e regras de lojas (L72-L100)
- Sub-referência: apps - plataforma, stack e dados (L102-L130)
- Sub-referência: apps - plano executável para IA, segurança e regressão (L132-L164)

## Sub-referência: apps - conceito, MVP e justificativa

**Etapa:** ideação do app, justificativa de formato (app vs. site) e recorte de MVP | **Boca:** SIM
**Busca (Orquestrador):** pós-Criador (ou pré-Criador se citado no briefing) para checar se já existem apps consolidados resolvendo a mesma dor.
**Campos obrigatórios (Criador e Juiz):** dor central, justificativa objetiva de formato (app instalado vs. PWA/web app vs. desktop), escopo v1 (entra/sai) e sinal binário de validação (retenção D7/D30, conclusão do fluxo ou pagamento + amostra/prazo).

### Complemento do Criador

```text
Lente (apps - conceito, MVP e justificativa): proponha recortes enxutos de app que resolvam 1 dor recorrente ponta a ponta. Deixe claro por que precisa ser um app (uso frequente, offline, câmera/GPS/push, atalho rápido) em vez de um site simples, e inclua ao menos 1 via enxuta (PWA ou protótipo validável) para testar antes de investir em lojas.
```

### Complemento do Advogado Blue

```text
Lente (apps - conceito, MVP e justificativa): mostre frequência real de uso que justifique ocupar espaço no aparelho, clareza da dor resolvida e caminho rápido para validar com os primeiros usuários.
```

### Complemento do Advogado Red

```text
Lente (apps - conceito, MVP e justificativa): ataque app que deveria ser apenas um site responsivo (uso esporádico sem ganho nativo), MVP inchado com dezenas de telas, dependência de efeito de rede impossível no dia 1 ou cópia sem diferencial de apps já gratuitos e consolidados.
```

### Complemento do Juiz

```text
Lente (apps - conceito, MVP e justificativa): ao fechar a etapa, trave dor central, justificativa objetiva de formato (app instalado vs. PWA/web app vs. desktop), escopo v1 (entra/sai) e sinal binário de validação (retenção D7/D30, conclusão do fluxo ou pagamento + amostra/prazo).
```

## Sub-referência: apps - fluxos, onboarding e retenção

**Etapa:** primeira abertura, fluxos principais, estados de tela, acessibilidade e retenção | **Boca:** OPCIONAL
**Campos obrigatórios (Criador e Juiz):** fluxo da primeira abertura, mapa enxuto de telas principais, tratamento obrigatório de estados (vazio/erro/offline), regras de acessibilidade e estratégia de retenção sem spam.

### Complemento do Criador

```text
Lente (apps - fluxos, onboarding e retenção): desenhe o caminho mais curto até o primeiro valor (menos de 60 segundos, adiando cadastro/login quando possível), o mapa enxuto de telas, todos os estados obrigatórios (vazio, carregando, erro, sem internet) e gatilhos legítimos de retorno (notificações úteis configuráveis sem spam).
```

### Complemento do Advogado Blue

```text
Lente (apps - fluxos, onboarding e retenção): mostre redução de abandono na primeira abertura, ergonomia real no polegar/teclado, clareza imediata sem tutorial longo e motivo natural para o usuário voltar.
```

### Complemento do Advogado Red

```text
Lente (apps - fluxos, onboarding e retenção): ataque parede de cadastro/paywall antes de provar valor, pedido prematuro de permissões (câmera/GPS/push na tela 1), ausência de estados vazio/erro/offline, navegação confusa, falta de acessibilidade (contraste, tamanho de fonte, leitor de tela) ou notificações invasivas que levam à desinstalação.
```

### Complemento do Juiz

```text
Lente (apps - fluxos, onboarding e retenção): ao fechar a etapa, trave fluxo da primeira abertura, mapa enxuto de telas principais, tratamento obrigatório de estados (vazio/erro/offline), regras de acessibilidade e estratégia de retenção sem spam.
```

## Sub-referência: apps - monetização e regras de lojas

**Etapa:** modelo de receita do app, compras in-app, políticas da App Store/Google Play e requisitos de publicação | **Boca:** NÃO
**Busca (Orquestrador):** pré-Criador se o briefing já definir lojas/gateways; pós-Criador para validar taxas, comissões in-app, testes fechados e políticas atuais das opções novas.
**Campos obrigatórios (Criador e Juiz):** modelo de monetização, custos/comissões verificados em {FATOS_PESQUISA_RAPIDA}, requisitos obrigatórios das lojas-alvo e itens de publicação/compliance marcados como [ACAO_HUMANA].

### Complemento do Criador

```text
Lente (apps - monetização e regras de lojas): compare modelos de monetização viáveis (freemium, assinatura, compra única, B2B ou cobrança web quando permitida) já contemplando custos de conta de desenvolvedor, comissões das lojas, justificativa de permissões sensíveis e requisitos obrigatórios de aprovação (exclusão de conta, privacidade, classificação etária, Sign in with Apple se houver login social no iOS, restaurar compras se houver IAP e assinatura de código/notarização se desktop).
```

### Complemento do Advogado Blue

```text
Lente (apps - monetização e regras de lojas): mostre previsibilidade de receita, alinhamento entre valor recorrente e cobrança e caminho limpo para aprovação nas lojas sem retrabalho.
```

### Complemento do Advogado Red

```text
Lente (apps - monetização e regras de lojas): ataque risco de rejeição na App Store/Google Play (app fino igual a webview, falta de exclusão de conta dentro do app, contorno indevido de billing in-app, permissão sem justificativa), ausência de Sign in with Apple com login social no iOS, falta de restaurar compras com IAP, falta de assinatura de código/notarização no desktop, barreira de teste fechado em contas pessoais novas, comissões das lojas (verificadas em {FATOS_PESQUISA_RAPIDA}) destruindo a margem ou assinatura para problema pontual.
```

### Complemento do Juiz

```text
Lente (apps - monetização e regras de lojas): ao fechar a etapa, trave modelo de monetização, custos/comissões verificados em {FATOS_PESQUISA_RAPIDA}, requisitos obrigatórios das lojas-alvo e itens de publicação/compliance marcados como [ACAO_HUMANA].
```

## Sub-referência: apps - plataforma, stack e dados

**Etapa:** escolha de plataforma, stack técnica, backend/BaaS, offline/sincronização e custos variáveis | **Boca:** NÃO
**Busca (Orquestrador):** pré-Criador se o briefing já citar stacks/BaaS; pós-Criador para validar preços, limites de plano gratuito e restrições das opções novas.
**Campos obrigatórios (Criador e Juiz):** 1 stack principal e backend/BaaS verificados em {FATOS_PESQUISA_RAPIDA}, estratégia de dados/offline, estimativa de custo/teto e riscos técnicos aceitos.

### Complemento do Criador

```text
Lente (apps - plataforma, stack e dados): compare stacks realmente distintas conforme o alvo e o fluxo de desenvolvimento com IA: (a) PWA/web app (sem fricção de loja), (b) cross-platform (React Native/Expo ou Flutter), (c) nativo (Swift/Kotlin) ou (d) desktop (Tauri/Electron). Defina backend/BaaS, estratégia de dados (online vs. offline-first) e teto de custo variável.
```

### Complemento do Advogado Blue

```text
Lente (apps - plataforma, stack e dados): mostre velocidade de entrega e manutenção (inclusive facilidade para IA editar código e rodar testes), cobertura das plataformas-alvo com menor retrabalho e custo previsível em escala inicial.
```

### Complemento do Advogado Red

```text
Lente (apps - plataforma, stack e dados): ataque excesso de engenharia (nativo duplo sem necessidade, microsserviços no dia 1), falta de acesso a hardware/push no iOS se escolher PWA onde não cabe, conflitos de sincronização offline sem regra de resolução, dependência de fornecedor, custo variável sem teto (leituras de banco, storage, tokens de IA) ou dependência de SDKs nativos quebradiços em atualizações.
```

### Complemento do Juiz

```text
Lente (apps - plataforma, stack e dados): ao fechar a etapa, trave 1 stack principal e backend/BaaS verificados em {FATOS_PESQUISA_RAPIDA}, estratégia de dados/offline, estimativa de custo/teto e riscos técnicos aceitos.
```

## Sub-referência: apps - plano executável para IA, segurança e regressão

**Etapa:** contrato técnico enxuto para construção de app por IA, segurança, anti-bug e regressão | **Boca:** NÃO
**Campos obrigatórios (Criador e Juiz):** 5 contratos compactos (marcando N/A no que não existir): arquitetura/API/estados, persistência/migração/versionamento, segurança/privacidade, invariantes anti-bug e suíte de regressão + build/assinatura.

### Complemento do Criador

```text
Lente (apps - plano executável para IA, segurança e regressão): gere 2 a 3 arquiteturas enxutas (sobrescreve 5-8) sem burocracia, cobrindo 5 contratos curtos (marque N/A no que não existir):
- (1) Regras de negócio desacopladas da UI, contratos de API/schema de banco e máquinas de estado de sessão/telas;
- (2) Persistência, migração segura de banco/estado local entre versões e compatibilidade retroativa de API ou política de atualização mínima;
- (3) Segurança e privacidade: autorização/RLS no servidor, tokens/sessão em Keychain/Keystore/HttpOnly, rate limit em auth/APIs pagas, zero segredos no APK/IPA/bundle, sanitização de inputs/uploads e exclusão real de conta/dados (LGPD);
- (4) Invariantes anti-bug: sem loading infinito, idempotência contra clique duplo/reconexão em ações críticas/pagamentos e tratamento seguro de timeout/offline;
- (5) Suíte contínua de fumaça e regressão (auth, fluxo principal, pagamento, migração; todo bug corrigido vira teste permanente) + critérios de build/assinatura.
```

### Complemento do Advogado Blue

```text
Lente (apps - plano executável para IA, segurança e regressão): mostre como o contrato impede a IA de adivinhar regras de negócio, evita regressões silenciosas entre entregas, protege dados do usuário desde a v1 e facilita a auditoria na construção.
```

### Complemento do Advogado Red

```text
Lente (apps - plano executável para IA, segurança e regressão): ataque falhas reais de apps feitos por IA: especificação inchada que estoura contexto, preço/acesso validado só no cliente, tokens salvos em texto plano (localStorage/AsyncStorage) ou chaves no bundle, abuso de custo sem rate limit em auth/LLM, botão de excluir conta que deixa anexos/histórico órfãos, duplicação de cobrança sem idempotência e mudança de API quebrando binários antigos instalados.
```

### Complemento do Juiz

```text
Lente (apps - plano executável para IA, segurança e regressão): ao fechar, trave os 5 blocos aplicáveis (N/A no que não existir) para alimentar o bloco de handoff em 4 linhas, pronto para construção e auditoria.
```
