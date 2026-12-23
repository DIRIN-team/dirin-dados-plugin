---
name: rpps
description: Regime próprio de previdência (RPPS) de estado ou município no DIRIN Dados, com patrimônio, porte, CRP, Pró-Gestão, gestoras e carteira. Use quando a pessoa perguntar sobre a previdência dos servidores ou os investimentos de um município ou estado brasileiro. Limites, alertas, comparação e preparação de reunião têm skills próprias.
---

# RPPS

1. Ache o CNPJ do ente com `buscar_ente`, pelo nome com a UF ("Vitória ES"). Se um resultado coincide com o nome e a UF pedidos, siga com esse resultado. Pergunte só quando restar dúvida. O patrimônio e a UF ajudam a distinguir homônimos.
2. Escolha a consulta pelo pedido:
   - visão geral, patrimônio, porte, CRP, Pró-Gestão, gestoras: `ficha_ente`;
   - classes de ativo, fundos, títulos, ações, bancos ou crédito: `carteira`, com `lista` para o detalhe;
   - limites da norma: `enquadramento`;
   - meta de rentabilidade, limites e alvo da política: `politica`;
   - fundo com selo de risco, registro cancelado ou posição fora da política: `alertas`. A lista traz os dispositivos fora da política, sem os ativos; para competência da carteira, meta e alvo, use `politica`.
3. Responda primeiro ao que foi perguntado. Acrescente outra consulta só quando necessária à resposta.

## Leitura do dado

- Norma e política são checagens separadas. Uma posição pode estar dentro da Resolução CMN 5.272 e fora da política do próprio RPPS. Diga qual das duas está em questão.
- "Limites de 0% a 0%" com posição na carteira indica dispositivo sem limite na política. Informe o dispositivo e os percentuais, sem concluir sobre a causa.
- A carteira é a declarada no DAIR, por competência. A política é a do DPIN do ano. Cite os dois períodos quando usar os dois.
- O enquadramento é leitura da norma sobre o dado declarado, sem valor de parecer jurídico ou de auditoria. Inclua essa ressalva uma vez em cada resposta com apontamento.

## Em toda consulta

- Faça uma consulta por vez. Consultas simultâneas na mesma conta são recusadas com "Há consultas em andamento"; nesse caso, espere e repita.
- Informe na resposta a competência ou a data do dado, a fonte e o link da tela, como vieram na consulta. Datas diferentes na mesma resposta aparecem ao lado de cada número.
- Use os números da consulta. Se um dado não veio, diga que não consta na resposta. Ausência de apontamento ou de alerta não prova regularidade.
- Lista cortada em 20 linhas: diga quantos itens ficaram de fora e indique o link da tela.
- Limite diário, plano sem acesso ou sessão vencida: mostre a mensagem recebida. Não complete com dados de outra origem sem avisar.
- Não recomende compra, venda ou troca de gestor.
