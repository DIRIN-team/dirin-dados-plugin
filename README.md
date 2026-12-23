# DIRIN Dados

Consulte regimes próprios de previdência social (RPPS), entidades fechadas de previdência complementar (EFPC) e fundos de investimento em uma conversa com o Claude. Cada resposta traz fonte, data e link da tela no DIRIN Dados.

## Exemplos de perguntas

- Como está dividida a carteira do RPPS de Vitória?
- Quais posições de Vitória estão fora da política de investimentos?
- Compare as carteiras de PREVI e PETROS por segmento.
- Quais planos da PETROS estão em déficit?
- Tenho reunião com o RPPS de Vitória. Prepare um resumo de uma página.
- Quais RPPS têm as maiores aplicações no BB Previdenciário Renda Fixa Perfil?

## Consultas

- RPPS: patrimônio, porte, Certificado de Regularidade Previdenciária (CRP), Pró-Gestão, carteira, enquadramento na Resolução CMN 5.272, política de investimentos e alertas.
- EFPC: investimentos, planos, enquadramento na Resolução CMN 4.994, política de investimentos, passivo atuarial e alertas.
- Fundos: carteira publicada na CVM, gestor, retorno e investidores entre RPPS e EFPC.
- Comparação: duas a quatro entidades do mesmo tipo, pela composição da carteira por segmento.

## Fontes

CADPREV, para RPPS; PREVIC, para EFPC; CVM, para fundos.

## Acesso

Conta no DIRIN Dados com assinatura Pro de RPPS, EFPC ou ambas. São 300 consultas por dia para cada pessoa, com até 20 linhas por lista. Carteira, enquadramento, alertas, política e passivo exigem a assinatura do tipo da entidade consultada.

Depois de instalar o plugin, conecte o DIRIN Dados em "Conectores" e entre com sua conta.

## Dados enviados

O plugin se conecta a um endereço, `https://dados.dirin.com.br/api/mcp`. O DIRIN Dados recebe a consulta e registra entidade ou fundo, aplicativo, horário, duração e resultado. O texto da conversa não chega ao DIRIN Dados. O Claude recebe seu e-mail e as respostas às consultas.

As consultas não alteram dados da conta. O plugin não executa programas no computador.

## Ressalvas

O enquadramento é leitura da norma sobre o dado declarado, sem valor de parecer jurídico ou de auditoria. As respostas não são recomendação de investimento.

## Licença

MIT, para os arquivos deste plugin. Os dados seguem os termos de uso do DIRIN Dados: https://dados.dirin.com.br/termos.

## Contato

contato@dirin.com.br
