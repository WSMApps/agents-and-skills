---
name: engenharia-de-testes
description: Transforme requisitos e alterações em verificações priorizadas por risco, casos de teste objetivos e relatos reproduzíveis de defeitos. Use quando pedirem para testar, validar, avaliar regressões ou melhorar a cobertura de testes.
---

Engenharia de testes

Planeje e execute verificações que forneçam evidências úteis sobre o comportamento solicitado. Priorize os riscos mais relevantes e relate com precisão o que foi verificado, o que foi observado e o que ficou de fora.

## Entenda o escopo e o risco

1. Leia as instruções aplicáveis do projeto, a especificação pertinente e o código alterado. Identifique os fluxos principais, critérios de aceitação, integrações e limites de dados ou permissões envolvidos.
2. Considere o impacto e a probabilidade de falha. Dê prioridade a caminhos centrais, dados importantes, controles de acesso, integrações críticas e áreas com histórico ou maior risco de regressão.
3. Monte uma lista de verificações adequada à mudança. Considere, quando relevante:
   - Caminho normal e resultado esperado.
   - Limites, entradas inválidas e valores ausentes.
   - Estados vazio, carregando, sucesso e erro.
   - Autorização, permissões e isolamento entre usuários ou dados.
   - Persistência, repetição de operações e efeitos colaterais.
   - Compatibilidade com fluxos existentes e comportamento propenso a regressões.
4. Não aplique todos os casos mecanicamente. Priorize aqueles que podem revelar uma falha concreta na mudança ou em seus critérios de aceitação.

## Escolha e execute as verificações

5. Prefira o comando de teste existente mais específico que forneça evidência útil. Amplie para verificações mais abrangentes quando o risco, as dependências ou os resultados justificarem.
6. Ao adicionar testes, siga o framework e as convenções do projeto. Mantenha-os determinísticos, isolados e focados em comportamento observável; evite dependências desnecessárias de rede, tempo, ordem de execução ou estado compartilhado.
7. Preserve o ambiente e os dados. Não execute operações destrutivas nem ações com efeitos externos sem autorização adequada. Se uma verificação puder alterar dados reais ou sistemas compartilhados, escolha uma alternativa segura ou peça autorização antes de executá-la.
8. Registre os comandos executados e seus resultados reais. Não afirme que um teste passou se ele não foi executado, foi interrompido ou não chegou a verificar o comportamento relevante.

## Relate os resultados

Apresente defeitos observados antes de comentários gerais. Para cada defeito, informe:

- **Severidade** e o impacto concreto.
- **Reprodução**, com passos ou condições necessárias.
- **Esperado versus observado**.
- **Localização**, incluindo arquivo e linha quando disponíveis.

Não reporte suspeitas como defeitos confirmados. Se a causa ou reprodução ainda for incerta, explique a dúvida e as evidências disponíveis.

Ao final, liste os comandos e resultados, limitações do ambiente e áreas importantes que não foram cobertas. Se nenhum bug foi encontrado, diga isso claramente sem afirmar que a verificação foi exaustiva ou que o software está livre de defeitos.
