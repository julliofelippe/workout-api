# Workout API

## 🇧🇷 Português

### 📌 Sobre o projeto

A **Workout API** é uma API REST desenvolvida com **FastAPI** para gerenciamento de informações relacionadas a treinos, atletas, categorias e centros de treinamento. O projeto segue boas práticas de desenvolvimento backend, utilizando versionamento de API, documentação automática com OpenAPI (Swagger) e organização modular do código.

Esta API pode ser utilizada como base para sistemas de academias, plataformas de treino ou projetos acadêmicos.

---

### 🚀 Tecnologias utilizadas

- **Python 3.11+**
- **FastAPI**
- **Uvicorn**
- **Pydantic**
- **SQLAlchemy**
- **Alembic**
- **Swagger / OpenAPI 3.1**

---

### 📂 Estrutura do projeto

```
workout-api/
├── alembic/
├── workout_api/
│   ├── routers/
│   ├── schemas/
│   ├── models/
│   ├── database/
│   └── main.py
├── pyproject.toml
└── README.md
```

---

### ⚙️ Pré-requisitos

- Python 3.11 ou superior
- Poetry (recomendado)

---

### ▶️ Como executar o projeto

Clone o repositório:

```bash
git clone https://github.com/julliofelippe/workout-api.git
cd workout-api
```

Instale as dependências:

```bash
poetry install
```

Ative o ambiente virtual:

```bash
poetry shell
```

Execute a aplicação:

```bash
uvicorn workout_api.main:app --reload
```

A API estará disponível em:

```
http://localhost:8000
```

---

### 📖 Documentação da API

A documentação interativa é gerada automaticamente pelo FastAPI:

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

---

### 🔗 Endpoints principais

#### 🏋️ Atletas
- `GET /api/v1/atletas/` – Listar todos os atletas
- `POST /api/v1/atletas/` – Criar um novo atleta
- `GET /api/v1/atletas/{id}` – Buscar atleta por ID
- `PATCH /api/v1/atletas/{id}` – Atualizar atleta
- `DELETE /api/v1/atletas/{id}` – Remover atleta

#### 🏷️ Categorias
- `GET /api/v1/categorias/` – Listar categorias
- `POST /api/v1/categorias/` – Criar categoria
- `GET /api/v1/categorias/{id}` – Buscar categoria por ID

#### 🏢 Centros de Treinamento
- `GET /api/v1/centros_treinamento/` – Listar centros de treinamento
- `POST /api/v1/centros_treinamento/` – Criar centro de treinamento
- `GET /api/v1/centros_treinamento/{id}` – Buscar centro por ID

---

### 🧪 Padrão de commits

Este projeto segue boas práticas de versionamento, como:

- `feat:` nova funcionalidade
- `fix:` correção de bug
- `chore:` tarefas de configuração
- `docs:` alterações na documentação

---

### 📄 Licença

Este projeto está sob a licença MIT.

---

## 🇺🇸 English

### 📌 About the project

**Workout API** is a REST API built with **FastAPI** for managing workouts, athletes, categories, and training centers. The project follows backend best practices, including API versioning, automatic documentation with OpenAPI (Swagger), and modular architecture.

It can be used as a foundation for gym systems, training platforms, or academic projects.

---

### 🚀 Technologies

- **Python 3.11+**
- **FastAPI**
- **Uvicorn**
- **Pydantic**
- **SQLAlchemy**
- **Alembic**
- **Swagger / OpenAPI 3.1**

---

### 📂 Project structure

```
workout-api/
├── alembic/
├── workout_api/
│   ├── routers/
│   ├── schemas/
│   ├── models/
│   ├── database/
│   └── main.py
├── pyproject.toml
└── README.md
```

---

### ⚙️ Requirements

- Python 3.11 or higher
- Poetry (recommended)

---

### ▶️ Running the project

Clone the repository:

```bash
git clone https://github.com/julliofelippe/workout-api.git
cd workout-api
```

Install dependencies:

```bash
poetry install
```

Activate the virtual environment:

```bash
poetry shell
```

Run the application:

```bash
uvicorn workout_api.main:app --reload
```

API will be available at:

```
http://localhost:8000
```

---

### 📖 API Documentation

FastAPI automatically provides interactive documentation:

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

---

### 🔗 Main Endpoints

#### 🏋️ Athletes
- `GET /api/v1/atletas/` – List all athletes
- `POST /api/v1/atletas/` – Create a new athlete
- `GET /api/v1/atletas/{id}` – Get athlete by ID
- `PATCH /api/v1/atletas/{id}` – Update athlete
- `DELETE /api/v1/atletas/{id}` – Delete athlete

#### 🏷️ Categories
- `GET /api/v1/categorias/` – List categories
- `POST /api/v1/categorias/` – Create category
- `GET /api/v1/categorias/{id}` – Get category by ID

#### 🏢 Training Centers
- `GET /api/v1/centros_treinamento/` – List training centers
- `POST /api/v1/centros_treinamento/` – Create training center
- `GET /api/v1/centros_treinamento/{id}` – Get training center by ID

---

### 🧪 Commit convention

This project follows conventional commit standards:

- `feat:` new feature
- `fix:` bug fix
- `chore:` maintenance tasks
- `docs:` documentation changes

---

### 📄 License

This project is licensed under the MIT License.

