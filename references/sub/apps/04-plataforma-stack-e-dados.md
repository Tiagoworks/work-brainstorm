# Sub-referência: apps - plataforma, stack e dados

**Etapa:** escolha de plataforma, stack técnica, backend/BaaS, offline/sincronização e custos variáveis | **Boca:** NÃO
**Busca (Orquestrador):** pré-Criador se o briefing já citar stacks/BaaS; pós-Criador para validar preços, limites de plano gratuito e restrições das opções novas.
**Campos obrigatórios (Criador e Juiz):** 1 stack principal e backend/BaaS verificados em {FATOS_PESQUISA_RAPIDA}, estratégia de dados/offline, estimativa de custo/teto e riscos técnicos aceitos.

## Complemento do Criador

```text
Lente (apps - plataforma, stack e dados): compare stacks realmente distintas conforme o alvo e o fluxo de desenvolvimento com IA: (a) PWA/web app (sem fricção de loja), (b) cross-platform (React Native/Expo ou Flutter), (c) nativo (Swift/Kotlin) ou (d) desktop (Tauri/Electron). Defina backend/BaaS, estratégia de dados (online vs. offline-first) e teto de custo variável.
```

## Complemento do Advogado Blue

```text
Lente (apps - plataforma, stack e dados): mostre velocidade de entrega e manutenção (inclusive facilidade para IA editar código e rodar testes), cobertura das plataformas-alvo com menor retrabalho e custo previsível em escala inicial.
```

## Complemento do Advogado Red

```text
Lente (apps - plataforma, stack e dados): ataque over-engineering (nativo duplo sem necessidade, microsserviços no dia 1), falta de acesso a hardware/push no iOS se escolher PWA onde não cabe, conflitos de sincronização offline sem regra de resolução, vendor lock-in, custo variável sem teto (leituras de banco, storage, tokens de IA) ou dependência de SDKs nativos quebradiços em atualizações.
```

## Complemento do Juiz

```text
Lente (apps - plataforma, stack e dados): ao fechar a etapa, trave 1 stack principal e backend/BaaS verificados em {FATOS_PESQUISA_RAPIDA}, estratégia de dados/offline, estimativa de custo/teto e riscos técnicos aceitos.
```
