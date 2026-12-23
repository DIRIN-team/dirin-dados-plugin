---
name: enquadramento
description: Limites da Resolução CMN 5.272 (RPPS) ou 4.994 (EFPC) e da política de investimentos de uma entidade, no DIRIN Dados. Use quando a pessoa perguntar se uma carteira está enquadrada, qual limite foi ultrapassado, qual é a meta de rentabilidade ou o alvo da política de investimentos, ou quais posições descumprem a política.
---

# Enquadramento e política de investimentos

1. Ache a entidade com `buscar_ente`: CNPJ para RPPS, sigla para EFPC. Se um resultado coincide com o nome e a UF pedidos, siga com esse resultado. Pergunte só quando restar dúvida.
2. Separe as duas checagens:
   - limite da norma: `enquadramento` para RPPS, `enquadramento_efpc` para EFPC;
   - meta de rentabilidade, limites e alvo da política: `politica`, com `cnpj` ou `efpc`.
3. Pergunta que cita a norma ou a política pede uma consulta. Pergunta que não diz qual ("está tudo dentro?", "passou de algum limite?") pede as duas, com resultados em blocos separados.
4. Para cada apontamento, informe dispositivo, percentual da carteira, limite e, quando constar, valor.

## Leitura do dado

- Uma posição pode estar dentro da norma e fora da política da própria entidade. Diga qual das duas está em questão.
- Em RPPS, o nível do Pró-Gestão muda os limites. Cite o nível que veio na consulta.
- Em EFPC, há duas checagens: por plano e pela participação da entidade em cada fundo (art. 28). A contagem no início da resposta cobre só os planos. Leia as duas antes de dizer que nenhum limite foi ultrapassado.
- Na participação em fundo, cite o valor ao lado do percentual. Percentual alto pode vir de posição residual em fundo de patrimônio pequeno.
- "A conferir" significa que o dado público não permite afirmar a situação: não conte como limite ultrapassado.
- Em EFPC, a política traz limites e, quando houver, alvo por plano e segmento, sem meta de rentabilidade.
- Em EFPC, os limites por emissor (art. 27) não entram na consulta; estão na tela.
- "Limites de 0% a 0%" com posição na carteira indica dispositivo sem limite na política. Informe o dispositivo e os percentuais, sem concluir sobre a causa.
- Entidade sem política na base: diga que não consta no DIRIN Dados. A ausência não prova que a política não exista.
- A carteira e a política têm períodos próprios. Cite os dois.
- O enquadramento é leitura da norma sobre o dado declarado, sem valor de parecer jurídico ou de auditoria. Inclua essa ressalva uma vez em cada resposta com apontamento.

## Em toda consulta

- Faça uma consulta por vez. Consultas simultâneas na mesma conta são recusadas com "Há consultas em andamento"; nesse caso, espere e repita.
- Informe na resposta a competência ou a data do dado, a fonte e o link da tela, como vieram na consulta. Datas diferentes na mesma resposta aparecem ao lado de cada número.
- Use os números da consulta. Se um dado não veio, diga que não consta na resposta. Ausência de apontamento ou de alerta não prova regularidade.
- Lista cortada em 20 linhas: diga quantos itens ficaram de fora e indique o link da tela.
- Limite diário, plano sem acesso ou sessão vencida: mostre a mensagem recebida. Não complete com dados de outra origem sem avisar.
- Não recomende compra, venda ou troca de gestor.
