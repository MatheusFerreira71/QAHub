# Fluxo Git, versionamento e release

Vale para os repos de código do QAHub: `qa-hub-client` e `qa-hub-server`.
O repo `QAHub` só tem documentação e fica fora deste fluxo: commit e push vão direto na `main`, sem PR.

Este é o Git do **próprio QAHub**. As regras de chamado, rodada e webhook do [CLAUDE.md](../CLAUDE.md) descrevem os projetos que o QAHub testa, e não se aplicam aqui.

**Situação:** o client só tem o design system, e o server ainda não foi criado. Hooks, pipelines, versões e contrato descrevem o comportamento esperado e ainda não existem.

## Visão geral

Cada repo de código tem duas branches permanentes:

- `develop`: integração. É a branch padrão no GitHub e gera versões de teste (RC).
- `main`: produção. Gera versões estáveis.

Caminho normal: `feature/*` → PR → `develop` → RC → validação → PR → `main` → versão estável → mergeback para a `develop`.

O resultado de cada versão muda conforme o repo:

| Repo | RC (`develop`) | Estável (`main`) |
|---|---|---|
| `qa-hub-client` | Instalador do Windows em uma pre-release do GitHub | Instalador em uma release do GitHub. Chega aos usuários por atualização automática |
| `qa-hub-server` | Imagem Docker e deploy no ambiente Dev | Imagem Docker e deploy em Prod |

A versão é calculada pelo semantic-release a partir dos commits. Ninguém escolhe número de versão nem cria tag à mão.
Cada repo tem a própria versão. O client `1.4.0` não corresponde ao server `1.4.0`.

## Branches

| Branch | Nasce de | PR para | Uso |
|---|---|---|---|
| `main` | - | - | Produção |
| `develop` | `main` | `main` | Integração |
| `feature/*` | `develop` | `develop` | Funcionalidade nova |
| `fix/*` | `develop` | `develop` | Correção do que não está em produção |
| `chore/*`, `refactor/*`, `docs/*`, `test/*` | `develop` | `develop` | Manutenção |
| `revert/*` | `develop` | `develop` | Remover algo que quebrou a `develop` |
| `hotfix/*` | `main` | `main` | Correção urgente em produção |

- `main` só recebe PR de `develop` ou `hotfix/*`.
- `develop` só recebe PR das branches de trabalho acima ou da `main` (mergeback).
- Não há push direto nem merge local em `main` ou `develop`. Tudo entra por PR.
- Nome em kebab-case, sem acento e sem número de issue: `feature/cadastro-de-usuarios`.
- O prefixo da branch não é o tipo do commit: use `feature/`, nunca `feat/`. Para build, CI e infra, use `chore/`.
- Tarefa nova = branch nova, em uma worktree própria, criada da `develop` atualizada.
- Tarefa que atravessa repos usa o mesmo nome de branch em todos, com um PR por repo.

## Issues

Os cards são as issues do GitHub. A ligação com o código fica na descrição do PR, não no nome da branch.

- `Closes #12` no PR para a `develop` fecha a issue no merge.
- Para uma issue de outro repo, use o endereço completo: `Closes MatheusFerreira71/qa-hub-server#12`.
- O GitHub só fecha a issue quando o PR vai para a branch padrão, que é a `develop`. Em hotfix, feche à mão.

## Commits e versões

Conventional Commits: `tipo(escopo): assunto`, com assunto em minúsculas, sem ponto final, e linhas do corpo com até 100 caracteres. Commits pequenos e isolados.

Tipos: `feat`, `fix`, `perf`, `refactor`, `chore`, `docs`, `test`, `style`, `build`, `ci`, `revert`.

| Commits desde a última versão | Resultado |
|---|---|
| `!` após o tipo ou rodapé `BREAKING CHANGE:` | MAJOR |
| Pelo menos um `feat` | MINOR |
| Só `fix`, `perf` ou `chore(contrato)` | PATCH |
| Só `chore`, `docs`, `refactor`, `test`, `style`, `build`, `ci` | Nenhuma versão nova |

- Merge na `develop` gera `vX.Y.Z-rc.N`. Merge na `main` gera `vX.Y.Z`.
- **Atualização de segurança de dependência é `fix(deps)`**, nunca `chore` ou `build`. Sem versão nova, a correção não chega a ninguém. No client, isso inclui o próprio Electron.
- A tag é anotada e aponta para o commit que foi buildado.
- Tags, imagens, instaladores e pacotes publicados são imutáveis: nunca são movidos, apagados ou reutilizados.
- O `version` do `package.json` não muda no repositório. A pipeline injeta a versão no build.
- A primeira tag, `v0.1.0`, é criada uma única vez em cada repo, em um commit da `main`, quando a pipeline de release estiver pronta.

## Worktrees

O checkout principal fica limpo, na `develop`. O trabalho acontece em `<repo>.worktrees/<nome>`, e `<nome>` é o da branch sem o prefixo.

```bash
# De dentro do checkout principal
git fetch origin
git worktree add --no-track -b feature/<nome> ../<repo>.worktrees/<nome> origin/develop
```

Instale as dependências em cada worktree nova. Sem isso, os hooks do husky não rodam nela.

Depois do merge:

```bash
# De dentro do checkout principal
git pull
git worktree remove ../<repo>.worktrees/<nome>
git branch -d feature/<nome>
```

Não use `--force` nem `-D` se algum desses comandos recusar. A recusa indica trabalho que ainda não foi commitado ou mergeado.

## Hooks locais (husky)

- `commit-msg`: commitlint na mensagem.
- `pre-commit`: formata os arquivos staged, roda lint e só os testes relacionados a eles. No server, se `src/` mudou, também faz o build, regera o contrato e o inclui no commit.
- `pre-push`: barra nome de branch fora do fluxo e push direto em `main` ou `develop`.

E2E e suíte completa ficam na pipeline. Se um hook falhar, corrija e commite de novo, sem `--no-verify`.

## Entrega normal

1. Criar a worktree e a branch a partir da `origin/develop`.
2. Implementar e commitar.
3. `git push -u origin feature/<nome>`
4. `gh pr create --base develop`, com o que mudou, por que mudou, como testar e a issue.
5. Aguardar as pipelines e resolver os comentários. Correções vão na mesma branch.
6. Mergear com merge commit e apagar a branch remota na página do PR.
7. Validar a RC gerada.
8. Remover a worktree e a branch local.

Para atualizar a branch, prefira rebase na `origin/develop`. Use merge quando o rebase não for seguro, por exemplo se outra pessoa usa a mesma branch.

## Release (`develop` → `main`)

Não há dia fixo. A release sai quando a última RC estiver validada, e leva tudo o que está na `develop`.

1. Validar a última RC.
   - **Client:** instalar a RC no Windows, conferir se ela abre e se a atualização a partir da versão anterior funciona.
   - **Server:** validar no ambiente Dev.
2. No client, usar a versão estável do pacote de contrato, nunca uma `-rc`.
3. `gh pr create --base main --head develop`
4. A trava de release confere se o HEAD da `develop` é uma RC (`v*-rc.*`).
5. Mergear com merge commit. A pipeline gera `vX.Y.Z`, publica e abre o mergeback.
6. Conferir a versão publicada. O build é refeito com o número estável, então não é o mesmo arquivo da RC.
7. Mergear o PR de mergeback.

Se a trava falhar, alguém mergeou depois da última RC ou a pipeline ainda não terminou. Aguarde a nova RC, valide e rode a verificação de novo.
Se o HEAD não gerou versão nova, é preciso um próximo merge versionável. Não contorne a trava.

### Ordem entre os repos

Quando uma mudança atravessa os dois repos, **o server sai antes do client**. O usuário pode demorar a atualizar o app, então o server novo sempre convive com clients antigos:

- Acrescente à API sem quebrar o que já existe: campo novo opcional, rota nova.
- Para remover ou renomear algo, publique primeiro o novo, migre o client e só depois remova o antigo.

## Hotfix

1. Criar a worktree a partir da `main`:
   `git worktree add --no-track -b hotfix/<nome> ../<repo>.worktrees/<nome> origin/main`
2. Commitar como `fix: ...` e abrir PR para a `main`. A trava de RC não se aplica.
3. Após o merge, a pipeline gera `vX.Y.(Z+1)`, publica e abre o mergeback.
4. Mergear o mergeback para que a correção chegue à `develop`.

No client, o hotfix só resolve para quem atualizar o app. Não dá para voltar a versão na máquina das pessoas: um problema em uma versão publicada é corrigido com uma versão maior.

## Revert de feature

Quando algo quebrou a `develop` e não dá tempo de corrigir antes da release:

```bash
# Remover
git fetch origin
git worktree add --no-track -b revert/<nome> ../<repo>.worktrees/revert-<nome> origin/develop
cd ../<repo>.worktrees/revert-<nome>
git revert -m 1 <sha-do-merge-commit-do-PR>
# abrir PR para a develop

# Trazer de volta, a partir do checkout principal
git fetch origin
git worktree add --no-track -b feature/<nome>-v2 ../<repo>.worktrees/<nome>-v2 origin/develop
cd ../<repo>.worktrees/<nome>-v2
git revert <sha-do-commit-de-revert>
# corrigir e abrir PR normal
```

Nunca reabra a branch antiga: os commits dela já constam no histórico. O revert não tira o `feat` original do cálculo, então a versão pode continuar subindo MINOR.

## Pipelines (GitHub Actions)

### 1. Testes

Roda em todo PR para `develop` e `main` e bloqueia o merge.

- **Política:** commitlint em todos os commits do PR, origem e destino da branch, trava de RC.
- **Qualidade:** formatação, lint e build.
- **Testes:** suíte completa. No server, unitários e E2E com um banco descartável. No client, o build roda em Windows.

### 2. Contrato

Roda no PR do server. Regera `openapi.json` e `API.md`, testa os tipos e falha se os arquivos commitados estiverem desatualizados.

- O OpenAPI é a fonte dos tipos do client, que não declara à mão tipos da API.
- PR que muda o `openapi.json` precisa de ao menos um commit `feat`, `fix` ou `chore(contrato): ...`. Sem isso não há versão nova, e o pacote de tipos não é publicado.

### 3. Release

Roda a cada merge em `develop` ou `main`. Uma falha impede as etapas seguintes.

| Etapa | `qa-hub-client` | `qa-hub-server` |
|---|---|---|
| 1 | Calcular a versão com semantic-release em dry-run | Igual |
| 2 | Gerar o instalador em um runner Windows | Gerar a imagem, sem sobrescrever uma existente |
| 3 | - | Publicar o pacote de tipos: `next` para RC, `latest` para estável |
| 4 | Criar a tag no commit buildado, com a git note que o semantic-release usa para reconhecer o canal | Igual |
| 5 | Publicar o instalador no GitHub: pre-release para RC, release para estável | Deploy no Dev (`develop`) ou em Prod (`main`) |

**Sem versão nova:**

- **Client:** nenhum instalador é gerado, porque a atualização automática exige uma versão semver.
- **Server:** na `develop`, o deploy no Dev usa a imagem `dev-<shortsha>`. Na `main`, nada é gerado.

Uma execução por branch de cada vez, sem cancelar a que está em andamento. A pipeline nunca commita em `main` ou `develop`.

### 4. Mergeback

Última etapa da release na `main`. Abre um PR `main` → `develop`, **sem auto-merge**, porque pode haver conflito.

### Versão em uso

- **Client:** o Electron lê a versão injetada no build. Onde ela aparece na interface ainda não foi desenhado.
- **Server:** informa a versão em uma rota como `/info`.

## Configuração do GitHub

Os repos são públicos: não commite nada que não possa ser lido por qualquer pessoa.

| Regra para `main` e `develop` | `qa-hub-client` | `qa-hub-server` |
|---|---|---|
| PR obrigatório, sem push direto, force push ou exclusão | Ativa | Ao criar o repo |
| Conversas resolvidas | Ativa | Ao criar o repo |
| Somente merge commit, sem squash nem rebase merge | Ativa | Ao criar o repo |
| Checks obrigatórios e branch atualizada com o destino | Quando a pipeline existir | Quando a pipeline existir |

Zero aprovações enquanto houver um desenvolvedor. Passar para uma quando houver mais.

Cuidados específicos do GitHub:

- A ruleset não limita a branch de origem do PR. Quem garante isso é o check de política.
- Não use filtro `paths` no gatilho de um check obrigatório: se o workflow não roda, o check fica pendente e trava o PR. Inicie sempre e pule as etapas internamente.
- PR aberto com o `GITHUB_TOKEN` padrão não dispara os checks normalmente. Use um GitHub App ou token próprio no mergeback.
- Dê à pipeline só as permissões necessárias: criar tags, notes e releases, publicar pacotes e abrir PR.
- Repo público recebe PR de fork. Não exponha segredos em workflows que rodam código de fork.

## Regras para agentes de IA

- Este arquivo prevalece sobre skills e instruções globais de Git.
- Criar a worktree e a branch local faz parte de uma tarefa de código que o usuário pediu. Commit, push e PR, só quando ele pedir.
- Explicar o efeito e pedir permissão antes de merge, push, rebase ou comando destrutivo.
- Nunca fazer push direto ou force push em `main` ou `develop`. A exceção é o repo `QAHub`, em que o push vai direto na `main`, sem force push.
- Diante de um problema, investigar com `git status`, `git log` e `git reflog` antes de corrigir.
- Não criar tags nem alterar a versão manualmente.
- Nunca commitar `.env`, chaves ou senhas.
