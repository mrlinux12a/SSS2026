FROM python:3.12-slim

# Serve git per clonare il repo
RUN apt-get update && apt-get install -y git

# Branch develop, quello con keycloak
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git /repo

WORKDIR /repo/backend

# Dentro la rete docker keycloak si raggiunge con il nome del servizio, non con localhost
RUN sed -i 's|PyJWKClient(f"{issuer}/|PyJWKClient("http://keycloak:8080/realms/banking/|' auth.py

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 8000

CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]
