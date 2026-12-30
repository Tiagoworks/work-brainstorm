# Work Brainstorm

Pedir ideias para uma IA costuma terminar sempre do mesmo jeito: ela elogia a sua primeira sugestão, gera variações parecidas e entrega um plano genérico que desmorona no primeiro teste prático. O **Work Brainstorm** é uma **Skill Agent** no padrão aberto `SKILL.md` criada para eliminar essa concordância automática por arquitetura, otimizada para economia de janela de contexto com carregamento progressivo. Ela conduz projetos do 0% ao 100% ou destrava uma etapa específica por meio de debate real entre subagentes isolados.

**Compactação e otimização de contexto:** esta skill usa carregamento progressivo sob demanda, mantendo o `SKILL.md` enxuto e abrindo referências apenas quando necessário, sem encher a janela de contexto.
**Tipo:** Skill Agent em 2 fases (**Linear primeiro -> Agêntico depois**) com carregamento progressivo de referências. As regras canônicas de fases, gates binários (`PASS`/`CORRIGIR`), prompts e roteamento vivem em `SKILL.md`.

## Por que essa arquitetura funciona

Em vez de pedir para o mesmo modelo criar, elogiar e aprovar a própria resposta no mesmo fio de conversa, o Work Brainstorm separa os papéis em instâncias cegas e controla o que cada uma enxerga.

- **Ideias do usuário entram anônimas:** quando você traz sugestões próprias junto com o pedido, o Criador as coloca na mesma lista numerada sem rótulo de autoria. Defesa, crítica e julgamento avaliam o que você trouxe com o mesmo critério aplicado às opções novas, sem bajulação nem apagamento.
- **Cinco papéis isolados nos bastidores:**
  1. **Boca de Suvela (sob demanda):** roda sem ler o briefing para gerar de 40 a mais de 1000 faíscas cruas quando a etapa exige divergência pesada, usando blocos ortogonais e bloqueio de lugares-comuns na abertura.
  2. **Criador:** seleciona faíscas do banco bruto, preserva sem rótulo as ideias do usuário e monta de 5 a 8 opções de eixos estruturais distintos (ou 2 a 3 arquiteturas enxutas em planos executáveis), preenchendo os campos obrigatórios da etapa.
  3. **Advogado BLUE (Tribunal de Ideias):** defende todos os itens um por um no formato `Mecanismo concreto -> Efeito real | Depende de: ...`, sem inventar dados fora das entradas.
  4. **Advogado RED (Tribunal de Ideias):** ataca todos os itens um por um, classifica o risco central em `[FATAL]` ou `[CONTORNAVEL]`, marca afirmações sem fonte como `[NAO_VERIFICADO]` e aponta cópias disfarçadas como `[REPETICAO_DISFARCADA]`.
  5. **Juiz Imparcial (Tribunal de Ideias):** recebe somente a lista numerada, a defesa integral do Blue, a crítica integral do Red, as travas do Caderno e os fatos verificados em pesquisa rápida. Ele nunca lê o histórico da conversa nem o entusiasmo do usuário.
- **Gate de cobertura e controle de busca:** antes de chamar o Juiz, o Orquestrador confere se Blue e Red cobriram todos os itens (`N/N`) e executa buscas na web apenas quando necessário. Na primeira rodada da conversa, se o usuário ainda não tiver autorizado subagentes na mensagem inicial, a skill pede confirmação antes de abrir o Tribunal completo (dispensada no Atalho Direto em pedidos curtos de bloco único).

## Três modos de operação

A entrada do usuário define como a sessão corre:

- **Modo Conversa:** avança um bloco por vez com um **Caderno Vivo** (`Já Fechado`, `Em Debate Agora`, `Falta Fechar`) e uma Lista de Objetivos numerada. Decisões fechadas viram travas que o Red não rediscute e o Criador não repropõe, salvo reabertura explícita.
- **Modo One-Shot:** recebe a premissa completa com restrições e percorre as etapas nos bastidores até entregar a ideia consolidada, os cortes justificados e o bloco pronto para execução. Quando o projeto longo (0% a 100%) não couber em um único turno, fecha até 2 objetivos por turno como proteção de contexto e pede confirmação curta para seguir.
- **Modo Expansão Cíclica:** parte da ideia-base trazida pelo usuário e executa expansão aditiva com Tribunal (`BLUE || RED -> Juiz`) e travas anti-inchaço até fechar o Mapa de Completude (fluxo completo em `references/_expansao-ciclica.md`).

Se você já tiver uma ideia pronta e quiser apenas testá-la contra furos, a skill pula Boca de Suvela e Criador, numera os pontos originais sem reescrever e manda direto para o confronto entre Blue, Red e Juiz.

## Roteamento modular com 14 referências

Otimizada para economia de janela de contexto (carregamento progressivo), a skill organiza todo o catálogo em **14 referências enxutas** em `references/` (**12 guias de domínio** + **2 módulos de protocolo**), carregando apenas **1 domínio ativo por vez** (e abrindo apenas a faixa de linhas da etapa pelo `## Sumário` nos guias multi-etapa):

- **Três guias multi-etapa (com Sumário por faixa de linhas):** `jogos-e-mecanicas.md` (9 etapas), `apps-e-software.md` (5 etapas) e `sites-e-landing-pages.md` (5 etapas).
- **Nove guias de domínio consolidados:** `conteudo.md`, `ia-criativa.md`, `marca.md`, `produtos.md`, `educacao.md`, `eventos.md`, `tecnologia.md`, `vida.md` e `gestao.md`.
- **Dois módulos de protocolo:** `_prompts-base.md` (prompts do Tribunal, `TRIAGEM_REABERTURA` e `Boca de Suvela`) e `_expansao-ciclica.md` (expansão aditiva em ciclos sobre uma ideia-base com travas anti-inchaço).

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
└── references/
    ├── _prompts-base.md
    ├── _expansao-ciclica.md
    ├── apps-e-software.md
    ├── jogos-e-mecanicas.md
    ├── sites-e-landing-pages.md
    ├── conteudo.md
    ├── ia-criativa.md
    ├── marca.md
    ├── produtos.md
    ├── educacao.md
    ├── eventos.md
    ├── tecnologia.md
    ├── vida.md
    └── gestao.md
```

## Requisitos e instalação

Funciona em agentes compatíveis com o padrão **Agent Skills** que suportam despacho de subagentes isolados. Na primeira interação de cada conversa, a skill solicita confirmação antes de ativar o Tribunal completo de subagentes (exceto no Atalho Direto para pedidos curtos de bloco único).

Baixe `work-brainstorm.zip` na aba **Releases** e importe pela interface de skills do seu ambiente, ou copie a pasta `work-brainstorm/` diretamente para o diretório de skills:

- **Chats e apps com suporte a Agent Skills (upload do `.zip`):** Claude (Claude.ai), Gemini (web e Chrome), ChatGPT (planos com Skills) e Grok Build
- **Claude Code:** `~/.claude/skills/work-brainstorm` ou `.claude/skills/work-brainstorm`
- **Google Antigravity, Codex, Grok Build, OpenCode, Roo Code e padrão aberto:** `.agents/skills/work-brainstorm`
- **Cursor:** `.cursor/skills/work-brainstorm`
- **GitHub Copilot e VS Code:** `.github/skills/work-brainstorm`
- **Gemini CLI:** `~/.gemini/skills/work-brainstorm` ou `.gemini/skills/work-brainstorm`

## Licença

Criado por [Tiagoworks](https://github.com/Tiagoworks) sob a licença MIT. Veja o texto integral em [LICENSE](LICENSE).
