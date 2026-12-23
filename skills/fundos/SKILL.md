---
name: fundos
description: Fundo de investimento no DIRIN Dados, com carteira publicada na CVM, gestor, administrador, retorno em 12 e 24 meses e RPPS e EFPC investidores. Use quando a pessoa perguntar o que há na carteira de um fundo, quem investe ou o valor aplicado por um RPPS ou uma EFPC.
---

# Fundos

1. Com o nome do fundo, a primeira consulta devolve os candidatos com CNPJ. Com um só candidato cujo nome contém todas as palavras da pergunta e nenhuma palavra distintiva a mais ("Soberano", por exemplo), siga com esse CNPJ e informe o nome completo. Nos demais casos, mostre nome e CNPJ e pergunte qual é.
2. Repita a consulta com o CNPJ:
   - quem investe, valor e peso na carteira: `quem_investe_no_fundo`;
   - ativos do fundo, patrimônio, gestor e retorno: `carteira_fundo`.
3. Para a posição de uma entidade específica fora da lista dos 20 maiores, use `carteira` com `lista` em "fundos", pelo CNPJ do ente ou pela sigla da EFPC. Com a lista completa ("17 de 17"), diga que o fundo não consta naquela competência. Com a lista cortada em 20, diga que não foi possível confirmar.
4. Se a carteira do fundo for de cotas de outro fundo, repita `carteira_fundo` com o CNPJ do fundo investido para chegar aos ativos.

## Leitura do dado

- O peso informado é da carteira do investidor. Valor alto pode ser peso baixo em uma entidade grande: cite os dois.
- Cada investidor tem a própria competência, da última declaração. O total soma datas diferentes: diga isso ao citar o total.
- Os percentuais são sobre a soma da carteira. O patrimônio pode ser de outro mês: informe as duas datas.
- Em fundo com posição vendida ou alavancado, uma classe pode passar de 100% e outra ficar negativa.
- Retorno passado não indica retorno futuro. Informe a janela, de 12 ou 24 meses.

## Em toda consulta

- Faça uma consulta por vez. Consultas simultâneas na mesma conta são recusadas com "Há consultas em andamento"; nesse caso, espere e repita.
- Informe na resposta a competência ou a data do dado, a fonte e o link da tela, como vieram na consulta. Datas diferentes na mesma resposta aparecem ao lado de cada número.
- Use os números da consulta. Se um dado não veio, diga que não consta na resposta. Ausência de apontamento ou de alerta não prova regularidade.
- Lista cortada em 20 linhas: diga quantos itens ficaram de fora e indique o link da tela.
- Limite diário, plano sem acesso ou sessão vencida: mostre a mensagem recebida. Não complete com dados de outra origem sem avisar.
- Não recomende compra, venda ou troca de gestor.
