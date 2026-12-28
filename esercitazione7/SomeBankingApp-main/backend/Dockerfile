FROM python:3.12-slim

# Serve git per clonare il repo
RUN apt-get update && apt-get install -y git

RUN git clone https://github.com/mrlinux12a/SSS2026.git /repo

WORKDIR /repo/esercitazione6/SomeBankingApp-main/backend

# Installa le dipendenze richieste dal README
RUN pip install --no-cache-dir "fastapi[standard]" sqlalchemy

EXPOSE 8000

CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]
