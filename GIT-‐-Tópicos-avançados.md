# Ramificações e Merge

## 1. Ramificações (branches):
As ramificações no Git permitem que você crie "versões alternativas" do seu projeto, as quais podem ser editadas e desenvolvidas em paralelo. Cada ramificação representa um fluxo independente de desenvolvimento, o que permite que você trabalhe em diferentes tarefas (como desenvolver novos recursos ou corrigir bugs) sem afetar o estado geral do projeto.

Comandos básicos para trabalhar com ramificações incluem:

`git branch`: lista todas as ramificações do seu repositório.

`git branch nome_da_ramificacao`: cria uma nova ramificação com o nome especificado.

`git checkout nome_da_ramificacao`: muda para a ramificação especificada.

`git checkout -b nome_da_ramificacao`: cria uma nova ramificação e automaticamente muda para ela.

## 2. Merge:
O comando `git merge` é usado para unir as alterações de uma ramificação com outra. Normalmente, você faria isso quando o desenvolvimento em uma ramificação está completo e você quer integrar essas alterações à ramificação principal (frequentemente chamada de "master" ou "main").

Se o Git puder fazer isso automaticamente, ele o fará. No entanto, se houver alterações conflitantes nas duas ramificações (por exemplo, se a mesma parte do mesmo arquivo foi modificada de maneiras diferentes), você terá um "conflito de merge".

## 3. Resolvendo conflitos de merge:
Um conflito de merge ocorre quando o Git não consegue determinar como combinar alterações de diferentes ramificações. Quando isso acontece, o Git irá pausar o processo de merge e pedir que você resolva os conflitos manualmente.

Para resolver um conflito de merge, você precisa:

- Abrir os arquivos com conflitos.
- Procurar por blocos de conflito, que são delimitados pelas linhas `<<<<<<< HEAD, =======, e >>>>>>> nome_da_ramificacao`.
- Decidir se você quer manter as alterações da HEAD (sua ramificação atual), as alterações da outra ramificação, ou alguma combinação das duas.
- Editar o arquivo para refletir a decisão tomada.
- Adicionar o arquivo resolvido ao staging area com `git add`.
- Commitar o arquivo resolvido com `git commit`.
- Depois que todos os conflitos forem resolvidos e commitados, o processo de merge pode continuar.

# Rebase

O comando git rebase é uma alternativa ao git merge para integrar alterações de uma ramificação para outra. No entanto, em vez de criar um novo commit de merge, o rebase reescreve a história do projeto ao mover ou combinar uma sequência de commits para um novo ponto base.

## 1. Como o Rebase difere do Merge:

A principal diferença entre `git rebase` e `git merge` é a maneira como eles integram alterações de uma ramificação para outra.

Com `git merge`, um novo commit é criado em sua ramificação atual que tem dois pais: um aponta para o último commit na ramificação atual e outro para a ramificação que você está unindo.

Com `git rebase`, a história do projeto é alterada, e os commits da ramificação atual são "reaplicados" na ramificação que você está rebasing, um por um, em ordem. Isso pode levar a uma história de projeto mais limpa e linear, pois evita a criação de commits de merge adicionais.

No entanto, uma desvantagem do rebase é que ele pode complicar as coisas se você estiver trabalhando em uma ramificação com outras pessoas, já que reescreve a história do projeto.

## 2. Exemplos de como usar o git rebase:

Suponha que você tenha uma ramificação feature que você quer rebase na ramificação main. Aqui estão as etapas básicas que você seguiria:

Primeiro, você precisa mudar para a ramificação que quer rebase. Nesse caso, a ramificação feature:

```bash
git checkout feature
```
Então, você inicia o processo de rebase:

```bash
git rebase main
```
Se houver conflitos, o Git irá pausar e pedir que você os resolva. Uma vez resolvidos, você pode continuar o processo de rebase com git rebase --continue. Se você quiser abortar o rebase por algum motivo, pode usar `git rebase --abort`.

Depois que o rebase estiver concluído, sua ramificação feature agora contém todos os commits de main, seguidos pelos commits originalmente em feature, mas reaplicados na parte superior de main.

Lembre-se, é importante só usar git rebase em commits que só existem no seu repositório local e ainda não foram compartilhados com outros, pois git rebase altera a história do Git. Se você tentar rebase commits que já foram compartilhados, isso pode causar confusão e problemas para outros desenvolvedores.

# Stash

O comando "**git stash**" é uma ferramenta útil que permite "guardar" as alterações feitas no diretório de trabalho, sem a necessidade de efetuar um commit imediato. Isso é útil quando você está no meio de uma tarefa, mas precisa alternar rapidamente para outra atividade (branch).

Por exemplo, suponha que você esteja desenvolvendo um novo recurso quando um bug crítico surge. Com o `git stash`, você pode guardar suas alterações atuais, mudar para a ramificação de correção de bugs, fazer o trabalho necessário e, em seguida, retornar ao ponto em que parou.

## 1. Como usar o "**git stash**":

Se você fez alterações no seu projeto que ainda não está pronto para commitar, você pode usar o comando "stash" para guardar essas alterações:

```bash 
git stash
```

Isso irá armazenar suas alterações e reverter o diretório de trabalho para o estado do último commit.

Depois de concluir o que precisava em outra ramificação, você pode retornar à sua ramificação original e aplicar as alterações que foram guardadas usando o comando:

```bash
git stash apply
```

Isso irá reaplicar as alterações guardadas ao seu diretório de trabalho.

É importante observar que o "**git stash**" é um recurso temporário, projetado para situações de curto prazo, como descrito acima. Não é uma solução de armazenamento de longo prazo para alterações que você não deseja commitar.

Se você tiver vários stashes e quiser ver a lista deles, pode utilizar o comando "git stash list". Para aplicar um stash específico, utilize `git stash apply stash@{n}`, onde "n" é o número do stash. Para remover um stash depois de aplicá-lo, use `git stash drop stash@{n}`. Para aplicar e remover um stash ao mesmo tempo, você pode utilizar `git stash pop`.

Por padrão, o comando "**git stash**" não funciona com arquivos não rastreados. Ele guarda apenas as mudanças que foram preparadas (não foram adicionadas ao repositório com o comando `git add`) ou confirmadas (committed). No entanto, é possível incluir arquivos não rastreados no stash utilizando a opção "**-u**" ou "**--include-untracked**". Veja o comando abaixo:
```bash
git stash -u
```

Ou, alternativamente:

```bash
git stash --include-untracked
```

Isso irá guardar as alterações nos arquivos rastreados e também incluirá os arquivos não rastreados no stash. Após executar esse comando, seu diretório de trabalho estará limpo e todas as alterações serão armazenadas em um novo stash.

No entanto, é importante observar que isso não guarda os diretórios não rastreados. Para incluir também os diretórios não rastreados, utilize a opção "**-a**" ou "**--all**":
```bash
git stash -a
```
Ou, alternativamente:
```bash
git stash --all
```
Isso irá guardar as alterações nos arquivos rastreados, arquivos não rastreados e todos os diretórios.

## Git Clean:
Para descartar arquivos não rastreados pelo git (aqueles que ainda não foram adicionados ao repositório com `git add`), você pode utilizar o `git clean` com a opção `-f` (force) e a opçãp `-d` (incluir diretórios).

Antes de você proceder com a remoção é aconselhável executar `git clean` com a opção `-n` (dry run). Isto irá apenas mostrar quais arquivos serão removidos, sem realmente removê-los:
```bash
git clean -n -d
```

Quando você estiver certo de que deseja realmente remover aqueles arquivos, execute o seguinte comando:
```bash
git clean -f -d
```
Isto irá deletar todos os arquivos que atualmente não estão rastreados pelo git.

# Recuperação de Erros

## 1. Reverter commits com git revert:

O comando git revert cria um novo commit que desfaz as alterações feitas em um commit anterior. Este é um método seguro para desfazer alterações, pois não altera a história do repositório. Por exemplo, para reverter o último commit, você pode usar:

```bash
git revert HEAD
```
Para reverter um commit específico, você precisará do seu hash de commit, que você pode encontrar usando git log:

```bash
git revert commit_hash
```
## 2. Modificar o último commit com `git commit --amend`:

Se você cometeu um erro no seu último commit (por exemplo, um erro de digitação na mensagem do commit ou esqueceu de adicionar um arquivo), você pode usar `git commit --amend` para modificar esse commit. Isso substituirá o último commit por um novo, com quaisquer alterações que você adicionar ao stage e uma nova mensagem de commit, se você desejar alterá-la:

```bash
git add arquivo_esquecido.txt
git commit --amend -m "Nova mensagem de commit"
```
# Squash

O `squash` é uma função do Git que permite combinar múltiplos commits em um só. Este é um método útil quando você tem muitos commits para uma funcionalidade ou correção de bug específica e quer torná-lo um único commit antes de mesclá-lo em uma branch principal.

Aqui está uma forma básica de usar o "squash" com o comando `rebase`:

- Identifique os commits que você deseja juntar. Para isso, você pode usar o comando `git log` para ver um histórico dos seus commits.

- Se você deseja juntar os últimos 3 commits, por exemplo, você pode usar o comando `git rebase -i HEAD~3`. Isso abrirá um editor de texto com uma lista dos últimos 3 commits e opções para o que fazer com cada commit.

- No editor de texto, substitua `pick` por `squash` ou s nas linhas dos commits que você deseja juntar. A primeira linha deve geralmente ser `pick`, pois é o commit base que os outros serão unidos.

- Salve e feche o arquivo.

- Um novo editor de texto será aberto para que você possa criar um novo commit, que será a junção dos commits que você especificou. Depois de editar a mensagem do commit, salve e feche o arquivo.

Agora, todos os commits foram juntados em um único commit.

Por fim, note que você deve ter cuidado ao usar o squash em commits que foram enviados a um repositório remoto onde outros possam ter feito checkout. Isso pode criar confusão, pois o histórico de commits será diferente. Nesse caso, seria melhor coordenar com sua equipe antes de fazer squash em commits.

# Cherry-pick

`git cherry-pick` é um comando poderoso que permite que você pegue qualquer commit de qualquer branch e aplique-o em outra branch. Ele pega as mudanças introduzidas pelo commit que você quer "colher" (cherry-pick) e gera um novo commit com essas mudanças na branch que você está atualmente.

Aqui está como você pode usá-lo:

- Primeiro, você precisa encontrar o hash do commit que deseja pegar. Você pode fazer isso usando o comando `git log` para exibir o histórico de commits. O hash do commit é a string longa que aparece ao lado de cada commit.

- Copie o hash do commit que você quer pegar. Em seguida, mude para a branch onde você quer aplicar essas mudanças com o comando `git checkout`.

- Agora, você pode usar o comando `git cherry-pick` seguido do hash do commit. Por exemplo: `git cherry-pick 1a2b3c4d`.

- Isso irá gerar um novo commit na sua branch atual com as mudanças do commit que você "colheu". Se houver conflitos entre as mudanças nesse commit e as mudanças na sua branch atual, o Git irá alertá-lo e permitir que você resolva esses conflitos antes de continuar.

git cherry-pick é uma ferramenta muito útil quando você quer aplicar algumas mudanças específicas de uma branch sem fazer merge de todos os commits dessa branch. No entanto, tenha cuidado ao usá-lo, pois ele pode levar a um histórico de commits complicado se usado de forma imprudente.