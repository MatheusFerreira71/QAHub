# QAHub

QAHub é um aplicativo desktop de chamados técnicos para equipes de QA. Cada chamado é testado isolado, na máquina de quem testa, com o sistema inteiro rodando em Docker: as imagens da branch do chamado e a versão estável do resto.

Este repositório é o ponto de entrada do projeto e reúne a documentação. O código fica nos repositórios listados abaixo.

## O problema

Em um ambiente de testes compartilhado, o chamado de um dev quebra o de outro. O QA reprova o chamado errado, e a métrica do dev piora por uma falha que não é dele. No QAHub, o QA testa como se estivesse no computador do dev.

## Como funciona

1. O dev sobe a branch. A pipeline gera as imagens dos serviços alterados e avisa o QAHub.
2. O chamado fica **Em preparação** e junta as imagens que chegarem com o mesmo código do card.
3. O dev confere os serviços e libera para teste. O chamado entra na fila como **Pendente**.
4. Um QA inicia o teste. O sistema sobe na máquina dele, e o chamado fica **Em andamento**.
5. O QA registra o resultado: **Aprovado**, **Reprovado** ou **Problema de ambiente**.

As regras completas estão no [CLAUDE.md](CLAUDE.md).

## Repositórios

| Repositório | Responsabilidade | Stack | Situação |
|---|---|---|---|
| [qa-hub-client](https://github.com/MatheusFerreira71/qa-hub-client) | Aplicativo desktop e design system | Electron | Criado, só com o design system |
| `qa-hub-server` | Backend | NestJS | Ainda não criado |

## Previews

Nenhum preview publicado ainda.

## Documentação

- [CLAUDE.md](CLAUDE.md): regras do fluxo, arquitetura, vocabulário, segurança e decisões em aberto.
- [Fluxo Git](docs/fluxo-git.md): branches, commits, versões, releases e regras do GitHub.
- [Design system](https://github.com/MatheusFerreira71/qa-hub-client/tree/main/design-system): tokens, ícones e CSS de referência dos componentes.

## Situação

O projeto está na fase de design das telas.
