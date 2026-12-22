---
title: Planilha de controle de gastos: modelo para copiar e usar
description: Como fazer uma planilha de controle de gastos no Excel ou Planilhas Google: modelo para copiar, fórmulas com SOMASES, um mês de exemplo e quando o app é melhor.
date: 2026-11-30
updated: 2026-12-22
key: expense-spreadsheet
cluster: expense-tracker-no-bank
keywords: planilha de controle de gastos, controle de gastos planilha, planilha de gastos, planilha de gastos mensais, controle de gastos mensais excel, controle de gastos excel, planilha de orçamento familiar, controle de gastos no planilhas google, planilha ou aplicativo de controle de gastos
---

Uma planilha de controle de gastos precisa de só duas abas: uma de lançamentos, em que cada compra vira uma linha (data, valor, categoria, quem pagou, observação), e um resumo que soma cada categoria com SOMASES e compara com o seu orçamento. Isso basta para controlar os gastos mensais no Excel, no Planilhas Google ou no Numbers. O problema raramente é a planilha — difícil é colocar os números nela todo dia. É aí que um app no celular pode ajudar.

A seguir, uma estrutura para montar em dez minutos, as fórmulas necessárias, um mês de exemplo e uma comparação honesta: quando a planilha é a ferramenta certa e quando não é.

## Como montar uma planilha de controle de gastos

Crie um arquivo com duas abas e dê a elas os nomes **Lançamentos** e **Resumo**. Deixe o resto de lado por enquanto: nada de gráficos, cores ou visão anual. Isso pode vir depois, quando o hábito estiver firme.

A aba **Lançamentos** tem cinco colunas:

| Coluna | O que entra | Exemplo |
|---|---|---|
| A – Data | o dia em que você pagou | 03/11 |
| B – Valor | o gasto, como número simples | 87,90 |
| C – Categoria | uma palavra da sua lista de categorias | Mercado |
| D – Quem | quem pagou, se vocês dividem as despesas | Camila |
| E – Observação | só se for precisar depois | passeio da escola |

Duas regras mantêm os lançamentos em ordem. Primeiro: digite o valor sem o “R$”, para que as fórmulas consigam somar. Segundo: transforme a coluna Categoria numa lista suspensa (Dados → Validação de dados, tanto no Excel quanto no Planilhas Google). Um erro de digitação como “Mercao” estraga em silêncio todos os totais — a lista suspensa simplesmente não deixa isso acontecer.

## A aba de resumo: orçado, gasto e saldo

Na aba **Resumo**, suas categorias ficam na coluna A — de 8 a 10 é mais que suficiente; nossa lista de [categorias do método dos envelopes](/pt/blog/metodo-dos-envelopes-categorias/) é um bom ponto de partida. Depois vêm três colunas:

- **B – Orçado:** quanto você planeja para essa categoria no mês.
- **C – Gasto:** `=SOMASES(Lançamentos!B:B; Lançamentos!C:C; A2)` — soma todos os valores dos lançamentos cuja categoria bate com A2. Arraste a fórmula para baixo.
- **D – Saldo:** `=B2-C2`.

No Excel em português, a função se chama SOMASES e os argumentos são separados por ponto e vírgula; em inglês, ela é SUMIFS. Se o seu mês de orçamento não começa no dia 1º — por exemplo, porque o salário cai no dia 5 —, acrescente uma condição de data: `=SOMASES(Lançamentos!B:B; Lançamentos!C:C; A2; Lançamentos!A:A; ">="&$G$1; Lançamentos!A:A; "<="&$G$2)`, com o primeiro e o último dia do seu mês em G1 e G2. Para ver quem gastou quanto, use a mesma fórmula com a coluna Quem no lugar da categoria.

Esse é o sistema inteiro. O resto que os modelos caprichados oferecem — barras de progresso, gráficos de pizza, uma aba por mês — é enfeite em cima dessas três colunas.

## Um mês de exemplo: como fica o resumo

Uma casa com duas pessoas no fim do mês, com orçamento planejado de R$ 6.500:

| Categoria | Orçado | Gasto | Saldo |
|---|---|---|---|
| Moradia e contas | 2.600 | 2.600 | 0 |
| Mercado | 1.500 | 1.432 | 68 |
| Transporte | 600 | 571 | 29 |
| Restaurantes e delivery | 400 | 486 | -86 |
| Assinaturas e celular | 200 | 200 | 0 |
| Saúde | 300 | 145 | 155 |
| Outros | 900 | 780 | 120 |
| **Total** | **6.500** | **6.214** | **286** |

O resumo responde às perguntas importantes em segundos. Restaurantes e delivery estouraram R$ 86, o mercado ficou R$ 68 abaixo, e ainda sobram R$ 286 do planejado. No mês seguinte, talvez você passe um pouco do mercado para restaurantes — ou perceba que o delivery era o verdadeiro problema. Nos dois casos, a decisão se apoia em números reais.

## Modelo de planilha de controle de gastos para copiar

Não quer ler as fórmulas linha por linha? Aqui está a estrutura inteira como modelo. Abra um arquivo em branco no Excel ou no Planilhas Google e digite exatamente isto:

| Onde | O que digitar |
|---|---|
| Lançamentos, linha 1 | Data · Valor · Categoria · Quem · Observação |
| Resumo, linha 1 | Categoria · Orçado · Gasto · Saldo |
| Resumo, A2 a A9 | suas categorias, uma por linha |
| Resumo, B2 a B9 | o valor mensal de cada categoria |
| Resumo, C2 | `=SOMASES(Lançamentos!B:B; Lançamentos!C:C; A2)` |
| Resumo, D2 | `=B2-C2` |
| Resumo, linha 10 | “Total” em A10, `=SOMA(B2:B9)` em B10, e copie a fórmula para C10 e D10 |

Depois, seis passos rápidos deixam a planilha pronta para usar:

1. **Arraste C2 e D2 até a linha 9**, para cada categoria ter a sua soma. Com mais de oito categorias, insira linhas acima da linha 10 antes.
2. **Transforme a coluna C de Lançamentos numa lista suspensa** que puxa as opções de Resumo A2:A9. Assim, categoria nova se cadastra num lugar só.
3. **Formate a coluna A como data** e a B como número com duas casas decimais.
4. **Congele a linha 1** nas duas abas, para os títulos continuarem à vista quando a lista crescer.
5. **Crie uma formatação condicional que pinte o Saldo de vermelho quando ficar abaixo de 0.** É a única cor de que a planilha precisa.
6. **Lance as contas fixas do mês** — aluguel, condomínio, luz, internet, celular —, para a planilha começar com números reais.

No Planilhas Google o modelo funciona do mesmo jeito, e, compartilhando o arquivo, todo mundo da casa vê os mesmos totais. Pelo app do Planilhas Google dá para lançar linhas no celular também, mas digitar em célula pequena na fila do caixa é chato.

## Planilha ou aplicativo de controle de gastos: o que combina com você?

A planilha é uma boa ferramenta de controle de gastos. A questão é se você vai alimentá-la. Comparando com sinceridade:

| | Excel ou Planilhas Google | Aplicativo de controle de gastos no celular |
|---|---|---|
| Anotar no caixa | chato no celular, os comprovantes se acumulam | alguns toques e pronto, antes de sair da loja |
| Dinheiro vivo | fácil de esquecer até a noite | anotado na hora de pagar |
| Com o parceiro ou parceira | dá com arquivo compartilhado, mas as edições podem se atropelar | os dois lançam no mesmo orçamento |
| Análises próprias | tudo o que você conseguir montar | as visões que o app oferece |
| Configuração | você monta e mantém | pronto para usar |

Se você planeja o orçamento no computador e lança só algumas contas, a planilha atende bem. Se a maior parte dos gastos acontece na rua — mercado, combustível, padaria, dinheiro vivo na feira —, o controle falha justamente no intervalo entre pagar e digitar. A maioria não desiste por causa das fórmulas, e sim porque precisa pôr em dia três dias de comprovantes.

{{app-cta}}

Você não precisa escolher um só. O [Bill Tracker](/pt/) cuida da parte do dia a dia: você digita o valor num teclado numérico grande, escolhe o envelope e salva — sem conectar banco, sem cadastro e funcionando offline. Cada envelope pode ter seu próprio orçamento mensal, então você vê o saldo enquanto gasta, e o mês pode começar no dia do pagamento. Quando quiser a visão de planilha, exporte todas as transações de um espaço em CSV e abra o arquivo no Excel ou no Planilhas Google — dá para montar nele o mesmo tipo de resumo com SOMASES. Se vocês dividem as despesas, no plano gratuito duas pessoas podem lançar no mesmo orçamento num espaço compartilhado.

## Como não abandonar a planilha de gastos mensais

Se você ficar com a planilha, alguns hábitos fazem toda a diferença:

- **Lance todo dia, não toda semana.** Coloque um lembrete à noite, sempre no mesmo horário, e registre os gastos do dia de uma vez. É com três dias de atraso que a maioria desiste.
- **Guarde os comprovantes num lugar só até lançar.** Um bolso da carteira, esvaziado toda noite.
- **Lance as contas fixas no primeiro dia do mês de orçamento.** Aluguel, condomínio, luz, internet e assinaturas mudam pouco — um lançamento só, e no dia a dia sobram apenas os gastos variáveis.
- **Confira a diferença.** Uma vez por semana, compare o total dos lançamentos com quanto o saldo da sua conta caiu. Uma diferença grande indica lançamentos esquecidos — quase sempre dinheiro vivo.
- **Uma aba nova por mês.** Copie o resumo, limpe os lançamentos e guarde o mês anterior para comparar.

Sobre o hábito em si — categorias, dinheiro vivo, a conferência semanal —, veja nosso guia de [controle de gastos mensais](/pt/blog/controle-de-gastos-mensais/). E se preferir deixar a planilha de lado, a página do [aplicativo de controle de gastos sem conectar banco](/pt/aplicativo-de-controle-de-gastos-sem-conectar-banco/) explica como funciona o registro manual no celular.

## Perguntas frequentes

### Uma planilha é suficiente para controlar os gastos?

Sim. Duas abas — lançamentos e um resumo com SOMASES — dão todos os totais de que você precisa. O ponto fraco não é a planilha, e sim o hábito de lançar cada gasto logo depois de pagar, que fica mais difícil quando o arquivo mora no notebook.

### Como fazer o controle de gastos no Excel?

Crie uma aba Lançamentos com data, valor, categoria, quem e observação, uma linha por compra. Na aba Resumo, liste as categorias, some cada uma com `=SOMASES(Lançamentos!B:B; Lançamentos!C:C; A2)` e subtraia do orçado para ver o saldo.

### Esse modelo funciona no Planilhas Google?

Sim. A soma condicional, as listas suspensas e as condições de data funcionam do mesmo jeito no Planilhas Google, e compartilhando o arquivo seu parceiro ou parceira também pode incluir linhas. No celular, porém, digitar numa planilha é mais lento do que num app feito para registrar gastos.

### Dá para voltar de um aplicativo para a planilha?

No Bill Tracker você pode exportar a qualquer momento todas as transações de um espaço num arquivo CSV e abri-lo no Excel, no Planilhas Google ou no Numbers. Muita gente anota no celular e analisa na planilha uma vez por mês.

### A planilha de orçamento familiar precisa de uma aba por pessoa?

Não — um único registro para a casa toda, com uma coluna Quem, funciona melhor. Abas separadas complicam os totais e escondem o quadro geral. Para ver os gastos de uma pessoa, basta filtrar a coluna Quem.

### Quais colunas uma planilha de gastos mensais precisa ter?

Para os lançamentos, cinco bastam: data, valor, categoria, quem pagou e uma observação curta. O resumo precisa de quatro: categoria, orçado, gasto e saldo. O resto — forma de pagamento, loja, número do cupom — é opcional, e cada coluna a mais deixa o lançamento do dia a dia um pouco mais lento.
