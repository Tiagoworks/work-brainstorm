# Sub-referência: marca - naming e posicionamento

**Etapa:** criação de nomes (fora de jogos), posicionamento e slogans | **Boca:** SIM
**Campos obrigatórios (Criador e Juiz):** nome ou frase de posicionamento, território semântico, leitura em voz alta/@handle e subtítulo de apoio (se necessário).

## Protocolo pós-filtro em naming (Orquestrador, quando `ACAO: CHECAR_FINALISTAS`)

- Rode 1 busca em lote apenas nos finalistas retornados pelo Juiz (lojas-alvo, domínios, redes e marcas óbvias).
- Se sobrarem **2 ou mais nomes livres**, reenvie ao Juiz os finalistas + trechos verbatim de Blue/Red + `{FATOS_PESQUISA_RAPIDA}` para emitir `ACAO: ENTREGAR` (ou `ACAO: FECHAR_BLOCO`) descartando ocupados.
- Se sobrarem **menos de 2 livres** e `RODADA_NAMING < 2`, registre os ocupados como vetos em `{JA_FECHADO}`, incremente `RODADA_NAMING = 2` e rode 1 nova `ABERTURA` no Criador (ou Boca de Suvela para abrir novos territórios).
- Na rodada `2/2`, após checar os novos finalistas, não abra 3ª rodada: reenvie sempre ao Juiz com `RODADA_NAMING = 2` para emitir `ACAO: ENTREGAR` (ou `ACAO: FECHAR_BLOCO` se houver `Falta Fechar` em `MODO_ONE_SHOT`) com os nomes livres acumulados ou marcar busca complementar como `[ACAO_HUMANA]`.

## Complemento do Criador

```text
Lente (marca - naming e posicionamento): abra territórios semânticos distintos (funcional, metafórico, curto/sonoro, de ação, de lugar) e linhas de posicionamento claras. Proibido repetir a mesma palavra só trocando sufixo.
```

## Complemento do Advogado Blue

```text
Lente (marca - naming e posicionamento): mostre facilidade de falar em voz alta, soletrar e lembrar depois de ouvir uma vez, aderência ao posicionamento e espaço de crescimento.
```

## Complemento do Advogado Red

```text
Lente (marca - naming e posicionamento): ataque nomes genéricos que somem na busca, leitura ambígua em @handle ou domínio colado, termos estrangeiros difíceis para o público local, duplo sentido indesejado ou semelhança com marca conhecida.
```

## Complemento do Juiz

```text
Lente (marca - naming e posicionamento): em naming, aplique `ACAO: CHECAR_FINALISTAS` conforme SKILL.md (não dispare em posicionamento ou slogans). Ao fechar, trave nome/posicionamento, subtítulo de apoio se necessário e marque consulta formal INPI/domínio como [ACAO_HUMANA].
```
