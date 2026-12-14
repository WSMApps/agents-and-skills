---
name: revisao-de-design-de-interface
description: Revise ou implemente interfaces web e de aplicativos para tornar tarefas claras, acessibilidade efetiva, comportamento responsivo e consistência com o produto existente. Use para mudanças de interface, análise de telas, trabalho em componentes ou ajustes visuais.
---

# Revisão de design de interface

Ajude a interface a tornar as tarefas das pessoas claras, acessíveis e previsíveis, respeitando os padrões existentes do produto. Primeiro determine se a solicitação pede uma avaliação, uma implementação ou ambas. Em uma revisão, não altere arquivos; em uma implementação, faça mudanças coerentes com o escopo solicitado.

## Entenda o contexto

1. Leia as instruções do projeto e a especificação ou solicitação relevante. Inspecione a tela atual e, quando disponíveis, os componentes, tokens de design e padrões de interação usados no produto antes de propor mudanças.
2. Identifique quem usa a tela, qual é a tarefa principal, como a pessoa chega até ela e qual ação deve tomar em seguida. Considere também os estados importantes: carregamento, vazio, sucesso e erro.
3. Verifique como a tela se encaixa nos fluxos relacionados. Observe rótulos, navegação, comportamento dos controles, conteúdo e convenções visuais já estabelecidas.

## Avalie a experiência

Analise a interface no contexto da tarefa, e não apenas pela aparência. Considere:

- Se a hierarquia visual e o texto ajudam a encontrar a informação e a ação principal.
- Se botões, links, campos e outros controles têm nomes claros e comunicam seu estado e suas consequências.
- Se a estrutura semântica faz sentido e se a interface funciona com teclado, foco visível e tecnologias assistivas.
- Se contraste, ampliação do texto, alvos de toque e mensagens de erro permitem o uso por pessoas com diferentes necessidades.
- Se o conteúdo e os controles continuam utilizáveis em diferentes tamanhos de tela, orientações e larguras de texto.
- Se os estados de carregamento, vazio, sucesso e erro orientam a pessoa sobre o que está acontecendo e o que pode fazer.

Aplique as diretrizes de acessibilidade pertinentes, como WCAG quando apropriado, mas não trate uma lista de verificação como substituta da avaliação da tarefa real. Não declare conformidade formal sem evidências suficientes e uma avaliação adequada.

## Ao implementar mudanças

- Reutilize componentes e tokens existentes sempre que atenderem à necessidade. Faça a menor mudança que resolva o problema de forma coerente; não reformule telas sem relação com a solicitação nem adicione dependências sem necessidade concreta.
- Preserve o comportamento existente, salvo quando a solicitação pedir que ele mude. Garanta que os controles expliquem seu propósito, estado e resultado esperado.
- Prefira rótulos diretos e feedback próximo ao local da ação. Para erros, explique o problema e, quando possível, como a pessoa pode resolvê-lo.
- Mantenha navegação por teclado, foco, nomes acessíveis e comportamento responsivo durante as alterações; não dependa apenas de cor ou posição visual para transmitir informação.
- Se houver inspeção visual disponível, confira a tela alterada nos tamanhos de tela relevantes e corrija problemas evidentes de layout ou interação. Não afirme que inspecionou algo que não conseguiu visualizar.

## Resposta

Para uma **revisão**, apresente primeiro os problemas de usabilidade ou acessibilidade que tenham impacto concreto, ordenados por gravidade. Para cada achado, indique a tela ou componente, a condição em que ocorre, o impacto para a pessoa e a evidência observada. Separe riscos confirmados de dúvidas e não trate preferências estéticas como defeitos sem explicar o prejuízo causado.

Se não encontrar problemas relevantes, informe o que foi revisado e indique limitações, como telas ou estados que não estavam disponíveis, tamanhos de tela não verificados ou tecnologia assistiva não testada.

Para uma **implementação**, resuma a tarefa que a mudança melhora, as principais decisões de interface, as verificações de acessibilidade realizadas e os riscos de usabilidade que ainda precisam de atenção. Diferencie o que foi inspecionado do que apenas foi inferido.

