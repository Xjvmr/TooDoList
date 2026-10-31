# TaskManager API

API REST de gerenciamento de tarefas desenvolvida com **Java 21 e Spring Boot**. Projeto de estudo de backend com cadastro de usuários, autenticação HTTP Basic e persistência com JPA.

## Tecnologias

Java 21 · Spring Boot 4.0.5 · Spring Web · Spring Data JPA · H2 · BCrypt · Lombok · Maven

## O que o projeto demonstra

- Cadastro de usuários com verificação de nome de usuário duplicado.
- Hash de senhas com BCrypt.
- Autenticação das rotas de tarefas com filtro HTTP.
- Criação de tarefas com validação das datas de início e término.
- Listagem por usuário autenticado e verificação de autoria na atualização.

## Endpoints implementados

| Método | Rota | Função | Autenticação |
| --- | --- | --- | --- |
| POST | `/users/cadastro` | Cadastrar usuário | Não |
| POST | `/tasks/create` | Criar tarefa | HTTP Basic |
| GET | `/tasks/` | Listar tarefas do usuário | HTTP Basic |
| PUT | `/tasks/{id}` | Atualizar tarefa | HTTP Basic |

## Como executar

Pré-requisitos: **JDK 21** e acesso à internet para baixar as dependências.

```bash
git clone https://github.com/JVictorMachado/task-manager-api.git
cd task-manager-api/taskManeger
```

Windows (PowerShell):

```powershell
.\mvnw.cmd spring-boot:run
```

Linux / macOS:

```bash
sh mvnw spring-boot:run
```

A aplicação usa a porta padrão `8080`. Para exercitar as rotas protegidas, configure HTTP Basic no seu cliente de API com o usuário e a senha cadastrados.

## Estrutura

O projeto Maven está na pasta `taskManeger/`.

- `user/`: cadastro, entidade e repositório de usuários.
- `task/`: criação, consulta e atualização de tarefas.
- `filter/`: autenticação HTTP Basic.
- `erros/`: tratamento de exceções.
- `src/main/resources/`: configuração da aplicação.

## Escopo atual

Este é um projeto de estudo. A exclusão de tarefas ainda não está implementada. A configuração de persistência e os testes ficam no projeto Maven; a presença de dependências de teste não representa cobertura completa dos comportamentos.

## Autor

[João Victor Machado](https://github.com/JVictorMachado)
