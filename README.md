Projeto: Sistema de Gerenciamento de Pets – PetHouse

1. Contextualização

Imagine que você foi contratado para desenvolver um sistema para uma creche de animais chamada PetHouse.

Atualmente, a empresa realiza o controle dos animais cadastrados por meio de planilhas e anotações manuais. Esse processo dificulta a consulta de informações, atualização de cadastros e organização dos dados.

Para solucionar esse problema, a empresa precisa de um sistema de gerenciamento de animais, permitindo que seus funcionários realizem operações de cadastro, consulta, edição e exclusão.

2. Objetivo

Desenvolver uma aplicação web monolítica para gerenciamento dos animais cadastrados na PetHouse, contemplando as operações básicas de um CRUD (Create, Read, Update e Delete).

3. Funcionalidades obrigatórias

3.1. Dashboard / Listagem

Criar uma tela inicial que apresente os animais cadastrados.

A listagem deverá exibir:

Nome do animal;

Nome do tutor;

Raça;

Idade;

Porte;

Telefone do tutor.

Também deverá apresentar:

Opção para cadastrar um novo animal;

Opção para visualizar ou editar um cadastro;

Opção para excluir um cadastro;

Campo de pesquisa para localizar animais.

3.2. Cadastro de animais

Criar um formulário com os seguintes campos:

Nome do animal;

Nome do tutor;

Raça;

Idade;

Porte (Pequeno, Médio ou Grande);

Telefone do tutor.

3.3. Edição de animais

Permitir a edição de um animal já cadastrado.

Ao selecionar a opção de edição, os dados atuais deverão ser carregados no formulário.

Após salvar, a listagem deverá refletir as informações atualizadas.

3.4. Exclusão de animais

Permitir a exclusão de animais cadastrados.

Antes de realizar a exclusão, deverá ser apresentada uma confirmação da ação.

3.5. Pesquisa de animais

Implementar uma funcionalidade de pesquisa que permita localizar animais pelo nome do animal ou pelo nome do tutor.

A pesquisa deverá atualizar os resultados sem a necessidade de recarregar a página inteira.

4. Regras de negócio

O nome do animal é obrigatório.

O nome do tutor é obrigatório.

O telefone do tutor é obrigatório.

A idade não pode ser negativa.

Não deve ser possível salvar cadastros com informações obrigatórias inválidas.

Cada animal deverá possuir um identificador único.

Após uma edição, as informações atualizadas deverão aparecer na listagem.

Após uma exclusão, o animal deverá deixar de aparecer na listagem.

A pesquisa deverá considerar tanto o nome do animal quanto o nome do tutor.

O sistema deverá tratar situações em que nenhum animal seja encontrado.

5. Tecnologias obrigatórias

O projeto deverá ser desenvolvido utilizando as seguintes tecnologias:

Tecnologia

Aplicação

Node.js + Express.js

Backend e servidor

SQLite3

Banco de dados

Handlebars (HBS)

Template engine

MVC

Padrão arquitetural

Bootstrap 5

Estilização da interface

HTMX

Requisições e atualização dinâmica de conteúdo

SQL puro

Criação e evolução do banco através de migrations

Docker

Opcional

Observações técnicas:

A aplicação deverá seguir uma arquitetura monolítica.

A organização deverá respeitar a separação entre Models, Views e Controllers.

As páginas deverão utilizar Handlebars com reutilização de layouts e partials.

As operações de banco de dados deverão utilizar SQL puro, sem ORM.

As migrations deverão ser implementadas utilizando arquivos SQL.

Deverá existir um processo de seed para popular o banco com dados de exemplo.

O HTMX deverá ser utilizado para realizar atualizações parciais da interface, evitando recarregamentos completos desnecessários.

6. Banco de dados

Criar a estrutura necessária para armazenar os animais cadastrados.

A estrutura deverá ser criada por meio de migrations SQL.

Também deverá ser disponibilizado um seed contendo exemplos de registros para facilitar a validação da aplicação.

Os dados de exemplo deverão contemplar diferentes portes, raças e idades.

7. Organização do projeto

O projeto deverá possuir uma estrutura organizada, respeitando o padrão MVC.

A separação de responsabilidades deverá contemplar:

Models: acesso e manipulação dos dados no banco.

Views: templates Handlebars, layouts e partials.

Controllers: tratamento das requisições e regras de negócio.

Routes: definição dos endpoints da aplicação.

Database: conexão, migrations e seeds.

A estrutura interna poderá ser organizada conforme a decisão técnica do desenvolvedor, desde que respeite os princípios de separação de responsabilidades.

8. Utilização de inteligência artificial

A utilização de ferramentas de inteligência artificial está permitida durante todo o desenvolvimento.

Entretanto, o desenvolvedor deverá compreender a solução implementada e conseguir explicar as decisões técnicas, a estrutura do projeto e as funcionalidades desenvolvidas.

9. Entrega

Ao finalizar o teste, disponibilizar:

Código-fonte do projeto;

Arquivos SQL das migrations;

Arquivos de seed;

Arquivo README com instruções para instalação e execução;

Arquivo Dockerfile e/ou Docker Compose, caso opte por utilizar Docker.

10. Prazo

Tempo sugerido: 4 a 5 horas.

O foco principal do teste é avaliar interpretação de requisitos, raciocínio lógico, organização de código, domínio das tecnologias propostas e capacidade de resolver problemas.

Boa sorte!
