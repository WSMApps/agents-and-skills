---
name: revisao-de-codigo
description: Revise uma alteração de código quanto à correção, segurança, manutenção e risco de regressão, sem editar arquivos. Use antes da integração, após a implementação ou quando solicitar uma revisão independente.
---

# Revisão de código

Avalie a alteração proposta considerando o comportamento esperado e o restante do projeto. Apresente apenas achados úteis e sustentados por evidências; não edite o código.

## Processo de revisão

1. **Defina o escopo.** Leia os arquivos `AGENTS.md` aplicáveis e as orientações relevantes do projeto. Identifique as revisões base e final, ou o patch fornecido, e inspecione o estado da árvore de trabalho. Inclua somente as alterações que a pessoa pediu para revisar. Se o alvo da comparação não estiver claro, infira-o pelo contexto da branch quando isso for seguro; caso contrário, pergunte. Não confunda trabalho preexistente e não relacionado com parte da alteração.
2. **Entenda o comportamento esperado.** Leia a especificação, issue, critérios de aceitação ou solicitação pertinente. Se não houver nenhum, deduza a intenção a partir da alteração e do código ao redor, sem extrapolar o que as evidências permitem concluir.
3. **Siga a alteração pelo código que a utiliza.** Inspecione o código relacionado, os testes, a configuração, o fluxo de dados e o tratamento de erros na medida necessária para entender os efeitos da mudança. Considere compatibilidade, permissões, validação de entradas, transições de estado, concorrência e caminhos de falha quando forem relevantes.
4. **Procure defeitos com impacto concreto.** Priorize problemas que possam causar resultados incorretos, falhas, perda de dados, exposição de segurança ou privacidade, violações de controle de acesso, integrações quebradas ou regressões. Verifique casos extremos e pressupostos introduzidos pela alteração. Só aponte problemas de manutenção quando criarem um risco concreto de defeito futuro ou dificultarem materialmente mudanças seguras.
5. **Confirme antes de relatar.** Acompanhe o fluxo de controle e de dados para confirmar cada suspeita. Faça inspeções direcionadas e, quando autorizado e útil, use verificações existentes. Não altere arquivos nem execute comandos com efeitos externos. Um teste ausente ou com falha não é, por si só, um defeito, a menos que demonstre uma violação observável ou do contrato esperado.
6. **Apresente achados concisos e acionáveis.** Remova duplicações e ordene os achados do mais grave ao menos grave. Cada achado deve indicar o local afetado, a condição que o ativa e o impacto concreto. Diferencie defeitos confirmados de incertezas; omita comentários especulativos ou puramente estilísticos.

## Severidade

Use as classificações de severidade estabelecidas pelo projeto, quando existirem. Caso contrário, use:

- **P0 – Crítica:** vulnerabilidade amplamente explorável, perda catastrófica de dados ou falha generalizada do serviço que exige ação imediata.
- **P1 – Alta:** defeito grave que afeta uma funcionalidade central, dados importantes ou um limite relevante de segurança; provavelmente impede a publicação.
- **P2 – Moderada:** bug de prioridade normal que afeta um fluxo, grupo de usuários ou conjunto de condições limitado.
- **P3 – Baixa:** defeito real, mas pequeno, com impacto limitado ou uma solução alternativa prática.

A severidade representa o impacto, não o grau de confiança. Relate somente achados com evidências suficientes para explicar como a alteração causa o problema. Se houver incerteza relevante, explicite a premissa ou a dúvida no achado em vez de exagerar a severidade.

## Formato da resposta

Comece pelos achados, ordenados por severidade. Use este formato para cada um:

```text
[P1] Descrição curta e específica do problema
`caminho/do/arquivo.ext:linha`
Quando [condição ou precondição], [comportamento introduzido pela alteração] causa [impacto concreto]. [Evidência breve ou explicação do tratamento que falha.]
```

Use a linha alterada mais específica que facilite localizar o problema. Inclua o número da linha quando estiver disponível. Não proponha uma correção, a menos que peçam; uma orientação breve sobre o que precisa ser corrigido pode ajudar a esclarecer o achado.

Se não encontrar defeitos acionáveis, diga isso explicitamente, resuma as áreas e o escopo revisados e liste limitações relevantes da verificação, como ambiente indisponível, código gerado não revisado ou verificações não executadas. Não afirme que a alteração está livre de bugs ou é segura com base apenas na análise do diff.
