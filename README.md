# Work Brainstorm

Pedir ideias para uma IA costuma terminar sempre do mesmo jeito: ela elogia a sua primeira sugestão, gera variações parecidas e entrega um plano genérico que desmorona no primeiro teste prático. O **Work Brainstorm** é uma **Agent Skill** no padrão aberto `SKILL.md` criada para eliminar essa concordância automática por arquitetura. Ela conduz projetos do 0% ao 100% ou destrava uma etapa específica por meio de debate real entre subagentes isolados.

## Por que essa arquitetura funciona

Em vez de pedir para o mesmo modelo criar, elogiar e aprovar a própria resposta no mesmo fio de conversa, o Work Brainstorm separa os papéis em instâncias cegas e controla o que cada uma enxerga.

- **Ideias do usuário entram anônimas:** quando você traz sugestões próprias junto com o pedido, o Criador as coloca na mesma lista numerada sem rótulo de autoria. Defesa, crítica e julgamento avaliam o que você trouxe com o mesmo critério aplicado às opções novas, sem bajulação nem apagamento.
- **Cinco papéis isolados nos bastidores:**
  1. **Boca de Suvela (sob demanda):** roda sem ler o briefing para gerar de 40 a mais de 1000 faíscas cruas quando a etapa exige divergência pesada, usando blocos ortogonais e bloqueio de lugares-comuns na abertura.
  2. **Criador:** seleciona faíscas do banco bruto, preserva sem rótulo as ideias do usuário e monta de 5 a 8 opções de eixos estruturais distintos (ou 2 a 3 arquiteturas enxutas em planos executáveis), preenchendo os campos obrigatórios da etapa.
  3. **Advogado Blue:** defende todos os itens um por um no formato `Mecanismo concreto -> Efeito real | Depende de: ...`, sem inventar dados fora das entradas.
  4. **Advogado Red:** ataca todos os itens um por um, classifica o risco central em `[FATAL]` ou `[CONTORNAVEL]`, marca afirmações sem fonte como `[NAO_VERIFICADO]` e aponta cópias disfarçadas como `[REPETICAO_DISFARCADA]`.
  5. **Juiz Imparcial:** recebe somente a lista numerada, a defesa integral do Blue, a crítica integral do Red, as travas do Caderno e os fatos verificados em pesquisa rápida. Ele nunca lê o histórico da conversa nem o entusiasmo do usuário.
- **Gate de cobertura e controle de busca:** antes de chamar o Juiz, o Orquestrador confere se Blue e Red cobriram todos os itens (`N/N`) e executa buscas na web apenas quando necessário. Na primeira rodada da conversa, a skill pede consentimento explícito antes de abrir referências, pesquisar ou disparar subagentes.

## Dois modos de operação

A entrada do usuário define como a sessão corre:

- **Modo Conversa:** avança um bloco por vez com um **Caderno Vivo** (`Já Fechado`, `Em Debate Agora`, `Falta Fechar`) e uma Lista de Objetivos numerada. Decisões fechadas viram travas que o Red não rediscute e o Criador não repropõe, salvo reabertura explícita.
- **Modo One-Shot:** recebe a premissa completa com restrições e percorre as etapas nos bastidores até entregar a ideia consolidada, os cortes justificados e o bloco pronto para execução. Em projetos longos (0% a 100%), fecha até 2 objetivos por turno e pede confirmação curta para seguir.

Se você já tiver uma ideia pronta e quiser apenas testá-la contra furos, a skill pula Boca de Suvela e Criador, numera os pontos originais sem reescrever e manda direto para o confronto entre Blue, Red e Juiz.

## Roteamento modular com 45 referências

Para manter a janela de contexto enxuta mesmo em projetos complexos, o pacote carrega apenas **uma sub-referência ativa por etapa** e troca o arquivo ao mudar de bloco:

- **Três hubs multi-fase:** `jogos` (9 etapas, da premissa ao plano executável), `apps` (5 etapas, do conceito às regras de lojas e stack) e `sites` (5 etapas, de estrutura e copy a SEO e compliance).
- **Nove domínios diretos:** `conteudo`, `ia-criativa`, `marca`, `produtos`, `educacao`, `eventos`, `tecnologia`, `vida` e `gestao`, roteados direto do `SKILL.md` para a sub-referência exata.
- **Módulo de divergência:** `_boca-de-suvela.md`, carregado apenas quando a etapa pede volume alto de faíscas ou quando você solicita divergência ampla.

## Exemplos de pedidos que acionam a skill

```text
Quero criar um jogo indie roguelike de cartas com partidas de 10 minutos. Vamos planejar do zero ao plano fechado.
```

```text
Preciso escolher o nome de um SaaS de conciliação financeira para clínicas. Já tenho duas ideias: PulsoCaixa e MedSaldo. Traga alternativas melhores e compare tudo de igual para igual.
```

```text
Avalia esta proposta de curso online de automação com n8n por R$ 497 e aponta onde ela pode quebrar antes de eu gravar as aulas.
```

## Estrutura do repositório

```text
work-brainstorm/
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
└── references/
    ├── _boca-de-suvela.md
    ├── apps-e-software.md
    ├── jogos-e-mecanicas.md
    ├── sites-e-landing-pages.md
    ├── apps/          (5 etapas)
    ├── jogos/         (9 etapas)
    ├── sites/         (5 etapas)
    ├── conteudo/      (3 guias)
    ├── educacao/      (2 guias)
    ├── eventos/       (2 guias)
    ├── gestao/        (2 guias)
    ├── ia-criativa/   (3 guias)
    ├── marca/         (3 guias)
    ├── produtos/      (3 guias)
    ├── tecnologia/    (2 guias)
    └── vida/          (2 guias)
```

## Requisitos e instalação

Funciona em agentes compatíveis com o padrão **Agent Skills** que suportam despacho de subagentes isolados. Na primeira interação de cada conversa, a skill solicita confirmação antes de ativar os subagentes.

Baixe `work-brainstorm.zip` na aba **Releases** e importe pela interface de skills do seu ambiente, ou copie a pasta `work-brainstorm/` diretamente para o diretório de skills:

- **Chats e apps com suporte a Agent Skills (upload do `.zip`):** Claude (Claude.ai), Gemini (web e Chrome), ChatGPT (planos com Skills) e Grok Build
- **Claude Code:** `~/.claude/skills/work-brainstorm` ou `.claude/skills/work-brainstorm`
- **Google Antigravity, Codex, Grok Build, OpenCode, Roo Code e padrão aberto:** `.agents/skills/work-brainstorm`
- **Cursor:** `.cursor/skills/work-brainstorm`
- **GitHub Copilot e VS Code:** `.github/skills/work-brainstorm`
- **Gemini CLI:** `~/.gemini/skills/work-brainstorm` ou `.gemini/skills/work-brainstorm`

## Licença

Criado por [Tiagoworks](https://github.com/Tiagoworks) sob a licença MIT. Veja o texto integral em [LICENSE](LICENSE).
