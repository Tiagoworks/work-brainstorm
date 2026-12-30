# Marca (Naming, Ofertas e Campanhas)

Selecione apenas a seção da etapa em debate.

## Sub-referência: marca - naming e posicionamento

**Etapa:** criação de nomes (fora de jogos), posicionamento e slogans | **Boca:** SIM
**Campos obrigatórios (Criador e Juiz):** nome ou frase de posicionamento, território semântico, leitura em voz alta/@handle e subtítulo de apoio (se necessário).

### Protocolo pós-filtro em naming (Orquestrador, quando `ACAO: CHECAR_FINALISTAS`)

- Rode 1 busca em lote apenas nos finalistas retornados pelo Juiz (lojas-alvo, domínios, redes e marcas óbvias).
- Se sobrarem **2 ou mais nomes livres**, reenvie ao Juiz os finalistas + trechos verbatim de Blue/Red + `{FATOS_PESQUISA_RAPIDA}` para emitir `ACAO: ENTREGAR` (ou `ACAO: FECHAR_BLOCO`) descartando ocupados.
- Se sobrarem **menos de 2 livres** e `RODADA_NAMING < 2`, registre os ocupados como vetos em `{JA_FECHADO}`, incremente `RODADA_NAMING = 2` e rode 1 nova `ABERTURA` no Criador (ou Boca de Suvela para abrir novos territórios).
- Na rodada `2/2`, após checar os novos finalistas, não abra 3ª rodada: reenvie sempre ao Juiz com `RODADA_NAMING = 2` para emitir `ACAO: ENTREGAR` (ou `ACAO: FECHAR_BLOCO` se houver `Falta Fechar` em `MODO_ONE_SHOT`) com os nomes livres acumulados ou marcar busca complementar como `[ACAO_HUMANA]`.

### Complemento do Criador

```text
Lente (marca - naming e posicionamento): abra territórios semânticos distintos (funcional, metafórico, curto/sonoro, de ação, de lugar) e linhas de posicionamento claras. Proibido repetir a mesma palavra só trocando sufixo.
```

### Complemento do Advogado Blue

```text
Lente (marca - naming e posicionamento): mostre facilidade de falar em voz alta, soletrar e lembrar depois de ouvir uma vez, aderência ao posicionamento e espaço de crescimento.
```

### Complemento do Advogado Red

```text
Lente (marca - naming e posicionamento): ataque nomes genéricos que somem na busca, leitura ambígua em @handle ou domínio colado, termos estrangeiros difíceis para o público local, duplo sentido indesejado ou semelhança com marca conhecida.
```

### Complemento do Juiz

```text
Lente (marca - naming e posicionamento): em naming, aplique `ACAO: CHECAR_FINALISTAS` conforme protocolo acima (teto de 2 rodadas na Seção 3 do `SKILL.md`) (não dispare em posicionamento ou slogans). Ao fechar, trave nome/posicionamento, subtítulo de apoio se necessário e marque consulta formal INPI/domínio como [ACAO_HUMANA].
```

## Sub-referência: marca - ofertas e precificação

**Etapa:** empacotamento comercial, combos, precificação percebida e garantias | **Boca:** NÃO
**Busca (Orquestrador):** pós-Criador (ou pré-Criador se não houver referência no briefing) para checar faixas de preço reais do nicho.
**Campos obrigatórios (Criador e Juiz):** empacotamento principal, preço/escada comercial, o que entra e fica fora da oferta e redutor de risco (garantia/entrada).

### Complemento do Criador

```text
Lente (marca - ofertas e precificação): proponha estruturas diferentes de oferta comercial (entrada enxuta, combo, pacote fechado, garantia/redutor de risco) focadas no valor percebido pelo cliente.
```

### Complemento do Advogado Blue

```text
Lente (marca - ofertas e precificação): mostre clareza de retorno para quem compra, coerência entre preço e esforço/custo estimado e facilidade de explicar o valor sem malabarismo.
```

### Complemento do Advogado Red

```text
Lente (marca - ofertas e precificação): ataque oferta confusa, guerra de preço que esmaga margem, promessa exagerada difícil de entregar ou atrito alto na primeira compra.
```

### Complemento do Juiz

```text
Lente (marca - ofertas e precificação): ao fechar a etapa, trave empacotamento principal, preço/escada comercial, o que entra e fica fora da oferta e redutor de risco (garantia/entrada).
```

## Sub-referência: marca - campanhas, conversão e parcerias

**Etapa:** campanhas, anúncios pagos, funis e parcerias | **Boca:** SIM
**Busca (Orquestrador):** pós-Criador (ou pré-Criador se citar nicho saturado) para checar promessas repetidas por concorrentes.
**Campos obrigatórios (Criador e Juiz):** ângulo vencedor, temperatura de tráfego, peça de prova real e teste mínimo (canal, público, variável testada e métrica de corte).

### Complemento do Criador

```text
Lente (marca - campanhas, conversão e parcerias): gere opções de eixos distintos (ex.: ângulo de objeção direta, demonstração antes/depois real, oferta de entrada ou collab com audiência complementar), declarando sempre temperatura de tráfego, peça de prova e canal/métrica de corte.
```

### Complemento do Advogado Blue

```text
Lente (marca - campanhas, conversão e parcerias): mostre gancho compreensível nos primeiros 3 segundos, prova concreta que derruba a objeção principal e custo baixo para isolar a variável no teste mínimo.
```

### Complemento do Advogado Red

```text
Lente (marca - campanhas, conversão e parcerias): ataque promessa genérica igual à de todo concorrente, desalinhamento com tráfego frio vs. quente, risco de bloqueio por política de anúncios, falta de prova ou funil longo com vazamento.
```

### Complemento do Juiz

```text
Lente (marca - campanhas, conversão e parcerias): ao fechar, trave ângulo vencedor, promessa sem exageros, estrutura de prova e teste mínimo (canal, público, variável testada e métrica de corte).
```
