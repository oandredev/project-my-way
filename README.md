### Projeto My Way | Desenvolvimento de Sistemas para Dispositivos Móveis

**Disciplina:** Desenvolvimento de Sistemas para Dispositivos Móveis | Centro Universitário SENAC<br>

**Desenvolvido por:** [André Rodrigues](https://github.com/oandredev)

**Orientador:** Prof. Orlando C. Patriarcha

---

 <img width="187" height="187" alt="Logo do My Way" src="./doc/logo/logo-my-way.svg" />

# My Way

> Documentação do projeto **My Way**, um aplicativo mobile para organizar os cursos, certificações, aulas, workshops e outros estudos que o usuário deseja realizar, acompanhando o progresso de cada um.

---

## Sumário

- [1. Visão Geral](#1-visão-geral)
  - [1.1 Descrição do Projeto](#11-descrição-do-projeto)
  - [1.2 Integrantes](#12-integrantes)
- [2. Objetivos e Público-Alvo](#2-objetivos-e-público-alvo)
- [3. Funcionalidades](#3-funcionalidades)
  - [3.1 Telas](#31-telas)
- [4. Escopo](#4-escopo)
- [5. Requisitos](#5-requisitos)
  - [Funcionais](#funcionais)
  - [Não funcionais](#não-funcionais)
- [6. Tecnologias Adotadas](#6-tecnologias-adotadas)
  - [6.1 Front-end Mobile](#61-front-end-mobile)
  - [6.2 Back-end e Banco de Dados](#62-back-end-e-banco-de-dados)
- [7. Modelagem de Dados](#7-modelagem-de-dados)
  - [7.1 user](#71-user)
  - [7.2 category](#72-category)
  - [7.3 study_item](#73-study_item)
- [8. Endpoints](#8-endpoints)
  - [Usuário](#usuário)
  - [Categorias](#categorias)
  - [Itens de estudo](#itens-de-estudo)
- [9. Capturas de Tela](#9-capturas-de-tela)
  - [9.1 Acesso](#91-acesso)
  - [9.2 Home](#92-home)
  - [9.3 Configurações](#93-configurações)
  - [9.4 Categorias](#94-categorias)
  - [9.5 Itens de Estudo](#95-itens-de-estudo)
  - [9.6 Home com Itens](#96-home-com-itens)

---

## 1. Visão Geral

### 1.1 Descrição do Projeto

O **My Way** é um aplicativo mobile de controle de cursos e certificados. Quem estuda por conta própria ou busca qualificação profissional costuma guardar links, anotações e prazos em lugares diferentes, o que dificulta saber o que fazer primeiro, quanto já foi concluído e o que ainda está pendente.

O aplicativo reúne esses itens de estudo em um só lugar. O usuário cria suas próprias categorias, define prioridade e prazo para cada item, registra as horas realizadas e acompanha o progresso em horas e em porcentagem.

### 1.2 Integrantes

| Integrante      | GitHub                                    |
| --------------- | ----------------------------------------- |
| André Rodrigues | [oandredev](https://github.com/oandredev) |

---

## 2. Objetivos e Público-Alvo

O objetivo principal do projeto é oferecer uma ferramenta mobile simples para planejar e acompanhar estudos, permitindo que o usuário saiba o que pretende fazer, o que está em andamento e o que já concluiu.

O público-alvo é composto por estudantes e profissionais que desejam organizar sua formação, desde uma aula avulsa até uma graduação. A experiência de uso deve ser objetiva, com as informações mais importantes visíveis na tela inicial.

---

## 3. Funcionalidades

- **Cadastro e login de usuários:** o acesso às funções do aplicativo depende de um usuário cadastrado e autenticado.
- **Tela inicial com resumo:** a Home apresenta uma visão geral dos itens de estudo, com botões para as telas de criação e edição.
- **Filtros por categoria:** os filtros ficam sempre visíveis no topo da Home.
- **Pesquisa:** um campo de busca permite localizar itens de estudo.
- **Categorias personalizadas:** o usuário cria categorias com nome e cor, escolhida entre 10 cores principais.
- **Gerenciamento de itens de estudo:** cadastro, visualização, edição e exclusão de cursos, certificações, graduações, aulas, workshops e outros.
- **Prioridade e prazo:** cada item pode ser organizado por prioridade (baixa, média ou alta) e data limite.
- **Acompanhamento de progresso:** o avanço é exibido em horas e em porcentagem, e o status é calculado automaticamente.
- **Tema claro e escuro:** a interface oferece os dois modos de exibição, com a escolha feita na tela de Configurações.

### 3.1 Telas

| Tela                | Descrição                                                                      |
| ------------------- | ------------------------------------------------------------------------------ |
| Login               | Autenticação do usuário                                                        |
| Cadastro de usuário | Criação de uma nova conta                                                      |
| Home                | Resumo, filtros de categoria, pesquisa e lista de itens de estudo              |
| Item de estudo      | Criação, edição e exclusão de um item (internamente como soft delete)          |
| Categorias          | Criação, edição e exclusão de categorias e suas cores (internamente como soft) |
| Configurações       | Escolha do tema do aplicativo (claro ou escuro)                                |

---

## 4. Escopo

O escopo do projeto é o planejamento e o acompanhamento dos estudos do próprio usuário. O aplicativo não se propõe a hospedar conteúdo de cursos, realizar matrículas, nem emitir ou validar certificados. Não há perfis múltiplos nem avatar: cada conta representa um único usuário.

---

## 5. Requisitos

### Funcionais

| ID   | Nome do RF                       | Descrição                                                                                           |
| ---- | -------------------------------- | --------------------------------------------------------------------------------------------------- |
| RF01 | Entrada de usuário               | Permitir o cadastro e o login de usuários.                                                          |
| RF02 | Gerenciamento de categorias      | Criar, listar, editar e excluir categorias com nome e cor. O nome é único por usuário.              |
| RF03 | Gerenciamento de itens de estudo | Criar, listar, editar e excluir itens com tipo, categoria, prioridade, prazo e horas.               |
| RF04 | Acompanhamento de progresso      | Exibir o progresso em horas e porcentagem e calcular o status a partir das horas.                   |
| RF05 | Resumo, filtro e pesquisa        | Exibir um resumo na Home, filtrar por categoria e pesquisar itens.                                  |
| RF06 | Tema                             | Permitir o uso do aplicativo em tema claro ou escuro, com a escolha feita na tela de Configurações. |

### Não funcionais

| RNF | Característica | Subcaracterística      | Descrição                                                                             |
| --- | -------------- | ---------------------- | ------------------------------------------------------------------------------------- |
| 1   | Segurança      | Autenticação JWT       | O acesso à API é autenticado por token com data de expiração.                         |
|     |                | Criptografia de senhas | As senhas são armazenadas com hash BCrypt.                                            |
|     |                | Isolamento de dados    | Cada usuário acessa e altera somente os próprios registros.                           |
|     |                | DTOs                   | A entrada e a saída de dados da API usam DTOs implementados como `records`.           |
| 2   | Usabilidade    | Navegação              | Os filtros de categoria permanecem visíveis no topo da Home.                          |
|     |                | Temas                  | Os temas claro e escuro devem manter textos e componentes legíveis.                   |
| 3   | Arquitetura    | Comunicação            | O front-end consome uma API REST.                                                     |
|     |                | Estado                 | O aplicativo utiliza gerenciamento de estado com React Context.                       |
|     |                | Armazenamento local    | O Expo SecureStore guarda o token de acesso e o AsyncStorage guarda o tema escolhido. |
|     |                | Persistência           | Os dados são armazenados em banco de dados relacional H2.                                |

---

## 6. Tecnologias Adotadas

### 6.1 Front-end Mobile

O aplicativo é desenvolvido com [React Native](https://reactnative.dev/) e [Expo](https://expo.dev/), utilizando:

- **Linguagem:** JavaScript
- **Navegação:** [React Navigation](https://reactnavigation.org/) (native stack)
- **Gerenciamento de estado:** React Context (`AuthContext` e `ThemeContext`)
- **Armazenamento local:** [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/) (token de acesso) e AsyncStorage (tema escolhido)

### 6.2 Back-end e Banco de Dados

O back-end é uma API REST desenvolvida em [Java](https://docs.oracle.com/en/java/) 17 com [Spring Boot](https://spring.io/projects/spring-boot) 4.1.1 e Maven, utilizando:

- **Persistência:** Spring Data JPA
- **Segurança:** Spring Security, com autenticação JWT ([jjwt](https://github.com/jwtk/jjwt) 0.12.6) e senhas com hash BCrypt
- **Documentação:** [springdoc-openapi](https://springdoc.org/) (Swagger UI)
- **Banco de dados:** relacional, **H2 Database**

A API recebe, processa e armazena as informações enviadas pelo aplicativo.

---
## 7. Modelagem de Dados

A modelagem possui três tabelas, com nomes de campos em `snake_case`. Todas têm os campos `created_at` e `modified_at`. No banco, as tabelas se chamam `users` (o nome `user` conflita com o H2), `study_categories` e `study_items`. No UniModeler, as chaves estrangeiras seguem o formato `'#user_id': "user.id"`.

<table align="center">
  <tr>
    <th align="center">Diagrama da modelagem de dados</th>
  </tr>
  <tr>
    <td align="center"><img src="./doc/data/data_modeling.png" alt="Diagrama da modelagem de dados do My Way" width="640" /></td>
  </tr>
</table>

### 7.1 `user`

| Campo                        | Descrição                       |
| ---------------------------- | ------------------------------- |
| `id`                         | Chave primária                  |
| `name`                       | Nome do usuário                 |
| `email`                      | E-mail usado no login, único    |
| `password`                   | Hash BCrypt da senha            |
| `active`                     | Indica se o registro está ativo |
| `created_at` / `modified_at` | Datas de criação e modificação  |

### 7.2 `category`

| Campo                        | Descrição                                            |
| ---------------------------- | ---------------------------------------------------- |
| `id`                         | Chave primária                                       |
| `#user_id`                   | Chave estrangeira para `user.id`                     |
| `name`                       | Nome da categoria, único por usuário                 |
| `color_id`                   | Número (de 1 a 10) que identifica a cor da categoria |
| `active`                     | Controle de exclusão lógica                          |
| `created_at` / `modified_at` | Datas de criação e modificação                       |

A combinação `#user_id` + `name` é única, o que impede categorias com o mesmo nome para o mesmo usuário.

Cores disponíveis para `color_id`:

| **color_id** | **Cor** | **Hexadecimal** |
|:---:|---|---|
| 1 | <span style="color:#EF4444">■</span> Vermelho | `#EF4444` |
| 2 | <span style="color:#F97316">■</span> Laranja | `#F97316` |
| 3 | <span style="color:#F59E0B">■</span> Âmbar | `#F59E0B` |
| 4 | <span style="color:#22C55E">■</span> Verde | `#22C55E` |
| 5 | <span style="color:#14B8A6">■</span> Turquesa | `#14B8A6` |
| 6 | <span style="color:#3B82F6">■</span> Azul | `#3B82F6` |
| 7 | <span style="color:#6366F1">■</span> Índigo | `#6366F1` |
| 8 | <span style="color:#A855F7">■</span> Roxo | `#A855F7` |
| 9 | <span style="color:#EC4899">■</span> Rosa | `#EC4899` |
| 10 | <span style="color:#78716C">■</span> Cinza | `#78716C` |

### 7.3 `study_item`

| Campo                        | Descrição                                                         |
| ---------------------------- | ----------------------------------------------------------------- |
| `id`                         | Chave primária                                                    |
| `#user_id`                   | Chave estrangeira para `user.id`                                  |
| `#category_id`               | Chave estrangeira para `category.id` (opcional)                   |
| `title`                      | Título do item de estudo                                          |
| `institution`                | Instituição ou plataforma responsável                             |
| `link`                       | Link do item (opcional)                                           |
| `priority`                   | `LOW`, `MEDIUM` ou `HIGH`                                         |
| `deadline`                   | Prazo para conclusão (opcional)                                   |
| `notes`                      | Anotações do usuário (opcional)                                   |
| `total_hours`                | Carga horária total                                               |
| `done_hours`                 | Horas já realizadas                                               |
| `status`                     | `TODO`, `IN_PROGRESS` ou `DONE`                                   |
| `completed_at`               | Data de conclusão, preenchida quando o status passa a `DONE`      |
| `active`                     | Controle de exclusão lógica                                       |
| `created_at` / `modified_at` | Datas de criação e modificação                                    |

O `status` não é enviado pelo cliente: ele é calculado automaticamente a partir das horas.

| Condição                                    | Status        |
| ------------------------------------------- | ------------- |
| `done_hours` igual a 0                      | `TODO`        |
| `done_hours` maior ou igual a `total_hours` | `DONE`        |
| Qualquer outro caso                         | `IN_PROGRESS` |

---

## 8. Endpoints

As rotas marcadas com autenticação exigem o token JWT no cabeçalho `Authorization: Bearer <token>`.

### Usuário

| Método | Rota             | Autenticação | Corpo da requisição     | Resposta             | Descrição                                                          |
| ------ | ---------------- | ------------ | ----------------------- | -------------------- | ------------------------------------------------------------------ |
| `POST` | `/user/signup`   | Não          | `SignupRequest`         | `201` `UserResponse` | Cadastra um usuário                                                |
| `POST` | `/user/login`    | Não          | `LoginRequest`          | `200` `UserResponse` | Autentica o usuário e retorna o token no cabeçalho `Authorization` |
| `PUT`  | `/user`          | Sim          | `UpdateUserRequest`     | `200` `UserResponse` | Atualiza os dados do usuário autenticado (não utilizado no app)    |
| `PUT`  | `/user/password` | Sim          | `UpdatePasswordRequest` | `200` `UserResponse` | Atualiza a senha do usuário autenticado (não utilizado no app)     |

> **Observação:** os endpoints `PUT /user` e `PUT /user/password` estão implementados no back-end, mas não foram integrados ao aplicativo. Como o projeto tem caráter acadêmico e foi desenvolvido em prazo reduzido, a edição de dados e a troca de senha ficaram fora do escopo da versão atual.

### Categorias

| Método | Rota                   | Autenticação | Corpo da requisição          | Resposta                            | Descrição                             |
| ------ | ---------------------- | ------------ | ---------------------------- | ----------------------------------- | ------------------------------------- |
| `POST` | `/study-category`      | Sim          | `StudyCategoryCreateRequest` | `201` `StudyCategoryResponse`       | Cria uma categoria                    |
| `GET`  | `/study-category`      | Sim          | —                            | `200` `List<StudyCategoryResponse>` | Lista as categorias ativas do usuário |
| `PUT`  | `/study-category/{id}` | Sim          | `StudyCategoryUpdateRequest` | `200` `StudyCategoryResponse`       | Atualiza ou desativa uma categoria    |

### Itens de estudo

| Método | Rota               | Autenticação | Corpo da requisição      | Resposta                        | Descrição                        |
| ------ | ------------------ | ------------ | ------------------------ | ------------------------------- | -------------------------------- |
| `POST` | `/study-item`      | Sim          | `StudyItemCreateRequest` | `201` `StudyItemResponse`       | Cria um item de estudo           |
| `GET`  | `/study-item`      | Sim          | —                        | `200` `List<StudyItemResponse>` | Lista os itens ativos do usuário |
| `PUT`  | `/study-item/{id}` | Sim          | `StudyItemUpdateRequest` | `200` `StudyItemResponse`       | Atualiza ou desativa um item     |

A exclusão de categorias e itens é lógica (_soft delete_): o registro é atualizado com `active = false` e deixa de aparecer nas listagens.

> **Observação:** informações mais específicas sobre a API podem ser acessadas e testadas pelo [Swagger](http://localhost:8080/swagger-ui/index.html), com o back-end em execução.

---

## 9. Capturas de Tela

> **Observação:** Os prints foram feitos utilizando um celular **Samsung Galaxy S21 FE**, conforme as capturas de telas abaixo.

### 9.1 Acesso

<table align="center">
  <tr>
    <th colspan="2" align="center">Cadastro & Login</th>
  </tr>
  <tr>
    <td align="center"><img src="./doc/prints/print_1.png" alt="Tela de cadastro" width="260" /></td>
    <td align="center"><img src="./doc/prints/print_2.png" alt="Tela de login" width="260" /></td>
  </tr>
</table>

### 9.2 Home

<table align="center">
  <tr>
    <th colspan="2" align="center">Tela principal</th>
  </tr>
  <tr>
    <th align="center">☀️ MODO CLARO</th>
    <th align="center">🌙 MODO ESCURO</th>
  </tr>
  <tr>
    <td align="center"><img src="./doc/prints/print_3.png" alt="Home vazia no tema claro" width="260" /></td>
    <td align="center"><img src="./doc/prints/print_4.png" alt="Home vazia no tema escuro" width="260" /></td>
  </tr>
</table>

### 9.3 Configurações

<table align="center">
  <tr>
    <th colspan="2" align="center">Tela de Configurações</th>
  </tr>
  <tr>
    <th align="center">☀️ MODO CLARO</th>
    <th align="center">🌙 MODO ESCURO</th>
  </tr>
  <tr>
    <td align="center"><img src="./doc/prints/print_5.png" alt="Configurações no tema claro" width="260" /></td>
    <td align="center"><img src="./doc/prints/print_6.png" alt="Configurações no tema escuro" width="260" /></td>
  </tr>
</table>

### 9.4 Categorias

<table align="center">
  <tr>
    <th colspan="2" align="center">Formulário de criação de categorias</th>
  </tr>
  <tr>
    <th align="center">☀️ MODO CLARO</th>
    <th align="center">🌙 MODO ESCURO</th>
  </tr>
  <tr>
    <td align="center"><img src="./doc/prints/print_7.png" alt="Nova categoria no tema claro" width="260" /></td>
    <td align="center"><img src="./doc/prints/print_8.png" alt="Nova categoria no tema escuro" width="260" /></td>
  </tr>
</table>

<table align="center">
  <tr>
    <th colspan="2" align="center">Visão geral das categorias</th>
  </tr>
  <tr>
    <th align="center">☀️ MODO CLARO</th>
    <th align="center">🌙 MODO ESCURO</th>
  </tr>
  <tr>
    <td align="center"><img src="./doc/prints/print_9.png" alt="Categorias no tema claro" width="260" /></td>
    <td align="center"><img src="./doc/prints/print_10.png" alt="Categorias no tema escuro" width="260" /></td>
  </tr>
</table>

### 9.5 Itens de Estudo

<table align="center">
  <tr>
    <th colspan="2" align="center">Formulário de criação de um item de estudo - pt. 1</th>
  </tr>
  <tr>
    <th align="center">☀️ MODO CLARO</th>
    <th align="center">🌙 MODO ESCURO</th>
  </tr>
  <tr>
    <td align="center"><img src="./doc/prints/print_11.png" alt="Novo item de estudo, parte 1, no tema claro" width="260" /></td>
    <td align="center"><img src="./doc/prints/print_12.png" alt="Novo item de estudo, parte 1, no tema escuro" width="260" /></td>
  </tr>
</table>

<table align="center">
  <tr>
    <th colspan="2" align="center">Formulário de criação de um item de estudo - pt. 2</th>
  </tr>
  <tr>
    <th align="center">☀️ MODO CLARO</th>
    <th align="center">🌙 MODO ESCURO</th>
  </tr>
  <tr>
    <td align="center"><img src="./doc/prints/print_13.png" alt="Novo item de estudo, parte 2, no tema claro" width="260" /></td>
    <td align="center"><img src="./doc/prints/print_14.png" alt="Novo item de estudo, parte 2, no tema escuro" width="260" /></td>
  </tr>
</table>

### 9.6 Home com Itens

<table align="center">
  <tr>
    <th colspan="2" align="center">Tela com itens de estudo</th>
  </tr>
  <tr>
    <th align="center">☀️ MODO CLARO</th>
    <th align="center">🌙 MODO ESCURO</th>
  </tr>
  <tr>
    <td align="center"><img src="./doc/prints/print_15.png" alt="Home com itens no tema claro" width="260" /></td>
    <td align="center"><img src="./doc/prints/print_16.png" alt="Home com itens no tema escuro" width="260" /></td>
  </tr>
</table>
