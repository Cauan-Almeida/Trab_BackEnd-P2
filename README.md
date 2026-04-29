# CRUD de Tarefas - Backend com FastAPI e PostgreSQL

Este projeto contem uma API RESTful para um CRUD (Create, Read, Update, Delete) de Tarefas, desenvolvido como parte da **tarefa da P2 da disciplina de Backend**, ministrada pelo **Professor Fabricio Dias**.

## Tecnologias Utilizadas
- **FastAPI**: Framework web
- **PostgreSQL**: Banco de dados (instanciado via Docker)
- **SQLAlchemy**: ORM 
- **Alembic**: Migrations
- **Pydantic**: Validacao de dados

## Como foi feito
O projeto foi estruturado da seguinte forma:
-  + 'database.py' + : Configura a engine e conexao com o banco usando SQLAlchemy.
-  + 'models.py' + : Define a classe Tarefa mapeada para a tabela no banco.
-  + 'schemas.py' + : Define os modelos Pydantic ( + 'TarefaCreate, TarefaResponse, TarefaUpdate' + ).
-  + 'main.py' + : Centraliza a aplicacao FastAPI com as 5 operacoes do CRUD ( + 'POST, GET, GET/ID, PUT/ID, DELETE/ID' + ).

## Como Executar
1.   + 'docker-compose up -d' +  para o banco
2. Ativar a venv e rodar  + 'pip install -r requirements.txt' + 
3. Rodar  + 'uvicorn main:app --reload' + 
4. Acessar http://127.0.0.1:8000/docs
