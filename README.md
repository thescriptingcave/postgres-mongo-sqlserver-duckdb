# Multi-Database Development Setup

This repository contains a **local development environment** using Docker containers for **Postgres, SQL Server, MongoDB**, and **DuckDB in Python**, with **VS Code** and **Jupyter Notebook** for development and analytics.

---

## 1️⃣ Prerequisites

- **macOS 13+** (Apple Silicon M1/M3 tested)  
- **Homebrew**: [https://brew.sh](https://brew.sh)  
- **Python 3.10+**  
- **VS Code** with extensions:  
  - Python  
  - Jupyter  
  - SQLTools (optional)  
  - MongoDB for VS Code (optional)

---

## 2️⃣ Docker Setup

### 2.1 docker-compose.yml

```yaml
version: '3.9'

services:

  postgres:
    image: postgres:16-alpine
    container_name: lab-postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: labdb
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

  mongodb:
    image: mongo:7.0.3
    container_name: lab-mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db
    restart: unless-stopped

  sqlserver:
    image: mcr.microsoft.com/azure-sql-edge:latest
    container_name: lab-sqlserver
    environment:
      ACCEPT_EULA: "Y"
      SA_PASSWORD: "StrongPassword!123"
    ports:
      - "1433:1433"
    volumes:
      - sqlserver_data:/var/opt/mssql
    restart: unless-stopped

volumes:
  postgres_data:
  mongo_data:
  sqlserver_data:

2.2 Start Container
docker compose up -d

Python/Jupyter Enviornment
uv init
uv venv
source .venv/bin/activate  # macOS/Linux


3.1  Install requirements
uv add jupyter pandas psycopg2-binary pymongo pyodbc duckdb sqlalchemy ipykernel

3.2 Addd the kernel to jupyter
python -m ipykernel install --user --name=dev-stack --display-name "Python (Dev Stack)"

4. Sql Server Setup on MacOS(Apple Silicon)
1. Install unixODBC and SQL Server ODBC Driver
brew install unixodbc
brew tap microsoft/mssql-release https://github.com/Microsoft/homebrew-mssql-release
brew update
brew install msodbcsql18

2. Reinstall pyodbc in your .venv to link to unixODBC:
source .venv/bin/activate
pip uninstall pyodbc
pip install --no-binary :all: pyodbc

5️⃣ VS Code Setup

Open VS Code

Install extensions: Python, Jupyter

Open your notebook

Select kernel: Python (Dev Stack)

Run cells interactively

6️⃣ MongoDB Setup

Connect MongoDB Compass to: mongodb://localhost:27017

Default databases: admin, local, config

Custom database for testing: labdb

7️⃣ Python Connection Notes

Add TrustServerCertificate=yes in pyodbc connection string for SQL Server:

sql_conn = pyodbc.connect(
    "DRIVER={ODBC Driver 18 for SQL Server};"
    "SERVER=localhost,1433;"
    "DATABASE=labdb;"
    "UID=sa;"
    "PWD=StrongPassword!123;"
    "TrustServerCertificate=yes;"
)


DuckDB runs in-memory in Python, no container required

All Python code interacts with Docker databases via host ports

MongoDB Compass expects strict JSON for inserts, no ISODate()

8️⃣ Tips

Make sure Docker containers are running: docker ps

VS Code kernel must match .venv where packages are installed

MongoDB Compass can be used to inspect data after Python inserts

This setup is fully compatible with end-to-end pipelines: Postgres + SQL Server → DuckDB → Pandas → MongoDB