# QAHub: ambiente raiz

Esta pasta é a raiz do ambiente e também o repo `QAHub`, que guarda só a documentação do projeto. Ela agrupa os repos de código e as worktrees de cada um, que ficam fora do Git daqui.
Este arquivo cobre o que vale para todos. Stack, comandos e convenções de código ficam no `CLAUDE.md` de cada repo.

## O projeto

QAHub é um aplicativo desktop de chamados técnicos para equipes de QA. Cada chamado é testado isolado, **na máquina de quem testa**,
com o sistema inteiro rodando em Docker: as imagens da branch do chamado e a versão estável do resto.

**O problema que resolve:** em um ambiente de testes compartilhado, o chamado de um dev quebra o de outro. O QA reprova o chamado errado,
e a métrica do dev piora por uma falha que não é dele. No QAHub, o QA testa como se estivesse no computador do dev.
Conflitos entre branches aparecem depois, na `develop`, e são do time.

### Fluxo do chamado

Este é o fluxo dos projetos testados **com** o QAHub. O Git do próprio QAHub está em [docs/fluxo-git.md](docs/fluxo-git.md).

1. O dev sobe a branch. A pipeline gera as imagens dos serviços alterados, publica no registry e chama o webhook do projeto.
2. O chamado fica Em preparação e junta as imagens que chegarem com o mesmo código do card. Se o webhook falhar, dá para cadastrar o chamado à mão.
3. O dev confere a lista de serviços e clica em "Liberar para teste". O chamado entra na fila como Pendente, sem responsável.
4. Um QA do projeto assume o chamado e inicia a execução. O sistema sobe na máquina dele, e o chamado fica Em andamento.
5. O QA encerra a execução e registra um resultado:
   - **Aprovado:** o QAHub avisa por webhook de saída. A pipeline ou o dev abre o PR para a `develop`. O QAHub não escreve no Git.
   - **Reprovado:** exige motivo. O dev corrige, sobe e libera de novo. O mesmo chamado volta para Pendente, em uma nova rodada, para o mesmo QA.
   - **Problema de ambiente:** o sistema não subiu ou falhou por fora do chamado. Não conta na métrica do dev.

### Regras do fluxo

- **Só o dev sabe quando o chamado está completo.** O QAHub nunca coloca um chamado na fila sozinho, nem quando ele mexe em um serviço só.
- **Liberar congela a rodada:** a lista de serviços, com o commit e a imagem de cada um. O resultado vale só para essa lista.
- **Push depois de liberar não interrompe o teste.** A versão nova espera no chamado e só abre outra rodada quando for liberada, mesmo depois de aprovado. As rodadas antigas ficam no histórico.
- **A rodada nova herda o que não mudou.** Se só o back foi corrigido, o front continua com a imagem da rodada anterior.
- **O mesmo aviso repetido não muda nada.** A pipeline pode reenviar o mesmo commit sem duplicar imagem nem chamado.
- **Projeto sem Docker Compose** recebe chamados, mas ninguém consegue liberar para teste. O chamado fica Em preparação até um Admin adicionar o Docker Compose.
- **Serviço fora do Docker Compose:** se o chamado já recebeu um serviço que o Docker Compose adicionado ou trocado depois não tem, a liberação fica bloqueada e a tela diz qual serviço falta. O chamado fica Em preparação até um Admin corrigir o arquivo.
- **Docker Compose trocado depois da liberação:** o app confere os serviços de novo quando o QA inicia o teste. Se faltar um serviço do chamado, o sistema não sobe e o chamado volta para Em preparação. Não conta na métrica do dev.
- **Problema de ambiente:** o chamado volta para Pendente, na mesma rodada e com o mesmo QA, que tenta de novo quando o problema for resolvido. A tentativa fica no histórico. Os Admins e o autor do chamado recebem um aviso no sino do QAHub.
- **Docker ausente ou parado:** o app confere quando o QA inicia o teste. O teste não começa, a tela diz se falta instalar ou abrir o Docker e oferece "Tentar novamente". O chamado continua como estava.
- **Iniciar o teste já assume o chamado.** Não há um passo separado para assumir.
- **Parar o teste** encerra sem resultado: o chamado volta para Pendente, na mesma rodada e com o mesmo QA.
- **Sistema que não subiu** não pode ser aprovado. O QA registra Problema de ambiente ou, se a falha for do próprio chamado, Reprovado.
- **O resultado é salvo antes de o sistema ser encerrado.** Se a conexão falhar, o sistema continua no ar.
- **Problema de ambiente exige um texto** com o que aconteceu, de até 1000 caracteres.
- **Motivo da reprovação:** texto obrigatório, de até 1000 caracteres, e até 5 imagens opcionais, em JPG ou PNG de até 5 MB cada. Vídeo não é aceito.
- **Rodada nova antes do resultado:** se ninguém iniciou o teste (Pendente), a rodada nova substitui a que estava na fila. Em andamento, ela só pode ser liberada depois do resultado.
- **A lista de serviços vem da pipeline** ou, quando ela falha, do cadastro à mão. O dev não remove serviço da lista. Para corrigir, envia outro commit.
- **QA removido do projeto ou inativado:** os chamados abertos dele voltam para a fila, sem responsável. Um teste em andamento é encerrado sem resultado, e o chamado volta para Pendente na mesma rodada. Os resultados já registrados continuam no histórico, com o nome da pessoa.
  Antes de a remoção ou a inativação valer, o Admin confirma em uma janela que diz quantos chamados voltam para a fila e se há teste em andamento. Sem chamado aberto, a remoção não pede confirmação.

### Montagem do ambiente

- O **Docker Compose do projeto** descreve o sistema inteiro (backend, frontend, e-mail, fila) e aponta para a versão estável, como a tag `main`.
- O **chamado** guarda só os serviços alterados e a imagem de cada um. O nome do serviço é o mesmo do compose.
- Ao iniciar, o app gera um segundo arquivo com essas imagens e sobe os dois. O compose do projeto não é editado:
  `docker compose -p qahub-<chamado>-<rodada> -f docker-compose.yml -f chamado.yml up`
- Todo serviço usa `image`. `build` não funciona, porque quem testa não tem o código-fonte.
- Uma execução por vez em cada máquina, porque as portas do compose são fixas. Encerrar remove containers e volumes, e cada teste começa limpo.

### Chamado em mais de um repositório

- Front e back em repositórios separados são duas pipelines, dois webhooks e um chamado só.
- O código do card une os dois. Ele precisa estar no nome da branch em todos os repositórios, para a pipeline poder enviar.
- Se o mesmo serviço chegar mais de uma vez antes da liberação, vale o commit mais recente.
- O webhook de saída lista todos os serviços e commits da rodada. Assim, cada repositório abre o próprio PR, e um commit fora da lista não está aprovado.

### Webhook de entrada

Um endereço e um segredo por projeto. O contrato é do QAHub, então serve para qualquer pipeline. Campos: código do card, título, autor (e-mail), branch, commit e lista de serviços, cada um com a imagem e o digest.

- O Admin gera o segredo em Configurar, na aba Pipeline. Ele aparece uma vez só. Depois, a tela mostra os 4 últimos caracteres.
- Gerar outro segredo invalida o anterior na hora. O novo precisa ir para a pipeline de cada repositório.
- A situação da conexão vem do último aviso: Não conectada, Aguardando aviso, Conectada, Com problema ou Pausada (projeto arquivado).

### Cadastro à mão

Serve para quando o webhook falha. Leva os mesmos dados, menos o digest, e segue as mesmas regras de um aviso da pipeline.

- **Não libera para teste:** o chamado novo fica Em preparação.
- **Chamado que já existe:** com o mesmo projeto e o mesmo código, os serviços entram nele, e o título e o autor não mudam. Vale para o serviço que faltou e para a correção de um reprovado.
- **Autor:** o Dev cadastra só em nome próprio. O QA e o Admin escolhem um Dev do projeto. Projeto sem Dev não aceita cadastro à mão.
- **Serviços:** a pessoa marca os que mudaram, entre os do Docker Compose, e informa branch, commit e tag. O endereço da imagem é fixo, e a tag da versão estável é recusada.
- **Projeto sem Docker Compose:** o chamado é cadastrado sem serviços.
- **Branch sem o código do card:** a tela só avisa. Os próximos avisos da pipeline não entram no chamado.
- **Projetos disponíveis:** só os ativos. Para Dev e QA, só os de que a pessoa participa.
- **Origem:** o serviço cadastrado assim aparece com "À mão" na coluna Recebido, e o QAHub guarda quem cadastrou.

### Webhook de saída

Um endereço `https` por projeto, opcional, que pode ser da pipeline ou do kanban. Vai assinado com o mesmo segredo do projeto.

### Projeto arquivado

- Recusa os avisos da pipeline, e ninguém inicia teste. Os chamados abertos ficam parados.
- Quem já está testando termina e registra o resultado. Se aprovar, o webhook de saída é enviado. A confirmação de arquivar diz quantos testes estão em andamento.
- Só o Admin arquiva e reativa. Ao reativar, os chamados continuam do mesmo ponto.

## Arquitetura

- **App desktop:** Electron, só para Windows por enquanto. O processo main controla o Docker local por `child_process`. O renderer só exibe a interface e fala com o main por IPC.
- **Backend:** NestJS. Recebe e envia webhooks, com reenvio quando o destino falha.
- **Pipeline:** a da empresa, como GitHub Actions, GitLab CI ou Azure Pipelines. Publica uma tag única por commit e mantém a `main` atualizada.
- **Registry:** o da empresa, como AWS ECR ou Azure Container Registry. O endereço vem do compose.
  O acesso usa o login do Docker já feito na máquina. O QAHub não pede nem guarda credencial de registry e avisa quando faltar login.
- **Máquina de quem testa:** Docker com Compose v2.

O foco atual é o layout.

## Vocabulário do domínio

Use estes termos na interface, nas specs e nas conversas.

| Termo | Significado | Valores no design |
|---|---|---|
| Chamado | Item a testar, com ID, título, projeto, autor, responsável e uma ou mais imagens Docker | Em preparação, Pendente, Em andamento, Aprovado, Reprovado |
| Rodada | Uma versão do chamado liberada para teste: serviços, commits e imagens congelados, com o seu resultado | Aprovado, Reprovado, Problema de ambiente |
| Projeto | Agrupa chamados e guarda o Docker Compose, os participantes e o webhook | Ativo, Arquivado |
| Usuário | Membro da equipe | Perfil: Admin, QA, Dev. Situação: Ativo, Inativo |
| Execução | Containers do sistema rodando na máquina do usuário para testar um chamado | Iniciar, parar |

### Perfis

| Ação | Admin | QA | Dev |
|---|---|---|---|
| Gerenciar projetos e usuários | Sim | Não | Não |
| Assumir, executar, aprovar e reprovar | Sim | Sim | Não |
| Cadastrar chamado à mão | Sim | Sim | Sim |
| Liberar para teste | Sim | Não | Sim, qualquer Dev do projeto |
| Ver chamados e motivos de reprovação | Sim | Sim | Sim |

Quem cria o projeto não entra como participante, e o projeto pode ser salvo sem ninguém.

## Organização da pasta

```
<raiz>/
  .gitignore               ignora tudo, menos o que for liberado com "!"
  README.md                apresentação do projeto e links dos repos e previews
  CLAUDE.md
  ESTADO.md                controle entre sessões, só local
  docs/
    fluxo-git.md           fluxo Git dos repos de código
  <repo>/                  checkout principal, na branch padrão
  <repo>.worktrees/
    <nome>/                uma worktree por tarefa, com o nome da branch sem o prefixo
```

- Na raiz, comandos git valem só para a documentação. Para código, rode de dentro do repo ou da worktree.
- Um arquivo novo na raiz só sobe se for liberado no `.gitignore`. Nunca libere `ESTADO.md` nem as pastas dos repos.
- Antes de editar, confirme em qual repo e worktree você está: `git rev-parse --show-toplevel` e `git branch --show-current`.
- Desenvolva em worktree. O checkout principal fica limpo, na branch padrão.
- Uma tarefa que atravessa repos usa o mesmo nome de branch em todos, com um PR por repo.
- Não remova worktrees com alterações não commitadas nem mexa em worktrees de outra tarefa.

### Repositórios

Atualize esta tabela e a do `README.md` ao criar cada repo.

| Repo | Responsabilidade | Stack | Situação |
|---|---|---|---|
| `QAHub` | Documentação do projeto (esta pasta) | Markdown | Criado |
| `qa-hub-client` | Frontend: aplicativo desktop e design system | Electron | Criado, só com o design system |
| `qa-hub-server` | Backend | NestJS | Ainda não criado |

## Git

Leia [docs/fluxo-git.md](docs/fluxo-git.md) antes de criar branch, commitar, abrir PR ou mexer em release. Ele prevalece sobre skills de Git. O essencial:

- **`QAHub` (esta pasta):** só documentação. Commit e push direto na `main`, sem PR.
- **Repos de código:** `develop` é a integração e `main` é a produção. Tudo entra por PR, com merge commit.
- **Branch:** nasce da `origin/develop`, em worktree, com prefixo `feature/`, `fix/`, `chore/`, `refactor/`, `docs/`, `test/` ou `revert/`. Só `hotfix/` nasce da `main`.
- **Commits:** Conventional Commits. O tipo define a versão, e ninguém cria tag à mão.
- **Cards:** são as issues do GitHub, ligadas na descrição do PR com `Closes #12`. O número não vai no nome da branch.
- **Ordem de release:** o server sai antes do client e continua compatível com clients antigos.
- **Permissão:** commit, push, PR, merge e rebase só quando o usuário pedir ou autorizar.
- **Repos públicos:** não commite nada que não possa ser lido por qualquer pessoa.

## Design

Fonte da verdade: arquivo **QA Hub** no Penpot, acessível pelo MCP `penpot`.

- `Principais`: telas Dashboard, Projetos e Usuários, em 1440x1024, e o Dashboard com chamado em preparação e em teste.
- `Acesso`: login, recuperação e criação de senha e os e-mails de senha.
- `Usuários`: cadastro, Meu perfil, visualização e edição de usuário.
- `Projetos`: cadastro e configuração de projeto, com dados gerais, usuários, Docker Compose e pipeline.
- `Chamados`: chamado antes do teste, com serviços, liberação e versão nova.
- `Teste do chamado`: iniciar, subir o sistema, testar, parar e registrar o resultado.
- `Style Guide`: componentes, paleta, tipografia, espaçamento e raio.
- Temas de tokens: `Light` e `Dark`.

A pasta `qa-hub-client/design-system/` é a cópia local dos tokens e componentes. Leia `qa-hub-client/design-system/README.md` antes de criar interface.

Regras:

- Não altere o arquivo do Penpot sem pedido explícito.
- Quando um token mudar no Penpot, atualize `qa-hub-client/design-system/tokens.json` e rode `node qa-hub-client/design-system/build.mjs`.
  Não edite `tokens.css` nem `preview-data.js` à mão.
- Nos componentes, use tokens semânticos (`text.primary`, `bg.surface`, `status.success.bg`).
  Os tokens base (`brand.primary.500`) e o hexadecimal não mudam com o tema.
- Fonte: Inter. No editor do Docker Compose, JetBrains Mono (token `code`). Espaçamento: 2xs 2, xs 4, sm 8, ms 12, md 16, lg 24. Raio: md 8, lg 16, full 100.
- Itens por página nas listas principais: 10 chamados, 9 projetos e 12 usuários. As quantidades e os totais das telas do Penpot são só exemplo.
- As medidas fixas das telas do Penpot são de 1440 px. No código, siga as regras de largura do README do design system.
- Se uma tela ou estado não existir no design, pergunte antes de inventar.

## Segurança da execução local

O QAHub inicia containers na máquina de quem testa. Trate toda imagem e todo compose como código não confiável:

- Execute somente o compose do projeto com as imagens do chamado, e somente por ação do usuário.
- Confira o compose no cadastro e de novo antes de executar. Recuse `privileged`, socket do Docker, pastas da máquina e `build`.
- Aceite do webhook só imagens do mesmo repositório que o compose já usa naquele serviço. Muda a tag, nunca o endereço.
- Exija assinatura (HMAC) no webhook, com o segredo do projeto.
- Guarde o digest da imagem em cada rodada, porque uma tag pode mudar de conteúdo:
  - **Pelo webhook:** a pipeline envia o digest junto com a imagem.
  - **À mão:** o app grava o digest no primeiro início do teste, depois de baixar a imagem e antes de subir o sistema. O servidor não acessa o registry.
  - **Depois de gravado:** o app sobe a imagem pelo digest, e não pela tag, também nas outras tentativas da rodada. O serviço herdado leva o digest para a rodada nova.
- Não use `--privileged`, não monte o socket do Docker nem pastas do usuário no container.
- Chame o Docker com `spawn` ou `execFile` e argumentos em array. Nunca use `exec` nem `shell: true` com texto vindo do chamado.
- O renderer não acessa Node nem `child_process`: mantenha `contextIsolation` ligado e exponha no preload só as ações necessárias.
- Não grave credenciais de registry em código, logs ou chamados.

## Decisões em aberto

Não assuma uma resposta. Pergunte e registre neste arquivo quando for decidido.

- Framework de interface do renderer.
- Banco de dados e fila do backend.
- Hospedagem do backend, nos ambientes Dev e Prod.
- Assinatura do instalador do Windows. Sem ela, o Windows mostra um alerta ao instalar.
- Até quando o server aceita versões antigas do client.
- Como o banco do sistema testado recebe dados iniciais, já que cada execução começa vazia.
