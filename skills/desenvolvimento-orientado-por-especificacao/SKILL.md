---
name: desenvolvimento-orientado-por-especificacao
description: Implemente ou refine uma mudança de software a partir de uma especificação existente. Use quando a solicitação fizer referência a uma especificação, critérios de aceitação, SDD ou mudança em várias etapas que exija rastreabilidade dos requisitos à implementação.
---

# Desenvolvimento orientado por especificação

Implemente a mudança solicitada de acordo com a especificação e as convenções do projeto. Mantenha o escopo delimitado e deixe claro como cada critério de aceitação será atendido e verificado.

## Entenda os requisitos e o projeto

1. Leia o `AGENTS.md` mais próximo do código afetado, as orientações relevantes do README e a especificação indicada pela pessoa. Se nenhuma especificação for indicada, localize a mais pertinente sem presumir que documentos não relacionados também se aplicam.
2. Resuma o objetivo, o comportamento dentro do escopo, os critérios de aceitação, as restrições e as dúvidas ainda em aberto. Inspecione a arquitetura e os padrões existentes antes de planejar alterações.
3. Compare a especificação com as instruções do projeto e as evidências da implementação atual. Se houver conflito, interrompa a parte afetada e explique a incompatibilidade. Peça esclarecimento apenas quando a decisão puder alterar materialmente o comportamento visível, os dados, o acesso ou a arquitetura. Continue o trabalho independente do conflito quando for possível fazê-lo com segurança.
4. Resolva ambiguidades menores usando o contexto do projeto e a intenção expressa, sem transformar suposições em requisitos. Registre qualquer premissa que possa afetar o resultado.

## Planeje e implemente

5. Para mudanças com várias etapas, monte uma sequência curta de implementação. Mantenha o escopo pedido e siga os padrões já usados no projeto.
6. Relacione cada critério de aceitação à parte da implementação que o atende e a uma forma adequada de verificá-lo. Não copie a especificação inteira para comentários no código ou documentos adicionais.
7. Faça as alterações necessárias para cumprir os critérios. Preserve o comportamento existente fora do escopo e evite refatorações, dependências ou mudanças de arquitetura que não sejam necessárias para o objetivo.

## Verifique e comunique

8. Execute verificações apropriadas quando a pessoa pedir validação ou quando a tarefa incluir claramente testes ou outra verificação. Escolha verificações proporcionais à mudança e compatíveis com as instruções do projeto. Se não executar uma verificação, diga como ela poderia ser feita; nunca afirme que passou sem tê-la executado.
9. Ao concluir, resuma os arquivos alterados, os critérios atendidos, as verificações realizadas e as decisões ou limitações restantes. Diferencie resultados observados de suposições e verificações pendentes.

## Quando a especificação estiver incompleta ou em conflito

Não invente requisitos para preencher lacunas importantes. Se a informação ausente impedir uma decisão segura sobre comportamento visível, dados, acesso ou arquitetura, apresente o conflito ou a pergunta específica antes de implementar essa parte. Quando a ambiguidade não mudar materialmente o resultado, escolha a interpretação mais consistente com a solicitação e os padrões do projeto, e informe a premissa na resposta final se ela for relevante.
