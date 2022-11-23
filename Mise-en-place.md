Voici comment le squelette de base du projet a été mis en place : 

# Création de l'environnement sur Docker

1. Installation des prérequis ([Docker](https://docs.docker.com/desktop/install/windows-install/), [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/)).

2. En ligne de commande ([GitBash](https://gitforwindows.org/)), création du dossier du projet avec `mkdir todolist` et déplacement dans celui-ci avec `cd todolist`.

3. Configuration des containers Docker (NGINX, PHP et MySQL) avec `touch docker-compose.yml` complété ainsi : 

```
version: '3.8'

services:

  # Serveur NGINX
  nginx:
    container_name: nginx
    image: nginx:stable-alpine
    ports:
      - '8080:80'
    volumes:
      - ./app:/var/www/symfony_docker
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - php
      - database

  # Langage PHP 8
  php:
    container_name: php
    build:
      context: ./php
    ports:
      - '9000:9000'
    volumes:
      - ./app:/var/www/symfony_docker
    depends_on:
      - database

  # Base de données MySQL 8
  database:
    container_name: database
    image: mysql:8.0
    command: --default-authentication-plugin=mysql_native_password
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: symfony_docker
      MYSQL_USER: symfony
      MYSQL_PASSWORD: symfony
    ports:
      - '4306:3306'
    volumes:
      - ./mysql:/var/lib/mysql
```

4. Configuration du container NGINX avec `mkdir nginx` puis `touch nginx/default.conf` complété ainsi : 

```
server {
  listen 80;
  index index.php;
  server_name localhost;
  root /var/www/symfony_docker/public;
  error_log /var/log/nginx/project_error.log;
  access_log /var/log/nginx/project_access.log;

  location / {
    try_files $uri /index.php$is_args$args;
  }

  location ~ ^/index\\.php(/|$) {
    fastcgi_pass php:9000;
    fastcgi_split_path_info ^(.+\\.php)(/.*)$;
    include fastcgi_params;

    fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
    fastcgi_param DOCUMENT_ROOT $realpath_root;

    fastcgi_buffer_size 128k;
    fastcgi_buffers 4 256k;
    fastcgi_busy_buffers_size 256k;

    internal;
  }

  location ~ \\.php$ {
    return 404;
  }
}
```

5. Configuration du container PHP avec `mkdir php` puis `touch php/Dockerfile` complété ainsi : 

```
FROM php:8.0-fpm

RUN apt update \
	&& apt install -y zlib1g-dev g++ git libicu-dev zip libzip-dev zip \
	&& docker-php-ext-install intl opcache pdo pdo_mysql \
	&& pecl install apcu \
	&& docker-php-ext-enable apcu \
	&& docker-php-ext-configure zip \
	&& docker-php-ext-install zip

WORKDIR /var/www/symfony_docker

RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

RUN curl -sS https://get.symfony.com/cli/installer | bash
RUN mv /root/.symfony5/bin/symfony /usr/local/bin/symfony
```

# Création du projet Symfony

1. Création du dossier Symfony avec `mkdir app`.

2. Lancement des containers avec `docker-compose up -d --build`.

3. Entrée dans le container PHP avec `docker-compose exec php bash`.

4. Initialisation d'un nouveau projet Symfony avec `symfony new .`.

5. Dans todolist\app\.env, remplacement de la valeur de `DATABASE_URL` par `mysql://root:secret@database:3306/symfony_docker?serverVersion=8.0`.

6. Installation des dépendances principales avec `composer req --dev maker ormfixtures fakerphp/faker` et `composer req doctrine twig`.

# Création du repository sur GitHub

1. Dans [GitHub](https://github.com/new), création d'un nouveau repository public nommé `todolist-symfony6`.

2. En ligne de commande, toujours dans le container PHP, suppression du repository auto-généré avec `rm -rf ./.git`.

3. Sortie du container avec `exit` et création du nouveau repository (contenant la configuration Docker) avec : 
   - `touch .gitignore` complété simplement de `mysql`
   - `git init`
   - `git config --global user.email "mon@mail.com"`
   - `git config --global user.name "MonPrénom MonNom"`
   - `git add *`
   - `git commit -m"Initial commit"`
   - `git remote add origin https://github.com/cbrichau/todolist`

# Résultat

Un projet Symfony vide est publié sur https://github.com/cbrichau/todolist-symfony6 et accessible localement sur http://localhost:8080/.
