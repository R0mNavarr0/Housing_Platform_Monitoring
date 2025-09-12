FROM ubuntu:20.04

# Installer les dépendances nécessaires
RUN apt-get update && apt-get install -y \
    curl \
    openssl \
    && rm -rf /var/lib/apt/lists/*

# Copier le package téléchargé dans le conteneur
COPY mongodb-bi-linux-*.tgz /tmp/

# Extraire le package
RUN tar -xvzf /tmp/mongodb-bi-linux-*.tgz -C /tmp/ \
    && rm /tmp/mongodb-bi-linux-*.tgz

# Installer les binaires
RUN install -m755 /tmp/mongodb-bi-linux-*/bin/mongo* /usr/local/bin/

# Exposer le port MySQL
EXPOSE 3307

# Commande par défaut
ENTRYPOINT ["mongosqld"]
