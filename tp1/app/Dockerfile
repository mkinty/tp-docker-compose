FROM tiangolo/uvicorn-gunicorn-fastapi:python3.9


# Définir le répertoire de travail
WORKDIR /app

# Copier les dépendances d'abord (pour le cache Docker)
COPY requirements.txt /app/

# Installer les dépendances
RUN pip install --no-cache-dir -r requirements.txt

# Copier le reste du code
COPY ./main.py /app/

# Exposer le port
EXPOSE 80

# Commande par défaut (Uvicorn)
#CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "80"]

