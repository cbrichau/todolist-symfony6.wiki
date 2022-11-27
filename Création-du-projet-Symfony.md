1. En ligne de commande, dans le dossier `todolist`, création du dossier Symfony avec `mkdir app`.

2. Lancement des containers avec `docker-compose up -d --build`.

3. Entrée dans le container PHP avec `docker-compose exec php-service bash`.

4. Initialisation d'un nouveau projet Symfony avec `symfony new .`.

5. Ecriture des différentes variables de configuration dans les fichiers `.env`.

6. Installation des dépendances principales avec : 
   - `composer require doctrine twig api`
   - `composer require --dev maker ormfixtures fakerphp/faker symfony/test-pack phpstan/phpstan "squizlabs/php_codesniffer=*"`

7. Création de la base de données test avec `symfony console doctrine:database:create --env=test`.

