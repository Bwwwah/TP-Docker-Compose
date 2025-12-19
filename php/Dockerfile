# Image de base PHP avec Apache
FROM php:8.1-fpm

# Installation des extensions PHP nécessaires pour MySQL
RUN docker-php-ext-install mysqli pdo pdo_mysql

# Installation d'outils supplémentaires
RUN apt-get update && apt-get install -y \
    git \
    curl \
    zip \
    unzip

# Définir le répertoire de travail
WORKDIR /var/www/html

# Exposer le port 9000 pour PHP-FPM
EXPOSE 9000

# Commande par défaut
CMD ["php-fpm"]
