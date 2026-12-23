---
name: alertas
description: Alertas da carteira de um RPPS ou de uma EFPC no DIRIN Dados, como fundo com selo de risco ou registro cancelado na CVM, cota parada ou divergente e regime especial. Use quando a pessoa pedir pontos de atenção, problemas, riscos ou pendências de uma entidade.
---

# Alertas

1. Ache a entidade com `buscar_ente`: CNPJ para RPPS, sigla para EFPC. Se um resultado coincide com o nome e a UF pedidos, siga com esse resultado. Pergunte só quando restar dúvida.
2. Chame `alertas`, com `cnpj` ou `efpc`.
3. Abra com o total e a contagem de cada tipo. Depois, liste os itens por tipo, do maior valor para o menor. Com mais de cinco itens em um tipo, mostre cinco e diga quantos restam.
4. Detalhe só quando a pessoa pedir: o fundo, com `carteira_fundo`; o limite da norma, com a consulta de enquadramento; a posição fora da política, com `politica`; o déficit atuarial, com `passivo_efpc`.

## Leitura do dado

- Alertas de RPPS: selo de risco, registro cancelado, posição negativa, cota divergente da CVM, cota parada, classificação divergente e posição fora da política. Limite da Resolução CMN 5.272 não entra. Em pedido amplo, como "pontos de atenção", consulte também `enquadramento` e apresente o resultado em separado.
- Em RPPS, as posições fora da política não entram no total. Informe essas posições em separado, mesmo com zero alerta de carteira, da maior para a menor porcentagem.
- "Limites de 0% a 0%" indica dispositivo sem limite na política. Informe os percentuais, sem concluir sobre a causa.
- "Nenhuma posição fora da política, ou sem política do ano na base" não confirma que a carteira está dentro da política. Para saber, use `politica`.
- Alertas de EFPC: déficit técnico, regime especial, limite ultrapassado, concentração, selo de risco e registro cancelado.
- O mesmo fundo pode aparecer em mais de um tipo e, em EFPC, uma vez por plano. Agrupe por fundo, cite os planos e não some os valores entre tipos.
- Em cota divergente, calcule a diferença percentual entre as duas cotas e destaque as maiores entre as linhas recebidas.
- Cota parada ou divergente e classificação divergente comparam a declaração da entidade com a CVM. Descreva a diferença, sem concluir de quem é o erro.
- O déficit de EFPC vem do balancete mensal e é de cada plano. Cite o plano e o percentual das provisões.
- Alerta é ponto a verificar. Não apresente como irregularidade nem como perda.

## Em toda consulta

- Faça uma consulta por vez. Consultas simultâneas na mesma conta são recusadas com "Há consultas em andamento"; nesse caso, espere e repita.
- Informe na resposta a competência ou a data do dado, a fonte e o link da tela, como vieram na consulta. Datas diferentes na mesma resposta aparecem ao lado de cada número.
- Use os números da consulta. Se um dado não veio, diga que não consta na resposta. Ausência de apontamento ou de alerta não prova regularidade.
- Lista cortada em 20 linhas: diga quantos itens ficaram de fora e indique o link da tela.
- Limite diário, plano sem acesso ou sessão vencida: mostre a mensagem recebida. Não complete com dados de outra origem sem avisar.
- Não recomende compra, venda ou troca de gestor.
