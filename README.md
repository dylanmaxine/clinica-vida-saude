# clinica-vida-saude
Sistema de Gestão de uma Clínica Médica desenvolvido com PostgreSQL e pgAdmin 4. 4.
# Sistema de Gestão da Clínica Médica Vida & Saúde

## 1. Descrição do projeto

O projeto consiste no desenvolvimento de um banco de dados relacional para uma clínica médica fictícia chamada Vida & Saúde. O objetivo é organizar as informações de pacientes, médicos, especialidades, consultas, atendimentos e usuários, facilitando o gerenciamento das atividades da clínica.

## 2. Estrutura do banco de dados

O banco de dados é composto por seis tabelas:

- **PACIENTE:** armazena os dados dos pacientes.
- **MÉDICO:** contém as informações dos médicos.
- **ESPECIALIDADE:** registra as especialidades médicas.
- **CONSULTA:** armazena os agendamentos.
- **ATENDIMENTO:** registra observações e orientações dos atendimentos.
- **USUARIO:** armazena os dados de acesso ao sistema.

Foram utilizadas chaves primárias e estrangeiras para identificar os registros e estabelecer os relacionamentos entre as tabelas.

## 3. Tecnologias e pré-requisitos

Para desenvolver e executar o projeto, foram utilizadas as seguintes ferramentas:

- PostgreSQL: sistema gerenciador de banco de dados.
- pgAdmin 4: ferramenta utilizada para administrar o banco e executar os comandos SQL.

Também é necessário possuir o banco de dados `clinica_vida_saude` criado e uma conexão ativa com o servidor PostgreSQL.

## 4. Ordem de execução dos scripts

Para executar o projeto corretamente, recomenda-se seguir esta sequência:

1. Configurar o ambiente com PostgreSQL e pgAdmin 4.
2. Criar o banco de dados `clinica_vida_saude`.
3. Executar os comandos CREATE TABLE para criar as seis tabelas.
4. Executar os comandos INSERT para inserir os registros, respeitando a ordem das dependências entre as tabelas.
5. Executar os comandos SELECT para consultar e verificar os dados, utilizando filtros, ordenações e JOINs.
6. Executar os comandos UPDATE para testar a atualização de registros.
7. Executar os comandos DELETE para testar exclusões controladas, respeitando as chaves estrangeiras.

## 5. Considerações finais

O desenvolvimento do projeto permitiu aplicar os conhecimentos de modelagem de dados e SQL, praticando a criação de tabelas, inserção, consulta, atualização e exclusão de registros. Também foi possível compreender a importância dos relacionamentos e da integridade dos dados em um banco de dados relacional.
