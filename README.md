# Pokédex ORM — CRUD com ORMLite e SQLite

Projeto da disciplina de POO demonstrando as operações **CRUD**
(Create, Retrieve, Update, Delete) usando **ORM** (Object-Relational Mapping)
com **ORMLite** e banco de dados **SQLite**, conforme o conteúdo da aula teórica.

## Tecnologias
- Java 17+
- Maven (gerenciamento de dependências)
- ORMLite (ormlite-core + ormlite-jdbc)
- SQLite (driver sqlite-jdbc — não precisa instalar banco)
- SLF4J (logging)

## Arquitetura (seguindo o tutorial da aula)
- `Database` — gerencia a conexão com o banco SQLite.
- `model/Pokemon` — classe entidade, anotada com `@DatabaseTable` e `@DatabaseField`.
- `repository/PokemonRepository` — padrão Repository com as operações CRUD
  (`create`, `loadFromId`, `loadAll`, `update`, `delete`).
- `Main` — demonstra cada operação.

## Como rodar
```bash
mvn compile
mvn exec:java
```
O banco é criado automaticamente no arquivo `pokedex.db`.

## Evidências
As capturas de tela estão em [EVIDENCIAS.md](EVIDENCIAS.md).
