### Resetar .gitignore

```jsx
**git rm --cached -r .**
```

### Git stash

```jsx
**1 – git stash: quando precisamos trocar de branch, sem antes ter enviado para o repositório
as alterações, podemos usar o git stash para “esconder” as alterações primeiramente. 
Cada vez que é executado o comando git stash, o git gera um stash para guardar as alterações
 não versionadas. Deste modo, podemos realizar outras alterações e então recuperar o 
trabalho que estávamos fazendo anteriormente.

git stash list: verifica quantos e quais stashes temos.
git stash show stash@{1}: verifica se por acaso esquecermos o que temos em um stash. 
Sendo {1} o número do stash que queremos verificar.
git stash apply: aplica novamente as alterações do último stash.
git stash pop: aplica as alterações do stash e em seguida o apaga.
git stash drop stash@{2}: e por fim, usamos esse comando, se quisermos somente apagar o 
stash sem aplicar as alterações.**
```

### Git diff

```jsx
**2 – git diff: para visualizar alterações ainda não versionadas, usamos o comando: git diff sem parâmetros. Porém, podemos também comparar versões incluindo referências por commit, branches, tags, enfim. Para esses casos usaremos os parâmetros conforme mostrado a seguir:

git diff nomeBranch: revisa as diferenças entre o código atual e uma branch local.
git diff origin/nomeBranch: revisa as diferenças entre o código atual e uma branch remota.
git diff IdentificacaoCommit1 IdentificacaoCommit2: revisa diferenças entre dois commits.
git diff 5.2: revisa diferenças entre o código atual e um commit nomeado com uma tag chamada “5.2”, por um exemplo.**

```

### Git show

```jsx
**3 – git show: usamos esse comando para visualizar os detalhes do commit atual.

git show 5.3: para visualizar o commit da versão nomeada com a tag 5.3.
git show master: para visualizar o último commit da branch master.**

```

### Git Cherry-pick

```jsx
**4 – git cherry-pick: esse comando nos permite aplicar alterações introduzidas por commits 
anteriores – mas cuidado! Se não usado com moderação pode ocasionar conflitos ou reescrita 
inadequada do histórico de alterações. É um comando útil, pois nos permite adicionar em 
uma branch somente os commits importantes, evitando commits que estão em testes ou com erros.

Como funciona: ao usar o comando git cherry-pick “identificacaoCommit”, pegará o conteúdo 
do commit especificado e fixá-lo na branch atual. Posteriormente, o Git salvará esse commit 
resgatado pelo comando cherry-pick como um commit com uma identificação diferente.**
```

## Links

[git log cheatsheet](https://devhints.io/git-log)

## Comandos

- **git init**: informa que a pasta é um repositório git;
    - **—bare**: indica que a pasta possui apenas as alterações, e não o código completo;
- **git status**: verifica qual o status da pasta atual;
- **git add arquivo**: adiciona o arquivo para monitoramento pelo git;
- **git add .**: adiciona todos os arquivos da pasta para monitoramento pelo git;
- **git commit -m "mensagem"**: dá um commit com uma mensagem personalizada;
- **git log**: verifica todo o log daquele repositório, com os commits e detalhes de cada um deles;
    - **—graph**: mostra o gráfico de desenvolvimento;
- **git config**: muda as configurações do git:
    - —**local**: muda as configurações apenas para um projeto;
    - **—global**: muda as configurações para todo o computador;
        - **user.name**: para mudar o usuário do git;
        - **user.email:** para mudar o email do usuário git
- **.gitignore**: arquivo aonde se insere todos os arquivos e pastas que deseja que o git ignore;
- **git remote**: lista todos os repositórios remotos conhecidos pelo repositório atual;
    - **add <nome> <local>**: adiciona um repositório remoto;
- **git clone <local> <nomedapasta>**: clona um repositório remoto. caso informado o nome de uma pasta, irá clonar o repositório dentro da pasta informada;
- **git push <local> <branch>**: envia todos os arquivos para o repositório remoto;
    - **git push <local> <tag>**: envia uma tag para o repositório remoto;
- **git remote rename <nomeantigo> <nomenovo>**: altera o nome de um repositório git;
- **git pull <local> <branch>**: puxa os arquivos de um repositório remoto;
- **git branch**: verifica os branchs;
- **git branch <nome>**: cria um branch;
- **git checkout <nome>**: muda para um branch específico;
    - **-b**: cria um branch e muda em um único comando;
    - **— <arquivo>**: desfaz a alteração de um arquivo;
- **git checkout <commit hash>**: navega para um commit específico;
    - para conseguir aplicar as alterações de um commit antigo em alguma branch, é necessário usar o git checkout -b <branch>;
- **git merge <nome>**: insere o conteúdo do branch na master e cria um novo commit;
- **git rebase <nome>**: adiciona todos os commits da branch na master;
- **git reset HEAD <arquivo>**: cancela um arquivo adicionado;
- **git revert <hash>**: desfaz o commit;
- **git stash**: guarda o status atual do diretório temporariamente;
    - **list**: lista os stashes;
    - **apply <número>**: aplica a alteração do stash;
    - **drop**: remove o stash;
    - **pop**: aplica a alteração do stash e já remove da lista;
- **git diff <commit1>..<commit2>**: mostra as alterações realizadas entre dois commits;
    - sem os commits mostra a diferença dos seus arquivos que ainda não foram commitados;
- **git tag -a <nome>**: cria uma tag, indicando que o commit é um ponto imutável, como uma versão release;
    - **-m "<mensagem>"**: define uma mensagem para a tag;