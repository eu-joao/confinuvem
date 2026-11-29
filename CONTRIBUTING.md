# Contribuindo

## Estratégia de branches

Adotamos Trunk-Based Development:

- `main` é a única branch permanente e deve permanecer funcional.
- Crie branches curtas e descritivas para cada alteração, sempre a partir de `main`, sem exigir número de issue.
- Use prefixos como `feat/`, `fix/`, `refactor/`, `test/`, `docs/` e `chore/`.
- Abra PRs diretamente para `main` e aguarde os checks e a revisão humana antes do merge.
- Faça merge assim que a alteração estiver pronta e exclua a branch após o merge.
- Evite branches de integração ou desenvolvimento de longa duração.
- Use tags para marcar versões, quando necessário.

## Commits

Use Conventional Commits, em português e no imperativo. Exemplos de tipos: `feat`, `fix`, `docs`, `refactor`, `test` e `chore`.

Adicione o trailer de coautoria correspondente ao agente quando houver contribuição de IA.

## Pull requests

Direcione os PRs para `main`. Descreva objetivamente o que mudou e informe a issue relacionada quando existir. Use o template do repositório.

- Cada PR deve tratar de uma alteração coesa e revisável.
- Mantenha o diff limitado ao necessário para atender ao escopo da issue ou solicitação.
- Não inclua reformatações, reorganizações, documentação adicional ou melhorias não relacionadas sem necessidade explícita.
- Não faça merge sem revisão humana.

## Uso de agentes de IA

- Integrantes que delegarem tarefas a agentes de IA são responsáveis por acompanhar a execução, revisar as alterações e garantir que o resultado respeite o escopo da issue ou solicitação. A delegação não transfere ao agente a responsabilidade pela qualidade e adequação do trabalho.
- Não abra um PR com alterações geradas por IA sem antes revisar o diff completo.
- Antes de alterar arquivos, leia a issue completa, este guia, `AGENTS.md` e os documentos diretamente relacionados ao escopo.
- Trate os requisitos descritos na issue como limite do trabalho. Não invente requisitos, amplie o escopo ou execute issues relacionadas por iniciativa própria.
- Faça somente as alterações necessárias para atender aos critérios descritos. Preserve o conteúdo existente que não precise ser alterado.
- Não gere grandes blocos de documentação, conteúdo ou arquivos auxiliares sem que isso esteja explicitamente solicitado e justificado pela issue.
- Se o escopo estiver ambíguo, parecer exigir mudanças amplas ou divergir do que está documentado, interrompa a implementação e apresente um plano curto para aprovação humana.
- Antes de abrir um PR, confira o diff completo, remova alterações incidentais e descreva de forma objetiva como cada parte atende à issue.
- Agentes não aprovam nem fazem merge dos próprios PRs.

## Triagem de issues

Use a matriz de Eisenhower para avaliar a importância e a urgência de cada issue. Atribua um único label de prioridade:

- `P1` (`#DC4C3E`) — Q1: importante e urgente; fazer agora.
- `P2` (`#C77100`) — Q2: importante, mas não urgente; planejar.
- `P3` (`#4180FF`) — Q3: urgente, mas não importante; delegar.
- `P4` (`#999999`) — Q4: nem importante nem urgente; reconsiderar ou eliminar.

Combine o label de prioridade com os labels de tipo pertinentes, como `bug`, `feature` ou `documentation`.
