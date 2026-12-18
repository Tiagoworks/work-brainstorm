# Sub-referência: sites - stack, plano executável para IA e regressão

**Etapa:** escolha de stack/hospedagem e contrato técnico enxuto para construção de site por IA | **Boca:** NÃO
**Busca (Orquestrador):** pré-Criador se o briefing já citar hospedagem/CMS; pós-Criador para validar planos gratuitos, limites de banda/build e preços das opções novas.
**Campos obrigatórios (Criador e Juiz):** stack + hospedagem verificadas e 5 contratos compactos (marcando N/A no que não se aplicar): Tokens/Breakpoints, Conversão/UTMs, Segurança, Invariantes Anti-Bug e Regressão/Build.

## Complemento do Criador

```text
Lente (sites - stack, plano executável para IA e regressão): gere 2 a 3 arquiteturas enxutas (sobrescreve 5-8) aderentes ao porte real (estático, Astro, Next.js/React ou CMS/no-code se o cliente editar sozinho), cobrindo 5 contratos curtos (marque N/A no que não existir):
- (1) Tokens visuais, breakpoints (320px/768px/1280px+) e mapa de seções/componentes;
- (2) Fluxos de conversão (WhatsApp pré-preenchido, agenda ou formulário com estados loading/erro/sucesso e preservação de UTMs);
- (3) Segurança: zero segredos no front, validação server-side/anti-spam, sanitização contra XSS e headers básicos;
- (4) Invariantes anti-bug: sem overflow horizontal, links/CTAs válidos, imagens com alt e fallback;
- (5) Regressão a cada alteração: checagem mobile/desktop, envio real de formulário/CTA e build limpo.
```

## Complemento do Advogado Blue

```text
Lente (sites - stack, plano executável para IA e regressão): mostre simplicidade de deploy e manutenção, custo previsível de hospedagem e clareza para qualquer IA editar seções sem quebrar o restante da página.
```

## Complemento do Advogado Red

```text
Lente (sites - stack, plano executável para IA e regressão): ataque falhas reais de sites feitos por IA: over-engineering (framework pesado para página estática simples), lock-in ou limite oculto de banda/CMS, formulário sem anti-spam ou sem destino confiável de lead, webhook/chave exposta no front e perda de UTMs em tráfego pago.
```

## Complemento do Juiz

```text
Lente (sites - stack, plano executável para IA e regressão): ao fechar, trave 1 stack e hospedagem verificadas em {FATOS_PESQUISA_RAPIDA} mais os 5 blocos aplicáveis (N/A no que não existir) para alimentar o bloco de handoff em 4 linhas, pronto para construção e auditoria.
```
