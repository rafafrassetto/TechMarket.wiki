## Padrões para Commits :

- Feature:  `feat: Adiciona uma nova funcionalidade.`

- Bugfix: `fix: Corrige um bug`

- Release: `release: Prepara uma nova versão para o deploy.`

- Hotfix: `hotfix: Corrige um bug crítico em produção.`

- Refactoring: `refactor: Refatora o código existente.`

- Documentation: `docs: Atualiza a documentação.`

- Style: style: `Faz ajustes de estilo (formatação, ponto e vírgula, etc.).`

- Test: test: `Adiciona ou modifica testes.`

- Chore: `chore: Tarefas de manutenção ou outras atividades não diretamente ligadas a funcionalidades ou correções de bugs.`

## Exemplo de commit :

`git add .
git commit -m "feat: botão para cadastro"`

## Criar Nova Branch:

- `git checkout -b MinhaNovaBrach`

## Mudar de branch :

- `git checkout nome-da-branch`

## 'Puxar' as atualizações do repositório remoto:  :

- `git pull origin nome-da-branch`


## Extensões Visual Studio Code :

## GitLens 

Função: O GitLens permite visualizar o histórico de alterações de código diretamente no editor. Ao clicar ao lado da linha ou ao passar o mouse sobre uma linha, você pode ver quem fez a alteração, quando ela foi feita, e outras informações úteis sobre o commit.

## ESLint

Função: O ESLint é uma ferramenta de análise de código estático usada para identificar problemas no código JavaScript/TypeScript. Ele verifica o código de acordo com regras configuráveis para garantir a consistência e boas práticas.

## Prettier

Função: O Prettier é um formatador de código que reformata automaticamente seu código de acordo com padrões pré-definidos de formatação.

## Code Spell Checker

Função: Esta extensão verifica erros de ortografia no código, especialmente útil em comentários, strings e nomes de variáveis.

## Todo Tree

Função: O Todo Tree cria uma árvore que lista todos os comentários TODO, FIXME, ou outros marcadores customizáveis no código.

## Baixar Todas as extensões de uma única vez:

```bash
code --install-extension eamodio.gitlens
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension streetsidesoftware.code-spell-checker
code --install-extension Gruntfuggly.todo-tree
