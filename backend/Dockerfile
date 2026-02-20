# Brug en officiel Python-image som base
FROM python:3.12-slim

# Sæt arbejdsmappen i containeren
WORKDIR /app

# Installer systemafhængigheder til PostgreSQL og andre pakker
RUN apt-get update && apt-get install -y \
    libpq-dev \
    gcc \
    --no-install-recommends && \
    rm -rf /var/lib/apt/lists/*

# Kopier requirements.txt og installer Python-afhængigheder
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Kopier hele backend-koden
COPY . .

# Eksponer port 8000
EXPOSE 8000

# Standard kommando til at køre serveren
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
