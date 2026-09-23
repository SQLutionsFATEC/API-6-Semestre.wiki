# Padrões de Commit e Estratégia de Branch

## 1. Informações gerais
- Todo o fluxo de trabalho da equipe deve ser em inglês: commits (incluindo corpo e descrição), nomes de branches, nomes de pull requests e descrições de pull requests.
- As mensagens de commit devem ser escritas em letras minúsculas (lowercase), seguindo o formato definido neste documento.
- A equipe segue o padrão [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), adaptado às regras deste documento.

## 2. Branches

### 2.1 Estrutura do fluxo
- `main`: branch estável de produção/release.
- `develop-x`: branch de desenvolvimento para a sprint atual.
- Branches de card: criadas a partir da `develop-x` para implementar as tarefas do backlog.

### 2.2 Nomenclatura das branches de card (obrigatório)
O nome da branch deve copiar o nome do card do Jira, com o número do card no início.

Formato:
`<numero-do-card>-<nome-do-card>`

Exemplo:
- Número e nome do card: `81 - Create table to view employees`
- Nome da branch: `81-Create-table-to-view-employees`

Regras:
- Sempre comece com o número do card.
- Mantenha o nome equivalente ao título do card.
- Substitua os espaços por `-`.

### 2.3 Sincronização com a develop
Ao sincronizar sua branch com a `develop-x`, use um commit de manutenção em letras minúsculas.

Exemplo:
`chore(81): sync branch with develop-3`

### 2.4 Merge na develop
Ao finalizar o card, abra um pull request para a `develop-x`.

Mensagem de merge sugerida:
`merge(81): merge 81-create-table-to-view-employees into develop-3`

## 3. Commits

### 3.1 Estrutura básica (obrigatório)
Formato:
`type(numero-do-card): breve descrição no imperativo ou no tempo presente`

Exemplo:
`feat(81): add table to view employees`

Como preencher:
- `type`: categoria da alteração (ex: `feat`, `fix`, `docs`).
- `numero-do-card`: identificador do card do Jira (ex: `81`).
- `descrição`: resumo curto e direto no tempo presente ou no imperativo, indicando o que o commit faz.
- A mensagem inteira deve estar em letras minúsculas.

### 3.2 Corpo da mensagem (opcional)
Se necessário, adicione uma descrição complementar abaixo do título do commit para explicar o contexto, decisão técnica ou impacto.

Exemplo:
```text
feat(81): adds table to view employees

includes name, department, and status columns to make lookup easier.
```

### 3.3 Tipos de commit
| Tipo | Quando usar | Exemplo |
| --- | --- | --- |
| `feat` | Nova funcionalidade no sistema. | `feat(81): adds department filter to the listing` |
| `fix` | Correção de bug ou de comportamento incorreto. | `fix(107): fixes validation error in the registration endpoint` |
| `build` | Alterações em scripts de build, empacotamento, compilação ou versionamento de ferramentas de build. | `build(120): updates build script to generate staging artifact` |
| `docs` | Criação ou atualização de documentação. | `docs(45): updates api installation guide` |
| `chore` | Tarefas de manutenção que não alteram as regras de negócio (configurações, dependências, sincronização de branches). | `chore(88): updates development dependencies` |
| `ci` | Alterações em integração contínua e pipelines (GitHub Actions, Jenkins, etc.). | `ci(98): adjusts pipeline to run integration tests` |
| `perf` | Melhoria de desempenho sem alterar as regras de negócio. | `perf(134): reduces duplicate queries in user search` |
| `refactor` | Refatoração sem alterar o comportamento funcional final. | `refactor(76): reorganizes authentication service to reduce coupling` |
| `test` | Adição ou ajuste de testes automatizados. | `test(90): adds tests for access permission rules` |
| `remove` | Remoção de arquivos, código ou recursos obsoletos. | `remove(66): removes legacy report endpoint` |
| `style` | Alterações de estilo e formatação sem impacto funcional. | `style(52): standardizes indentation and quotes in api files` |

## 4. Pull requests

### 4.1 Nome do pull request (obrigatório)
O nome do pull request deve corresponder ao nome do card do Jira, com o número no início.

Formato:
`<numero-do-card> - <nome-do-card>`

Exemplo:
`81 - Create table to view employees`

### 4.2 Descrição do pull request (mínimo obrigatório)
A descrição deve incluir pelo menos o link do card do Jira.

Exemplo mínimo:
`https://exemplo.atlassian.net/browse/SCRUM-81`

### 4.3 Fluxo recomendado
- Ao fazer o primeiro commit na branch, abra o pull request como `draft` (rascunho).
- Faça pushes frequentes para facilitar o acompanhamento e a revisão.
- Altere de `draft` para `ready for review` (pronto para revisão) quando a implementação estiver pronta para ser revisada.

### 4.4 Comentários de code review
- Todos os comentários devem ser em português.
- Explique o motivo da sugestão de forma objetiva e respeitosa.
- Sempre que possível, indique como corrigir.

### 4.5 Labels (Rótulos)
- `enhancement`: novas funcionalidades ou melhorias.
- `bug`: correções de bugs e hotfixes.
- `documentation`: alterações na documentação.
- `help wanted`: tarefa que precisa de apoio/ajuda.
- `question`: impedimento por dúvida ou falta de informação.