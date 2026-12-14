---
name: analise-de-dados
description: Inspecione e analise dados tabulares ou estruturados, responda a perguntas com cálculos rastreáveis e prepare fluxos reproduzíveis de limpeza ou transformação. Use em tarefas com SQL, CSV, planilhas, métricas ou qualidade de dados.
---

# Análise de dados

Responda à pergunta com cálculos reproduzíveis e conclusões proporcionais às evidências. Preserve os dados de origem e deixe explícitas as definições, os filtros e as limitações que afetam os resultados.

## Entenda os dados e as restrições

1. Leia as instruções aplicáveis do projeto e identifique a fonte de dados, o esquema, a granularidade de cada linha, as unidades, o período coberto e as restrições de acesso.
2. Não deduza o significado de uma coluna apenas pelo nome. Consulte documentação, consultas de origem ou definições disponíveis. Se um conceito importante continuar ambíguo, esclareça a dúvida ou declare a premissa usada.
3. Preserve os dados originais. Trabalhe em uma cópia ou use consultas somente de leitura, a menos que a pessoa peça explicitamente para alterar os dados. Antes de uma transformação, entenda os efeitos, a possibilidade de reversão e o escopo da alteração.
4. Antes de calcular ou combinar tabelas, avalie a qualidade pertinente: contagem de linhas, chaves duplicadas, valores ausentes, tipos e unidades incompatíveis, cobertura de datas e cardinalidade das junções. Investigue anomalias que possam alterar a resposta; não aplique correções silenciosas.

## Calcule com definições explícitas

5. Defina cada métrica, incluindo numerador, denominador, unidade e população considerada. Registre filtros, exclusões, agrupamentos, regras para valores ausentes e períodos usados.
6. Use consultas ou cálculos reproduzíveis. Escolha um método adequado à pergunta e preserve precisão suficiente para evitar erros de arredondamento. Verifique se as junções, agregações e filtros mantêm a granularidade esperada.
7. Para métricas temporais, esclareça a janela e a referência de datas; considere fuso horário, limites do período e dados atrasados quando isso puder afetar o resultado.
8. Separe fatos medidos de interpretação. Indique incertezas, limitações de amostragem, dados desatualizados, grupos incompletos ou suprimidos e qualquer restrição que possa mudar a conclusão.

## Proteja informações e entregue resultados úteis

9. Minimize a exposição de dados sensíveis. Evite apresentar registros individuais quando agregados forem suficientes e nunca revele credenciais, tokens ou segredos. Compartilhe somente os campos necessários para responder.
10. Apresente uma resposta concisa com método, resultados principais, fonte ou consulta usada e ressalvas relevantes. Inclua próximos passos quando ajudarem a resolver limitações ou aprofundar a análise.
11. Para limpeza ou transformação, descreva as alterações, como validou o resultado e quais são as implicações para recuperação ou reversão. Não declare que a transformação foi validada se as verificações não foram executadas.

