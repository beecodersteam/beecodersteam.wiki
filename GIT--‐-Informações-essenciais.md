Welcome to the beecodersteam wiki!
# Comandos básicos
- Inicializar um repositório Git local:
```bash
git init
```

- Clonar um repositório existente:
```bash
git clone https://github.com/user/repo.git
```

- Verificar o status do repositório:
```bash
git status
```

- Adicionar arquivos ao stage (área de preparação):
Para um arquivo:
```bash
git add file.txt
```

Para todos os arquivos:
```bash
git add .
```

- Commit das alterações:
```bash
git commit -m "Add a commit message"
```

- Push das alterações para o repositório remoto:
```bash
git push origin master
```

- Pull das alterações mais recentes do repositório remoto:
```bash
git pull origin master
```

- Criar uma nova branch:
```bash
git branch new-branch
```

- Mudar para uma branch existente:
```bash
git checkout existing-branch
```

- Criar uma nova branch e mudar para ela:
```bash
git checkout -b new-branch
```

- Mesclar uma branch na branch atual:
```bash
git merge other-branch
```

- Visualizar o histórico de commit:
```bash
git log
```

- Reverter para um commit anterior:
```bash
git revert commit-hash
```

- Ver as alterações feitas em um arquivo:
```bash
git diff file.txt
```

- Ver quais branches existem no repositório:
```bash
git branch
```

- Deletar uma branch local:
```bash
git branch -d branch-to-delete
```

- Deletar uma branch remota:
```bash
git push origin --delete branch-to-delete
```

> Lembre-se de substituir "file.txt", "Add a commit message", "new-branch", "existing-branch", "other-branch", "commit-hash" e "branch-to-delete" pelos nomes de arquivo, mensagens de commit, nomes de branch e hashes de commit apropriados para o seu repositório.

***

# Branches de Uso Contínuo
Existem dois tipos de branches que estão sempre presentes no projeto:

- **stage**: Esta é a sua área de trabalho principal, onde todos os desenvolvimentos acontecem. É aqui que você mescla todas as novas funcionalidades (branches de feature) que estão prontas. Antes de algo ser mesclado nesta branch, é necessário que passe por revisões de código e uma série de testes. Pense nela como um rascunho do seu próximo lançamento.

- **main**: Esta branch é a que contém o código que está atualmente em produção. É para onde todo o código de desenvolvimento eventualmente vai, uma vez que esteja pronto para ser usado por seus usuários. A regra de ouro é que a 'master' deve estar sempre pronta para ser lançada - nada é adicionado diretamente a ela, mas sim através de uma série de mesclagens a partir da branch 'develop' ou outras branches de correção.

## Branches Temporárias do Git
As branches temporárias são criadas para trabalhar em tarefas específicas e são removidas quando não são mais necessárias. Existem três tipos principais:

- **feature**: Criada a partir da branch 'develop', é usada para desenvolver uma nova funcionalidade. Uma vez que a funcionalidade esteja pronta e testada, é realizada uma solicitação de pull para mesclar as alterações na branch 'develop'.

- **hotfix**: Esta é uma branch de emergência, usada quando um problema crítico é encontrado na produção e precisa ser corrigido imediatamente. Ela é criada a partir da 'master' e, uma vez que o problema esteja corrigido, as alterações são mescladas de volta na 'master' e na 'develop'.

- **release**: Esta branch é usada para preparar um novo lançamento. Aqui, você pode fazer pequenas correções e preparar os metadados para o lançamento. Ela é criada a partir da 'develop' e, uma vez que tudo esteja pronto, as alterações são mescladas na 'master' (para lançamento) e na 'develop' (para manter tudo sincronizado).

> **OBS:** Para organizar melhor, o ideal é nomear essas branches temporárias da seguinte maneira: prefixo/id-da-tarefa-descrição-curta. Por exemplo, "feature/123-adicionar-botao-de-curtir".

***
# Modelo GitFlow
<img width="400" src="https://raw.githubusercontent.com/luizalbertobm/git-conventions/main/assets/git-flow-4.svg"/>