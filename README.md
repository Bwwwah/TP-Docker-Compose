# Stack LAMP avec Docker Compose

Ce projet met en place une stack LAMP (Linux, Apache, MySQL, PHP) complète à l'aide de Docker Compose.

## 📁 Structure du projet

```
stack_lamp/
├── docker-compose.yml
├── php/
│   └── Dockerfile
├── apache/
│   └── my-vhost.conf
└── src/
    └── index.php
```

## 🚀 Services

### Apache
- **Image**: httpd:2.4 (officielle)
- **Container**: apache_container
- **Port**: 8080:80
- **Volumes**: 
  - Code source monté dans `/usr/local/apache2/htdocs`
  - Configuration VHost personnalisée
- **Dépendances**: php, mysql

### MySQL
- **Image**: mysql:8.0 (officielle)
- **Container**: mysql_container
- **Variables d'environnement**:
  - MYSQL_ROOT_PASSWORD: rootpassword
  - MYSQL_DATABASE: lamp_db
  - MYSQL_USER: lamp_user
  - MYSQL_PASSWORD: lamp_password
- **Volumes**: Persistance des données avec volume nommé

### PHP
- **Build**: Utilise le Dockerfile personnalisé dans `./php/`
- **Container**: php_container
- **Volumes**: Code source monté dans `/var/www/html`
- **Dépendances**: mysql
- **Extensions**: mysqli, pdo, pdo_mysql

## 📝 Commandes

### Lancer la stack
```bash
docker-compose up -d
```

### Voir les logs
```bash
docker-compose logs -f
```

### Arrêter la stack
```bash
docker-compose down
```

### Arrêter et supprimer les volumes
```bash
docker-compose down -v
```

### Reconstruire les images
```bash
docker-compose up -d --build
```

## 🌐 Accès

Une fois les conteneurs lancés, accédez à l'application via:
```
http://localhost:8080
```

## ✅ Test

La page d'accueil affiche:
- La version de PHP
- Les extensions PHP chargées
- Le statut de connexion à MySQL
- La version de MySQL

## 🔧 Configuration

### Modifier les identifiants MySQL
Éditez les variables d'environnement dans `docker-compose.yml` et mettez à jour les paramètres de connexion dans `src/index.php`.

### Personnaliser Apache
Modifiez le fichier `apache/my-vhost.conf` selon vos besoins.

### Ajouter des extensions PHP
Modifiez le `php/Dockerfile` et ajoutez les extensions nécessaires avec `docker-php-ext-install`.
