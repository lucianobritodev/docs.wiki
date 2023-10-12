## Ciclo de Vida do Monitoramento dos Arquivos

`untracked`: não rastreados<br>
`unmodified`: não modificados<br>
`modified`: modificados<br>
`staged`: finalizado (commitados)<br>


## Comandos Para Configurações Básicas


| Comandos                                            | Descrição                                               |
|:----------------------------------------------------|:--------------------------------------------------------|
| **git config --global user.name "meu_usuario_git"** | configura o nome de usuário localmente de forma global  |
| **git config user.name**                            | retorna o valor do user.name configurado                |
| **git config --global user.email "meu_email"**      | configura o email de usuário localmente de forma global |
| **git config user.email**                           | retorna o valor do user.email configurado               |
| **git config --global core.editor vim**             | configura o editor padrão localmente de forma global    |
| **git config user.editor**                          | retorna o valor do user.editor configurado              |
| **git config --list**                               | retorna uma lista de todos os valores configurados      |


## Comandos Para Monitoramento e Versionamento:


| Comandos                                                       | Descrição                                                                                    |
|:---------------------------------------------------------------|:---------------------------------------------------------------------------------------------|
| **git init**                                                   | Comando principal. É utilizado para inicializar um repositório git localmente                |
| **git status**                                                 | Reporta o estado atual do repositório local.                                                 |
| **git clone url_do_repositório**                               | Clona um projeto para sua máquina local                                                      |
| **git clone --bare url_do_repositório**                        | Clona um repositório inteiro trazendo também todas as branches existentes no projeto         |
| **git remote add origin url_do_repositório**                   | adiciona um repositório remoto com o apelido de origin associado ao projeto                  |
| **git remote set-url origin url_do_repositório**               | troca o tipo de url de ssh para https ou vice e versa                                        |
| **git remote -v**                                              | lista todos os remotos                                                                       |
| **git pull origin nome_da_branch**                             | atualiza o repositório local em relação ao repositório remoto.                               | 
| **git push -u origin nome_da_branch**                          | atualiza o repositório remoto em relação ao repositório local.                               | 
| **git push --mirror url_do_repositório**                       | Envia todo o projeto local para um repositório remoto com todas branches existentes.         | 
| **git add arquivo**                                            | adiciona o  arquivo à area de staged.                                                        | 
| **git add .**                                                  | adiciona todos os arquivos da area de untracked para a area de staged.                       | 
| **git reset**                                                  | Remove todos os arquivos da área de staged.                                                  | 
| **git reset HEAD arquivo**                                     | Remove um arquivo da área de staged.                                                         | 
| **git reset --soft HEAD~1**                                    | Volta para o estado antes do commit, mas sem apagar as modificações dos arquivos             | 
| **git clean -df**                                              | Apaga todos os arquivos e pastas não rastreados.                                             | 
| **git rm --cached arquivo**                                    | Remove um arquivo do rastreamento git.                                                       | 
| **git rm -r --cached folder**                                  | Remove um diretório do rastreamento git.                                                     | 
| **git log --oneline**                                          | mostra o log de mudanças em uma linha                                                        | 
| **git log**                                                    | mostra o log de mudanças ocorridas nos commits sem mostrar os nomes dos arquivos commitados. | 
| **git log --summary**                                          | mostra o log de mudanças ocorridas nos commits e os nomes dos arquivos commitados.           | 
| **git diff**                                                   | mostra as mudanças ocorridas de uma versão anterior.                                         | 
| **git diff --name-only**                                       | mostra apenas os nomes dos arquivos modificados.                                             | 
| **git branch**                                                 | retorna o nome de todos os branchs locais associados ao projeto.                             | 
| **git branch --remote --list**                                 | retorna o nome de todos os branchs remotos associados ao projeto.                            | 
| **git branch -a**                                              | retorna o nome de todos os branchs tanto locais quanto remotos associados ao projeto.        | 
| **git checkout**                                               | retorna o arquivo editado para antes da edição.                                              | 
| **git checkout -- .**                                          | Apaga todas as modificações dos arquivos e retorna para o estado do ultimo commit            | 
| **git checkout -b nome_da_branch**                             | cria uma nova branch.                                                                        | 
| **git checkout -D nome_da_branch**                             | deleta uma branch.                                                                           | 
| **git checkout nome_da_branch**                                | navega para a branch especificada.                                                           | 
| **git checkout --track origin/nome_da_branch**                 | cria automáticamente uma branch local com o mesmo nome da remota e faz a associação delas    | 
| **git checkout --track -b outra_branch origin/nome_da_branch** | faz o mesmo que o anterior, mas dá outro nome para a branch local.                           | 
| **git commit arquivo -m "Mensagem"**                           | faz o commit do arquivo digitando a mensagem de commit direto no prompt.                     | 
| **git commit -m "Mensagem"**                                   | o mesmo que o anterior porém commitará todos os arquivos da área de staged.                  | 
| **git commit --amend**                                         | permite a inclusão de alterações no ultimo commit                                             | 
| **git commit --amend -m "message"**                            | o mesmo do anterior, mas permite passar a mensager diretamente sem abrir um editor           | 
| **git commit --amend --no-edit**                               | permite commitar e incluir arquivos da área de staged no ultimo commit realizado             | 
| **git merge**                                                  | mescla todos os commits de outras branchs à branch master.                                   | 
| **git merge --rebase (ou -r)**                                 | mescla todos os commits de outras branchs à branch master.                                   | 
| **git merge -f**                                               | mescla todos os commits de outras branchs à branch master.                                   | 
