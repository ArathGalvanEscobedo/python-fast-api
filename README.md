# Python FastAPI Todo App

API REST de lista de tareas construida con FastAPI y MongoDB.

## Requisitos
- Python 3.10+
- MongoDB

## Instalación

```bash
cd backend
pip install -r requirements.txt
```

## Configuración

Configura la variable de entorno con tu conexión a MongoDB:
```bash
export MONGODB_URL="mongodb://localhost:27017"
```

## Ejecutar

```bash
cd backend
uvicorn main:app --reload
```

## Frontend

```bash
cd frontend
npm install
npm start
```
