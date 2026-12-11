# Work Brainstorm

Motor multiagente de brainstorming, ideação, decisão estratégica e naming. A skill conduz projetos completos do zero ao plano fechado ou resolve uma etapa específica, carregando referências sob demanda para manter o contexto enxuto.

## Como funciona

A operação segue dois modos, definidos pelo tipo de pedido na entrada:

- **Modo Conversa:** o trabalho avança um bloco por vez com um Caderno Vivo (`Ja Fechado`, `Em Debate Agora`, `Falta Fechar`). Ideias trazidas pelo usuário entram preservadas e sem identificação de autoria na lista avaliada, garantindo comparação em pé de igualdade com as opções novas.
- **Modo One-Shot:** a skill recebe a premissa completa com restrições e percorre as etapas nos bastidores até entregar a ideia consolidada, os cortes justificados e o bloco de passagem para execução.

### Os cinco papéis isolados

1. **Boca de Suvela (sob demanda):** roda sem acesso ao briefing para gerar de 40 a mais de 1000 faíscas cruas quando a etapa pede divergência pesada. Usa blocos ortogonais e bloqueio de lugares-comuns na abertura.
2. **Criador:** seleciona faíscas do banco bruto, preserva sem rótulo as ideias do usuário e monta de 5 a 8 opções de eixos estruturais distintos (ou 2 a 3 arquiteturas enxutas nos planos executáveis), preenchendo os campos obrigatórios da etapa.
3. **Advogado Blue:** defende todos os itens um por um no formato `Mecanismo concreto -> Efeito real | Depende de: ...`, sem adicionar dados fora das entradas.
4. **Advogado Red:** critica todos os itens um por um, classifica o risco principal em `[FATAL]` ou `[CONTORNAVEL]`, marca afirmações sem fonte como `[NAO_VERIFICADO]` e aponta clones como `[REPETICAO_DISFARCADA]`.
5. **Juiz Imparcial:** avalia apenas os itens numerados, a defesa do Blue, o ataque do Red, as travas do Caderno e os fatos verificados em pesquisa rápida, sem acesso ao histórico da conversa nem às preferências do usuário.

Antes de acionar o Juiz, o Orquestrador verifica se Blue e Red cobriram todos os itens (`N/N`). Apenas o Orquestrador executa buscas na web sob demanda, e na primeira interação a skill pede confirmação antes de ler referências, pesquisar ou disparar subagentes.

## Arquitetura de roteamento

O pacote reúne 45 arquivos de referência organizados para carregar somente um arquivo ativo por etapa:

- **Três hubs multi-fase** (`jogos`, `apps` e `sites`), com indicação explícita de uso do Boca de Suvela e de busca prévia na tabela de etapas.
- **Nove domínios diretos** (`conteudo`, `ia-criativa`, `marca`, `produtos`, `educacao`, `eventos`, `tecnologia`, `vida` e `gestao`), roteados direto do `SKILL.md` para a sub-referência exata.
- **Quarenta e uma sub-referências especializadas** e o arquivo **`_boca-de-suvela.md`** acionado sob demanda.

## Instalação

Copie a pasta `work-brainstorm/` para o diretório de skills do seu ambiente (`.claude/skills/`, `.agents/skills/`, `.github/skills/` ou `.gemini/skills/`) ou importe `work-brainstorm.zip` pela aba **Releases**. Na primeira rodada de cada conversa, a skill solicita confirmação para usar subagentes isolados.

## Autor

Criado por [Tiagoworks](https://github.com/Tiagoworks) sob licença MIT.
