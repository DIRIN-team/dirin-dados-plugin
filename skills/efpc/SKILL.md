---
name: efpc
description: Entidade fechada de previdência complementar (EFPC, fundo de pensão) no DIRIN Dados, com carteira, planos, déficit ou superávit e passivo atuarial, inclusive a taxa de juros de cada plano. Use quando a pessoa perguntar sobre um fundo de pensão brasileiro, como PREVI, PETROS ou FUNCEF, ou sobre os planos de uma entidade. Limites, alertas, comparação e preparação de reunião têm skills próprias.
---

# EFPC

1. Ache a sigla com `buscar_ente`. A sigla da base pode diferir do nome usual: a PREVI, do Banco do Brasil, é `PREVI/BB`. Pergunte qual é só quando restar dúvida.
2. Escolha a consulta pelo pedido:
   - visão geral, investimentos, segmentos, planos, gestoras: `ficha_efpc`;
   - classes de ativo, fundos, títulos, ações, bancos ou crédito: `carteira`, com `efpc` e, para o detalhe, `lista`;
   - quais planos estão em déficit: `alertas`, com `efpc`, pelo balancete;
   - valor atuarial do déficit ou superávit, provisões, cobertura, taxa de juros, tábua, duração e participantes: `passivo_efpc`;
   - limites da norma e concentração em fundos: `enquadramento_efpc`;
   - limites e alvo da política por plano: `politica`, com `efpc`;
   - regime especial, limite ultrapassado e outros alertas: `alertas`, com `efpc`.
3. Responda primeiro ao que foi perguntado. Acrescente outra consulta só quando necessária à resposta.

## Leitura do dado

- O resultado é de cada plano. Cite o plano, a modalidade (benefício definido, contribuição variável ou contribuição definida) e o CNPB quando houver nomes parecidos.
- O equilíbrio técnico de `ficha_efpc` e o déficit de `alertas` vêm do balancete mensal. O déficit ou superávit de `passivo_efpc` vem da avaliação atuarial, com ano próprio em cada plano. A avaliação pode não trazer todos os planos, e os números das duas bases podem diferir: informe a base e a data de cada um, sem somar nem misturar.
- Cobertura é o patrimônio de cobertura dividido pelas provisões matemáticas. Para comparar planos de tamanhos diferentes, use o percentual.
- O enquadramento é leitura da norma sobre o dado declarado, sem valor de parecer jurídico ou de auditoria. Inclua essa ressalva uma vez em cada resposta com apontamento.

## Em toda consulta

- Faça uma consulta por vez. Consultas simultâneas na mesma conta são recusadas com "Há consultas em andamento"; nesse caso, espere e repita.
- Informe na resposta a competência ou a data do dado, a fonte e o link da tela, como vieram na consulta. Datas diferentes na mesma resposta aparecem ao lado de cada número.
- Use os números da consulta. Se um dado não veio, diga que não consta na resposta. Ausência de apontamento ou de alerta não prova regularidade.
- Lista cortada em 20 linhas: diga quantos itens ficaram de fora e indique o link da tela.
- Limite diário, plano sem acesso ou sessão vencida: mostre a mensagem recebida. Não complete com dados de outra origem sem avisar.
- Não recomende compra, venda ou troca de gestor.
