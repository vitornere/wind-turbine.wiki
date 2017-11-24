## Políticas de GIT
### Commit
 * Em inglês.
 * Suscintos e resumidos.
 * Commit devem ser feitos por meio do comando:

`git commit -s`

 * No janela de edição do commit, deve-se inserir as seguintes informações:

`Commit description`
`Signed-off-by: Name of the commiter <email@email.com>`
`Signed-off-by: Name of second commiter <email@email.com>` -> Em caso de pareamento

### Branches
 * O repositório é dividido em 2 branches principais (Master e Devel) e n branches para desenvolvimento.
 * A Branch Master é protegida, portanto nao pode receber commits diretos. Essa contem o versão estável do projeto.
 * A Branh Devel é protegida, e é onde o trabalho de todo o time será unificado.
 * Sempre que for realizar uma atividade, o integrante da equipe deve atualizar sua branch com a branch devel, usando o seguinte comando: `pull --rebase`

### Merge
 * O merge deve ser realizado por outra pessoa ou pessoas, que não tenham trabalhado na implementação daquele funcionalidade.

## Ferramenta de Integração Contínua
* A ferramenta utilizada para integração contínua aplicada em nosso projeto será o TRAVIS-CI, que através da cobertura de testes irá validar se a aplicação está se comportando conforme a maneira esperada de acordo com as alterações efetuadas dentro das branches de desenvolvimento.
Essa validação é feita através de cada build automatizado que inclui os testes para detectar os erros de integração.