# Sub-referência: jogos - plano executável para IA, segurança e regressão

**Etapa:** contrato técnico enxuto para construção de jogo por IA, segurança, anti-bug e regressão | **Boca:** NÃO
**Campos obrigatórios (Criador e Juiz):** 5 contratos compactos (marcando N/A no que não se aplicar): Arquitetura/Determinismo, Save/Resiliência, Segurança, Invariantes Anti-Bug e Suíte de Regressão + Critérios de Build.

## Complemento do Criador

```text
Lente (jogos - plano executável para IA, segurança e regressão): gere 2 a 3 arquiteturas enxutas (sobrescreve 5-8) sem burocracia, cobrindo 5 contratos curtos (marque N/A no que não existir):
- (1) Lógica pura desacoplada da renderização, máquinas de estado, constantes/schemas (JSON/CSV), RNG com seed fixa e fixed timestep/clamp de dt (quando tempo real);
- (2) Save/load versionado com validação de schema e escrita atômica (ou checksum quando a plataforma não tiver escrita atômica nativa);
- (3) Segurança: zero segredos no build, autoridade no servidor (se online/ranking) e sanitização de inputs/saves/seeds;
- (4) Invariantes anti-bug: sem NaN, sem recurso negativo, sem atravessar colisão em FPS baixo e sem soft-lock;
- (5) Suíte contínua de fumaça e regressão (todo bug corrigido vira teste permanente) + critérios de build.
```

## Complemento do Advogado Blue

```text
Lente (jogos - plano executável para IA, segurança e regressão): mostre como o contrato impede a IA de adivinhar regras, permite testar o core loop de forma determinística sem abrir tela e reduz regressões silenciosas entre turnos.
```

## Complemento do Advogado Red

```text
Lente (jogos - plano executável para IA, segurança e regressão): ataque falhas reais de produção com IA: especificação inchada que estoura a janela, lógica acoplada ao loop visual impedindo teste headless, testes flaky por RNG/dt solto, trapaça/estado crítico confiando no cliente web/online e saves antigos quebrando após update.
```

## Complemento do Juiz

```text
Lente (jogos - plano executável para IA, segurança e regressão): ao fechar, trave os 5 blocos aplicáveis (N/A no que não existir) para alimentar o bloco de handoff em 4 linhas na síntese final, pronto para construção e auditoria.
```
