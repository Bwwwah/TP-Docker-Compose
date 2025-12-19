# 📚 Explication Détaillée du TP Stack LAMP avec Docker Compose

## 🎯 Objectif du TP

Ce TP vise à créer une **stack LAMP** complète en utilisant **Docker Compose**. Une stack LAMP est un ensemble de technologies permettant de créer des applications web dynamiques.

---

## 🔤 Qu'est-ce qu'une Stack LAMP ?

**LAMP** est l'acronyme de :
- **L**inux : Système d'exploitation
- **A**pache : Serveur web
- **M**ySQL : Base de données
- **P**HP : Langage de programmation côté serveur

Ces 4 composants travaillent ensemble pour héberger et exécuter des sites web dynamiques.

---

## 🐳 Pourquoi Docker et Docker Compose ?

### Docker
**Docker** permet de créer des **conteneurs** : des environnements isolés qui contiennent tout ce dont une application a besoin pour fonctionner (code, dépendances, configuration).

**Avantages :**
- ✅ Isolation : chaque service tourne dans son propre conteneur
- ✅ Portabilité : fonctionne partout de la même manière
- ✅ Rapidité : démarrage instantané vs machines virtuelles
- ✅ Reproductibilité : même environnement sur tous les ordinateurs

### Docker Compose
**Docker Compose** permet de définir et gérer plusieurs conteneurs en même temps via un seul fichier de configuration (`docker-compose.yml`).

**Avantages :**
- ✅ Configuration centralisée
- ✅ Gestion simplifiée de plusieurs services
- ✅ Définition des dépendances entre services
- ✅ Lancement/arrêt de toute la stack en une commande

---

## 📂 Structure du Projet

```
TP-Docker-Compose/
├── docker-compose.yml          # Orchestration de tous les services
├── php/
│   └── Dockerfile              # Instructions pour construire l'image PHP
├── apache/
│   └── my-vhost.conf           # Configuration du serveur Apache
└── src/
    └── index.php               # Code PHP de test
```

### Pourquoi cette structure ?

- **docker-compose.yml** : Point central qui définit tous les services
- **php/** : Contient le Dockerfile car PHP nécessite une image personnalisée (avec extensions MySQL)
- **apache/** : Configuration personnalisée pour qu'Apache communique avec PHP-FPM
- **src/** : Code source de votre application web

---

## 📄 Explication des Fichiers Créés

### 1. docker-compose.yml

```yaml
version: '3.8'  # Version de la syntaxe Docker Compose

services:       # Liste des services (conteneurs)
```

#### Service Apache
```yaml
apache:
  image: httpd:2.4                    # Image officielle Apache version 2.4
  container_name: apache_container    # Nom personnalisé du conteneur
  ports:
    - "8080:80"                       # Port hôte:Port conteneur
                                      # Accès externe via 8080 → redirigé vers port 80 du conteneur
  volumes:
    - ./src:/var/www/html             # Montage du code source
    - ./apache/my-vhost.conf:/usr/local/apache2/conf/httpd.conf  # Config personnalisée
  depends_on:
    - php                             # Attend que PHP démarre
    - db                              # Attend que MySQL démarre
  networks:
    - lamp_network                    # Réseau partagé entre tous les services
```

**Explications :**
- **image** : On utilise l'image officielle Apache (httpd) depuis Docker Hub
- **ports** : `8080:80` signifie que le port 8080 de votre VM redirige vers le port 80 du conteneur Apache
- **volumes** : Permet de partager des fichiers entre l'hôte et le conteneur (pratique pour modifier le code sans reconstruire l'image)
- **depends_on** : Indique l'ordre de démarrage des conteneurs
- **networks** : Tous les services sur le même réseau peuvent communiquer entre eux par leur nom

#### Service MySQL (db)
```yaml
db:
  image: mysql:8.0                    # Image officielle MySQL 8.0
  container_name: mysql_container
  environment:                        # Variables d'environnement pour configurer MySQL
    MYSQL_ROOT_PASSWORD: rootpassword # Mot de passe du compte root
    MYSQL_DATABASE: company           # Création automatique de la BDD "company"
    MYSQL_USER: user                  # Création d'un utilisateur "user"
    MYSQL_PASSWORD: password          # Mot de passe de cet utilisateur
  volumes:
    - mysql_data:/var/lib/mysql       # Persistance des données (volume nommé)
  networks:
    - lamp_network
```

**Explications :**
- **environment** : Configuration de MySQL via variables d'environnement (pas besoin de se connecter pour la configuration initiale)
- **MYSQL_DATABASE** : Crée automatiquement une base de données au démarrage
- **volumes** : `mysql_data` est un **volume nommé** (géré par Docker) qui persiste les données même si le conteneur est supprimé

#### Service PHP
```yaml
php:
  build:
    context: ./php                    # Dossier contenant le Dockerfile
    dockerfile: Dockerfile            # Nom du Dockerfile
  container_name: php_container
  volumes:
    - ./src:/var/www/html             # Même code source que Apache
  depends_on:
    - db                              # Attend MySQL
  networks:
    - lamp_network
```

**Explications :**
- **build** : Contrairement aux autres services, on **construit** l'image PHP depuis un Dockerfile
- **Pourquoi un Dockerfile ?** Car l'image PHP de base ne contient pas les extensions MySQL (mysqli, pdo_mysql) nécessaires

#### Réseaux et Volumes
```yaml
networks:
  lamp_network:                       # Réseau privé pour tous les conteneurs
    driver: bridge                    # Type de réseau (bridge = réseau interne)

volumes:
  mysql_data:                         # Volume pour persister les données MySQL
```

---

### 2. php/Dockerfile

```dockerfile
FROM php:8.1-fpm                      # Image de base : PHP 8.1 avec PHP-FPM

# Installation des extensions PHP pour MySQL
RUN docker-php-ext-install mysqli pdo pdo_mysql

# Installation d'outils supplémentaires
RUN apt-get update && apt-get install -y \
    git \
    curl \
    zip \
    unzip

WORKDIR /var/www/html                 # Répertoire de travail par défaut

EXPOSE 9000                           # PHP-FPM écoute sur le port 9000

CMD ["php-fpm"]                       # Commande lancée au démarrage du conteneur
```

**Explications :**

#### PHP-FPM (FastCGI Process Manager)
- PHP-FPM est un gestionnaire de processus PHP optimisé pour les serveurs web
- Il écoute sur le port 9000 et attend des requêtes d'Apache
- Apache fait office de **proxy** : il reçoit les requêtes HTTP et les transfère à PHP-FPM

#### Extensions PHP
- **mysqli** : Extension MySQL améliorée (orientée objet)
- **pdo** : PHP Data Objects (couche d'abstraction pour bases de données)
- **pdo_mysql** : Driver MySQL pour PDO

Sans ces extensions, PHP ne pourrait pas se connecter à MySQL !

---

### 3. apache/my-vhost.conf

Ce fichier configure Apache pour :

#### Charger les modules nécessaires
```apache
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_fcgi_module modules/mod_proxy_fcgi.so
```
Ces modules permettent à Apache de communiquer avec PHP-FPM via le protocole FastCGI.

#### Définir le DocumentRoot
```apache
DocumentRoot "/var/www/html"
<Directory "/var/www/html">
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
    DirectoryIndex index.php index.html
</Directory>
```
- **DocumentRoot** : Racine du site web
- **DirectoryIndex** : Fichier par défaut (index.php puis index.html)
- **AllowOverride All** : Permet l'utilisation de fichiers .htaccess

#### Configuration du proxy PHP
```apache
<FilesMatch \.php$>
    SetHandler "proxy:fcgi://php_container:9000"
</FilesMatch>
```
**C'est la clé du système !**
- Quand Apache reçoit une requête pour un fichier `.php`, il ne l'exécute pas lui-même
- Il transmet la requête au conteneur PHP-FPM (`php_container:9000`)
- PHP-FPM exécute le code PHP et renvoie le résultat à Apache
- Apache renvoie la réponse au client

**Note importante** : `php_container` fonctionne car Docker Compose crée automatiquement un DNS interne qui résout les noms de services.

---

### 4. src/index.php

```php
<?php
echo "<h1>Test de la Stack Docker Compose</h1>";

// Test PHP
echo "<p>✅ PHP fonctionne (Version " . phpversion() . ")</p>";

// Test Connexion MySQL
$servername = "db";              // Nom du service dans docker-compose.yml
$username = "user";              // Utilisateur créé via MYSQL_USER
$password = "password";          // Mot de passe défini via MYSQL_PASSWORD
$dbname = "company";             // Base de données créée via MYSQL_DATABASE

// Création de la connexion
$conn = new mysqli($servername, $username, $password, $dbname);

// Vérification
if ($conn->connect_error) {
    die("<p style='color:red'>❌ Echec de la connexion MySQL : " . $conn->connect_error . "</p>");
}

echo "<p style='color:green'>✅ Succès ! PHP est connecté à MySQL.</p>";
?>
```

**Points importants :**
- `$servername = "db"` : On utilise le **nom du service** défini dans docker-compose.yml, pas une IP !
- Docker Compose résout automatiquement `db` vers l'IP du conteneur MySQL
- Les identifiants correspondent aux variables d'environnement du service MySQL

---

## 🔄 Fonctionnement Global

### Flux d'une requête HTTP

```
1. Navigateur → http://172.16.57.139:8080
                     ↓
2. Hôte (VM) → Port 8080 redirige vers conteneur Apache port 80
                     ↓
3. Apache → Reçoit la requête pour index.php
                     ↓
4. Apache → Détecte l'extension .php
                     ↓
5. Apache → Proxy la requête vers php_container:9000 (PHP-FPM)
                     ↓
6. PHP-FPM → Exécute le code PHP
                     ↓
7. PHP → Se connecte à MySQL via "db:3306"
                     ↓
8. MySQL → Retourne les données à PHP
                     ↓
9. PHP-FPM → Génère le HTML et le renvoie à Apache
                     ↓
10. Apache → Renvoie la réponse au navigateur
```

### Communication entre conteneurs

Tous les conteneurs sont sur le réseau `lamp_network` :
```
apache_container (IP: 172.18.0.2)
    ↕
php_container (IP: 172.18.0.3)
    ↕
mysql_container (IP: 172.18.0.4)
```

Mais on n'a pas besoin de connaître ces IPs ! Docker Compose crée un **DNS interne** :
- `php_container` → résolu automatiquement
- `db` → résolu automatiquement
- `apache_container` → résolu automatiquement

---

## 🔧 Modifications Effectuées (Correction d'Erreur)

### Problème rencontré : "File not found"

**Cause :**
Les volumes n'étaient pas montés au même endroit dans Apache et PHP :
- Apache : `/usr/local/apache2/htdocs` (défaut Apache)
- PHP : `/var/www/html`

Quand Apache demandait à PHP d'exécuter `/usr/local/apache2/htdocs/index.php`, PHP cherchait dans `/var/www/html` et ne trouvait rien !

**Solution :**
Synchroniser les chemins en utilisant `/var/www/html` partout :

1. **docker-compose.yml** : Changé le volume Apache
   ```yaml
   - ./src:/var/www/html  # Au lieu de /usr/local/apache2/htdocs
   ```

2. **my-vhost.conf** : Changé le DocumentRoot
   ```apache
   DocumentRoot "/var/www/html"  # Au lieu de /usr/local/apache2/htdocs
   ```

Maintenant, Apache et PHP voient les fichiers au même endroit !

---

## 🚀 Commandes Docker Compose Essentielles

### Lancer la stack
```bash
docker compose up -d
```
- `up` : Démarre les services
- `-d` : Mode détaché (en arrière-plan)

### Arrêter la stack
```bash
docker compose down
```
Arrête et supprime les conteneurs (les volumes persistent)

### Reconstruire les images
```bash
docker compose up -d --build
```
Utile après modification du Dockerfile

### Voir l'état des conteneurs
```bash
docker compose ps
```

### Voir les logs
```bash
docker compose logs -f          # Tous les services
docker compose logs apache      # Service spécifique
```
- `-f` : Mode suivi (comme tail -f)

### Exécuter une commande dans un conteneur
```bash
docker exec -it apache_container bash
```
- `-it` : Mode interactif avec terminal
- `bash` : Lance un shell

### Supprimer tout (conteneurs + volumes)
```bash
docker compose down -v
```
- `-v` : Supprime aussi les volumes (données MySQL perdues !)

---

## 🔐 Sécurité et Bonnes Pratiques

### ⚠️ Ce qui est fait pour l'apprentissage (ne pas faire en production)

1. **Mots de passe en clair** dans docker-compose.yml
   - **Solution prod** : Utiliser Docker secrets ou variables d'environnement

2. **Port 8080 exposé publiquement**
   - **Solution prod** : Utiliser un reverse proxy (nginx) avec SSL/TLS

3. **Root MySQL accessible**
   - **Solution prod** : Désactiver le compte root à distance

4. **Pas de pare-feu entre conteneurs**
   - **Solution prod** : Network policies et segmentation

### ✅ Bonnes pratiques respectées

1. **Images officielles** : httpd, mysql (maintenues et sécurisées)
2. **Volumes pour persistance** : Les données survivent aux redémarrages
3. **Réseau isolé** : Les conteneurs communiquent dans leur propre réseau
4. **Dépendances définies** : Ordre de démarrage correct

---

## 🐛 Problèmes Courants et Solutions

### Problème : "permission denied" pour Docker
**Solution :** Ajouter l'utilisateur au groupe docker
```bash
sudo usermod -aG docker $USER
newgrp docker
```

### Problème : DNS ne fonctionne pas
**Solution :** Configurer les DNS dans `/etc/docker/daemon.json`
```json
{
  "dns": ["8.8.8.8", "8.8.4.4"]
}
```

### Problème : Port 8080 déjà utilisé
**Solution :** Changer le port dans docker-compose.yml
```yaml
ports:
  - "8081:80"  # Utiliser 8081 au lieu de 8080
```

### Problème : MySQL ne démarre pas
**Solution :** Vérifier les logs
```bash
docker logs mysql_container
```
Souvent dû à des données corrompues → supprimer le volume
```bash
docker compose down -v
docker compose up -d
```

---

## 📊 Schéma Récapitulatif

```
┌─────────────────────────────────────────────────┐
│              Navigateur Web                      │
│         http://172.16.57.139:8080               │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│              VM (Hôte Docker)                    │
│  Port 8080 → Redirige vers apache_container:80  │
└────────────────────┬────────────────────────────┘
                     │
    ┌────────────────┴────────────────┐
    │    Réseau Docker: lamp_network  │
    │                                  │
    │  ┌───────────────────────┐      │
    │  │  apache_container     │      │
    │  │  (httpd:2.4)         │      │
    │  │  Port: 80            │      │
    │  └──────────┬────────────┘      │
    │             │ Proxy PHP         │
    │             ▼                    │
    │  ┌───────────────────────┐      │
    │  │  php_container        │      │
    │  │  (PHP 8.1-FPM)       │      │
    │  │  Port: 9000          │      │
    │  └──────────┬────────────┘      │
    │             │ Connexion MySQL   │
    │             ▼                    │
    │  ┌───────────────────────┐      │
    │  │  mysql_container      │      │
    │  │  (MySQL 8.0)         │      │
    │  │  Port: 3306          │      │
    │  └───────────────────────┘      │
    │                                  │
    └──────────────────────────────────┘

Volumes partagés:
  ./src  →  /var/www/html (Apache + PHP)
  mysql_data  →  /var/lib/mysql (MySQL)
```

---

## 🎓 Concepts Clés à Retenir

### 1. Conteneurisation
Chaque service est isolé dans son propre conteneur avec ses propres dépendances.

### 2. Orchestration
Docker Compose orchestre plusieurs conteneurs et gère leurs interactions.

### 3. Volumes
Permettent de persister les données et de partager des fichiers entre l'hôte et les conteneurs.

### 4. Réseaux Docker
Les conteneurs sur le même réseau peuvent communiquer entre eux par leur nom.

### 5. Images vs Conteneurs
- **Image** : Template immuable (recette)
- **Conteneur** : Instance en cours d'exécution d'une image (plat préparé)

### 6. Build vs Pull
- **Pull** : Télécharge une image depuis Docker Hub (Apache, MySQL)
- **Build** : Construit une image depuis un Dockerfile (PHP personnalisé)

### 7. Dépendances
`depends_on` garantit que les services démarrent dans le bon ordre.

### 8. Variables d'environnement
Permettent de configurer les services sans modifier le code (identifiants MySQL).

---

## 📝 Pour Aller Plus Loin

### Améliorations possibles

1. **Ajouter phpMyAdmin** pour administrer MySQL graphiquement
2. **Configurer SSL/TLS** avec Let's Encrypt
3. **Utiliser nginx** au lieu d'Apache (plus léger)
4. **Ajouter Redis** pour le cache
5. **Implémenter des healthchecks** pour vérifier que les services sont opérationnels
6. **Utiliser multi-stage builds** pour optimiser la taille des images

### Ressources

- Documentation Docker : https://docs.docker.com/
- Documentation Docker Compose : https://docs.docker.com/compose/
- Docker Hub : https://hub.docker.com/
- PHP-FPM : https://www.php.net/manual/fr/install.fpm.php

---

## ✅ Checklist de Compréhension

Vous devriez maintenant être capable de :
- [ ] Expliquer ce qu'est une stack LAMP
- [ ] Comprendre la différence entre Docker et Docker Compose
- [ ] Lire et comprendre un fichier docker-compose.yml
- [ ] Créer un Dockerfile simple
- [ ] Configurer des volumes et des réseaux
- [ ] Comprendre comment Apache et PHP-FPM communiquent
- [ ] Déboguer des problèmes de conteneurs avec les logs
- [ ] Lancer, arrêter et reconstruire une stack complète

---

**Bonne chance pour votre TP ! 🚀**
