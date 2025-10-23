# Comandos

- git log:   
    Retorna o "cpf" do commit, o nome do autor e a data

# "Como andar pelo tempo?"
- Criar uma Branch serve para vários usuários poderem mexer no código sem alterar uma mesma pasta e dar conflito

- git branch: Lista todos os diretórios do projeto 

- git branch <nomeBranch>: cria uma nova branch

- git branch -d <nomeBranch> : Remove a branch **localmente** no seu repositório. O código mostrado é o do último commit

- git checkout <nomeBranch>: Como navegar em várias branchs (**obsoleto**)

- git switch <nomeBranch>: Troca de uma branch para a outra, é o mais usado

- git branch -m <nomeBranchAntigo> <nomeBranchNovo>: Altera o nome antigo de uma branch para um novo

- git switch -c <nomeBranch>: Cria uma branch e ja muda para ela

----
- git log --oneline: não é muito útil para várias branchs

- git log --oneline --graph: Cria um grafico das branchs

### .gitignore

Arquivos que não podem ser mandados para o repositório, como chaves, senhas...
Ele fica na raiz do nosso diretório

- *.extensão ( ignora todos os arquivos que são txt)

- <nomeArquivo> : ignora o arquivo específico

- <caminhoArquivo> : ignora o arquivo em uma pasta específica ( coloque o caminho do arquivo)

- *.<pasta>/ : ignora a pasta e todos os arquivos dentro dela

### commit

- git commit -m <titulo> -m <corpoDoAssunto>