1. Installation des prérequis ([Docker](https://docs.docker.com/desktop/install/windows-install/), [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/)).

2. En ligne de commande ([GitBash](https://gitforwindows.org/)), création du dossier du projet avec `mkdir todolist` et déplacement à l'intérieur de celui-ci avec `cd todolist`.

3. Configuration des containers Docker (NGINX, PHP et MySQL) avec `touch docker-compose.yml`, fichier ensuite complété ainsi : 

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
      - ./app:/var/www/symfony_docker:cached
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

  # Gestion de base de données phpMyAdmin
  phpmyadmin:
    container_name: phpmyadmin
    image: phpmyadmin
    ports:
      - 8081:80
    environment:
      PMA_HOST: database
      PMA_PORT: 3306
      PMA_USER: symfony
      PMA_PASSWORD: symfony
    restart: always
```

4. Création du default.conf de NGINX indiqué dans docker-compose.yml avec `mkdir nginx` puis `touch nginx/default.conf`, fichier ensuite complété ainsi : 

```
server {
  listen 80;
  server_name localhost;

  # ----------------
  # Files' location
  # ----------------

  root /var/www/symfony_docker/public;
  index index.php;

  error_log /var/log/nginx/project_error.log;
  access_log /var/log/nginx/project_access.log;

  # ------------
  # URL mapping
  # ------------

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

  # Return 404 for all other php files not matching the front controller
  location ~ \\.php$ {
    return 404;
  }
}
```

5. Création du context de PHP indiqué dans docker-compose.yml avec `mkdir php` puis `touch php/Dockerfile`, fichier ensuite complété ainsi : 

```
FROM php:8.1.0-fpm

RUN apt update \
	&& apt install -y zlib1g-dev g++ git libicu-dev zip libzip-dev zip \
	&& docker-php-ext-install intl opcache pdo pdo_mysql \
	&& pecl install apcu \
	&& docker-php-ext-enable apcu opcache \
	&& docker-php-ext-configure zip \
	&& docker-php-ext-install zip

WORKDIR /var/www/symfony_docker

RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

RUN curl -sS https://get.symfony.com/cli/installer | bash
RUN mv /root/.symfony5/bin/symfony /usr/local/bin/symfony

RUN echo 'max_execution_time = 300' >> /usr/local/etc/php/conf.d/docker-php-maxexectime.ini;
RUN echo 'memory_limit = 256M' >> /usr/local/etc/php/conf.d/docker-php-memlimit.ini;
```