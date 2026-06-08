# Evidências — Atividade CRUD com ORM (ORMLite/SQLite)

Capturas de tela comprovando a execução das operações CRUD do projeto Pokédex,
utilizando ORM (Object-Relational Mapping) com ORMLite e banco SQLite,
conforme o conteúdo da aula teórica.

> As imagens devem ficar nesta mesma pasta (raiz do repositório) com os nomes
> abaixo, OU ajuste os caminhos conforme onde você as colocar.

---

## 1. CREATE — Cadastro de Pokémons

Inserção de Pikachu, Charizard e Bulbasaur no banco através do método
`create()` do Repository (ORMLite executa o INSERT automaticamente).

![Create](create.jpeg)

---

## 2. RETRIEVE — Listagem e busca por ID

Listagem de todos os Pokémons com `loadAll()` (`queryForAll`) e busca de um
registro específico com `loadFromId()` (`queryForId`).

![Retrieve](retrieve.jpeg)

---

## 3. UPDATE — Atualização de nível

O nível do Pikachu é alterado de 12 para 20 através do método `update()`
do Repository.

![Update](update.jpeg)

---

## 4. DELETE — Remoção de Pokémon

O Charizard é removido do banco através do método `delete()` do Repository,
e a lista final é exibida sem ele.

![Delete](delete.jpeg)

---

## Conclusão

As quatro operações CRUD foram executadas com sucesso através do mapeamento
objeto-relacional (ORM) com ORMLite. Em nenhum momento foi necessário escrever
SQL manualmente: o ORMLite traduziu as chamadas de objetos Java (`create`,
`queryForId`, `queryForAll`, `update`, `delete`) em comandos SQL no banco SQLite.
