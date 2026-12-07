# Propensão de Contratação

## Visão geral

Este projeto estima a chance de um cliente contratar um depósito a prazo, usando informações do cliente e o histórico de campanhas anteriores.

## Problema de negócio

Uma equipa comercial pode usar o modelo para ordenar clientes e decidir quem será considerado primeiro numa campanha. A previsão mostra padrões observados no passado; não garante uma contratação nem prova que uma característica cause a contratação.

## Dados

O arquivo `data/bank-full.csv` tem 45.211 clientes de campanhas de marketing direto de um banco português. Os dados foram organizados por data, entre maio de 2008 e novembro de 2010. A coluna `y` informa se houve contratação. O arquivo `data/bank-names.txt` descreve as variáveis. `data/bank.csv` é uma amostra menor da base completa.

O modelo usa informações do cliente e campanhas anteriores (`pdays`, `previous`, `poutcome`). Retiramos `duration`, `campaign`, `contact`, `day` e `month`, pois só são conhecidos durante ou depois da campanha que queremos planejar. O valor `pdays = -1` significa que não houve contato anterior; o notebook trata esse caso separadamente.

## Como foi feito

O notebook verifica tipos de dados, valores ausentes e repetidos, distribuição das contratações e possíveis valores extremos. Depois, separa os dados em treino (80%) e teste (20%), mantendo a mesma proporção de contratantes nos dois grupos.

As variáveis numéricas têm valores ausentes preenchidos pela mediana; para a regressão logística também são colocadas numa escala comparável. As variáveis categóricas têm ausências preenchidas pela categoria mais comum e são convertidas para números. Essas etapas ocorrem dentro do processo de treino para evitar que informações do teste influenciem o modelo.

## Modelos comparados

- Regressão Logística: ponto de partida para comparação.
- Floresta Aleatória: combina várias árvores de decisão.
- Gradient Boosting: combina árvores em sequência para corrigir erros anteriores.

Os modelos foram comparados por validação cruzada em cinco partes dos dados de treino. A tabela mostra a média das cinco avaliações.

## Como entender as métricas

- **Acurácia:** parte de todas as previsões que acertou. Sozinha, pode ser enganosa quando poucos clientes contratam.
- **Precisão:** entre os clientes indicados como prováveis contratantes, quantos de fato contrataram.
- **Revocação:** entre todos os clientes que contrataram, quantos o modelo encontrou.
- **F1:** combina precisão e revocação numa só medida; valores baixos indicam dificuldade em uma ou nas duas.
- **ROC-AUC:** mede a capacidade de ordenar contratantes acima de não contratantes. 0,5 é semelhante a uma escolha aleatória; 1,0 representa separação perfeita.

| Modelo | Acurácia | Precisão | Revocação | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 0,7110 | 0,2235 | 0,5935 | 0,3246 | 0,7125 |
| Floresta Aleatória | 0,8631 | 0,3985 | 0,3344 | 0,3636 | 0,7120 |
| Gradient Boosting | 0,8931 | 0,6746 | 0,1657 | 0,2660 | 0,7352 |

Gradient Boosting foi escolhido por ter a maior ROC-AUC média na validação cruzada. No teste separado, com o limite padrão de 0,5, obteve acurácia 0,8937, precisão 0,6964, revocação 0,1626, F1 0,2636 e ROC-AUC 0,7402.

Em termos simples: entre os clientes apontados pelo modelo, cerca de 70% contrataram. Mas o modelo encontrou apenas cerca de 16% de todos os clientes que contrataram. A matriz de confusão teve 7.910 acertos entre quem não contratou, 172 acertos entre quem contratou, 75 falsos alarmes e 886 contratações não identificadas. Portanto, o limite padrão deixa passar muitos clientes; a equipa deve escolher um limite de acordo com o número de contatos que consegue fazer e o custo de perder oportunidades.

## Explicações do modelo

O SHAP ajuda a entender quais variáveis mais influenciaram as previsões. Os gráficos mostram a influência geral, o efeito de cada variável numa previsão específica e como as variáveis principais se relacionam com as previsões. Uma influência positiva empurra a previsão em direção à contratação; uma influência negativa afasta a previsão.

## Como o SHAP explica as previsões

O SHAP mostra quanto cada variável contribuiu para a previsão de um cliente. Ele compara a previsão com um valor de referência e divide a diferença entre as variáveis, considerando diferentes combinações delas.

A ideia é:

Previsão do modelo = valor de referência + soma das contribuições SHAP

Uma contribuição SHAP positiva aumenta a previsão em direção à contratação. Uma contribuição negativa a reduz. O método considera diferentes combinações porque o efeito de uma variável pode depender das outras.

Neste projeto, os gráficos mostram:

- **Barras:** quais variáveis mais influenciam as previsões, em média.
- **Resumo em pontos:** como cada variável aumenta ou reduz as previsões nos clientes analisados.
- **Cascata:** como as variáveis contribuíram para a previsão de um cliente específico.
- **Dependência:** como a contribuição de uma variável muda conforme seu valor.

No Gradient Boosting usado aqui, as contribuições somam a saída bruta do modelo, em escala de log-odds. Elas não representam pontos percentuais de probabilidade. Uma contribuição positiva empurra a previsão para uma chance maior de contratação; uma negativa, para uma chance menor.

O SHAP explica como o modelo usa os dados. Não prova que uma variável cause a contratação nem garante o resultado de uma campanha futura.

## Principais achados

O resultado positivo de uma campanha anterior foi a variável de maior influência média (0,1624). Em seguida aparecem idade (0,1553), saldo (0,1491), indicadores de financiamento imobiliário (0,1386 e 0,1104) e dias desde o contato anterior (0,1046). No modelo, clientes com campanha anterior bem-sucedida, idade e saldo relativamente maiores, sem financiamento imobiliário e com histórico favorável tendem a receber previsões mais altas. Esses padrões não demonstram causa e efeito.

O modelo pode ajudar a ordenar clientes para uma campanha piloto, mas não informa quem será persuadido pelo contato. Para medir o efeito da campanha, é necessário comparar grupos com e sem contato de forma controlada. Os dados são antigos e podem refletir as decisões comerciais da época; o desempenho precisa ser reavaliado com dados atuais antes do uso.