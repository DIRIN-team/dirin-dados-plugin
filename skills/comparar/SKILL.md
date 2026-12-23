---
name: comparar
description: Comparação de duas a quatro entidades do mesmo tipo, RPPS ou EFPC, pela composição da carteira por segmento no DIRIN Dados. Use quando a pessoa pedir para comparar municípios, estados, institutos de previdência ou fundos de pensão.
---

# Comparação

1. Ache cada entidade com `buscar_ente`, uma por vez: CNPJ para RPPS, sigla para EFPC. A sigla da base pode diferir do nome usual: a PREVI, do Banco do Brasil, é `PREVI/BB`.
2. Chame `comparar` com `cnpjs` para RPPS ou `efpcs` para EFPC. A consulta não mistura os dois tipos. Com mais de quatro entidades, peça à pessoa que escolha até quatro.
3. Mostre uma tabela com uma linha por segmento e uma coluna por entidade, em percentual. Depois, aponte as maiores diferenças em pontos percentuais.

## Leitura do dado

- Compare proporções, sem ordenar quem está melhor. O patrimônio não vem em `comparar`; está em `buscar_ente`.
- Para EFPC, `comparar` já traz cobertura das provisões e número de planos em déficit, pelo balancete.
- Confira se a competência é a mesma. Sendo diferente, informe a de cada entidade.
- Para limites da norma, política ou passivo de cada plano, use as consultas de cada entidade e apresente os resultados lado a lado.
- Diferença de alocação não indica erro nem qualidade da gestão.

## Em toda consulta

- Faça uma consulta por vez. Consultas simultâneas na mesma conta são recusadas com "Há consultas em andamento"; nesse caso, espere e repita.
- Informe na resposta a competência ou a data do dado, a fonte e o link da tela, como vieram na consulta. Datas diferentes na mesma resposta aparecem ao lado de cada número.
- Use os números da consulta. Se um dado não veio, diga que não consta na resposta. Ausência de apontamento ou de alerta não prova regularidade.
- Lista cortada em 20 linhas: diga quantos itens ficaram de fora e indique o link da tela.
- Limite diário, plano sem acesso ou sessão vencida: mostre a mensagem recebida. Não complete com dados de outra origem sem avisar.
- Não recomende compra, venda ou troca de gestor.
