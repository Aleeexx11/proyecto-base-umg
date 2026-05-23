# Proyecto Base - FastAPI + Vite + PostgreSQL + Docker

Este proyecto es una aplicación fullstack para un proyecto base desarrollada con FastAPI, React con Vite, PostgreSQL y Docker.

## Tecnologías utilizadas

- Python 3.12
- FastAPI
- Uvicorn
- SQLAlchemy
- Pydantic
- PostgreSQL 17
- React
- Vite
- Docker
- Docker Compose

## Estructura del proyecto

```text
backend/
  app/
    database/
    models/
    routes/
    schemas/
    main.py
  .env
  Dockerfile
  requirements.txt
frontend/
docker-compose.yml
.gitignore
README.md

Requisitos previos
Antes de ejecutar el proyecto, se debe tener instalado:

Docker
Docker Compose
Git

Ejecutar el proyecto con Docker
Desde la raíz del proyecto ejecutar:
docker compose up --build

URLs del proyecto
Frontend:http://localhost:5173
Backend:http://localhost:8000
Documentación Swagger:http://localhost:8000/docs
Documentación ReDoc:http://localhost:8000/redoc

Endpoints principales
GET     /api/v1/personas/
POST    /api/v1/personas/
GET     /api/v1/personas/{persona_id}
PUT     /api/v1/personas/{persona_id}
DELETE  /api/v1/personas/{persona_id}

Detener el proyecto
docker compose down

Detener y eliminar datos de la base de datos
docker compose down -v
Nota: este comando elimina el volumen de PostgreSQL y borra los datos guardados.

Autor
Nombre: Jhonatan Alexander Poz
Curso: Programacion III
Universidad: Universidad Mariano Gálvez de Guatemala 