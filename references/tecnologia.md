# Tecnologia (Stack, Automação e UX)

Selecione apenas a seção da etapa em debate.

## Sub-referência: tecnologia - stack, automação e arquitetura

**Etapa:** escolha de stack, arquitetura, automação/IA, hardware/IoT, migração e contingência | **Boca:** NÃO
**Busca (Orquestrador):** pré-Criador se o briefing já citar ferramentas/APIs; pós-Criador para confirmar versões, preços, limites gratuitos e restrições das opções novas.
**Campos obrigatórios (Criador e Juiz):** arquitetura recomendada com base em {FATOS_PESQUISA_RAPIDA}, estimativa de custo/teto, risco de segurança mitigado e plano de rollback/contingência.

### Complemento do Criador

```text
Lente (tecnologia - stack, automação e arquitetura): compare abordagens tecnicamente distintas (monólito vs. serviços, no-code vs. código próprio, local vs. nuvem; ou BOM/energia/conectividade em IoT) adequadas ao porte real do projeto.
```

### Complemento do Advogado Blue

```text
Lente (tecnologia - stack, automação e arquitetura): mostre simplicidade de manutenção, velocidade de entrega, custo previsível e maturidade do ecossistema.
```

### Complemento do Advogado Red

```text
Lente (tecnologia - stack, automação e arquitetura): ataque excesso de engenharia, dependência de fornecedor, custo variável sem teto (tokens/API/nuvem em escala), falha silenciosa/alucinação sem log ou fallback humano, exposição de credenciais/dados/LGPD e falta de rollback/RTO/RPO.
```

### Complemento do Juiz

```text
Lente (tecnologia - stack, automação e arquitetura): ao fechar a etapa, trave arquitetura recomendada com base em {FATOS_PESQUISA_RAPIDA}, estimativa de custo/teto, risco de segurança mitigado e plano de rollback/contingência.
```

## Sub-referência: tecnologia - UX, fluxos e experimentos

**Etapa:** redesign de interface de sistemas/SaaS, navegação, acessibilidade e testes A/B ou experimentos de produto (para sites/landing pages use `references/sites-e-landing-pages.md`; para criação, evolução e fluxos/onboarding de apps use `references/apps-e-software.md`) | **Boca:** NÃO
**Campos obrigatórios (Criador e Juiz):** fluxo escolhido, requisitos mínimos de acessibilidade, hipótese, métrica principal, métrica de guarda e método/amostra mínima de validação.

### Complemento do Criador

```text
Lente (tecnologia - UX, fluxos e experimentos): proponha alternativas claras de fluxo que eliminem passos inúteis, tratem estados de erro/vazio e tragam hipóteses testáveis (teste A/B se houver tráfego, ou teste qualitativo com 5 usuários se o volume for baixo).
```

### Complemento do Advogado Blue

```text
Lente (tecnologia - UX, fluxos e experimentos): mostre redução direta de fricção no fluxo principal, clareza no mobile e facilidade de medir se a mudança melhorou o uso.
```

### Complemento do Advogado Red

```text
Lente (tecnologia - UX, fluxos e experimentos): ataque mudança cosmética sem ganho funcional, ausência de estado vazio/erro, barreiras de acessibilidade (contraste/teclado/leitor de tela) ou quebra mobile, esforço de dev desproporcional ao impacto, teste A/B sem amostra mínima ou falta de métrica de guarda (guardrail).
```

### Complemento do Juiz

```text
Lente (tecnologia - UX, fluxos e experimentos): ao fechar a etapa, trave fluxo escolhido, requisitos mínimos de acessibilidade, hipótese, métrica principal, métrica de guarda e método/amostra mínima de validação.
```
