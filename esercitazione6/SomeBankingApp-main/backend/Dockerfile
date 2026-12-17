FROM python:3.12-slim

WORKDIR /app

# Installa le dipendenze richieste dal README
RUN pip install --no-cache-dir "fastapi[standard]" sqlalchemy

# Copia il codice del backend (ignora .venv se crei un .dockerignore)
COPY . .

EXPOSE 8000

# Comando di avvio indicato dal README per Docker (0.0.0.0 obbligatorio!)
CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]
