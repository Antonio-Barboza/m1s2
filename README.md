# Git e Controle de Versão

## Resumo das práticas de Git e Controle de Versão neste repositório

- **Fluxo de branches:**
  - O repositório foi inicializado com múltiplas branches para simular o desenvolvimento de features.
  - Foram realizados commits seguindo o padrão Conventional Commits.
  - Branches foram criadas para cada feature.

- **Resolvendo conflitos de merge:**
  - Conflitos foram simulados editando o mesmo arquivo em diferentes branches.
  - A resolução foi feita manualmente, escolhendo as alterações corretas e finalizando o merge com commit explicativo.

- **Padrão de commit e branches:**
  - Utilizado Commitizen para facilitar a criação de commits padronizados.
  - Husky e Commitlint garantem que todos os commits sigam o padrão.
  - Branches seguem nomes descritivos como `feature/nome-da-feature` para organização e entendimento do fluxo.

- **Comandos utilizados:**
  - `git clone <url>`
  - `git checkout -b <branch>`
  - `git add .`
  - `git commit -m "mensagem"`
  - `git push origin <branch>`
  - `git pull`
  - `git merge <branch>`
  - `git rebase <branch>`
  - `npm run cz` (commit padronizado)
  - `npm run release` (geração de changelog e versão)
