# Table des matières

## Contexte

- [Cahier des charges](https://github.com/cbrichau/todolist-symfony6#cahier-des-charges)
- Tech stack :
   - [Symfony 6](https://symfony.com/doc/6.0/index.html)
   - [API Platform](https://api-platform.com/)
   - [PHPUnit](https://symfony.com/doc/current/testing.html)
   - [PHP_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer)
   - [PHPStan](https://github.com/phpstan/phpstan)
   - [FakerPHP](https://fakerphp.github.io/)

## Développer le projet

- [Installation locale](Installation-locale)
- [Utiliser l'API](Utiliser-l'API)
- Commandes utiles :
   - Créer les containers : `docker-compose up -d --build`
   - Entrer dans le container PHP : `docker-compose exec php-service bash`
   - _Dans le container PHP :_
      - Charger les fixtures : `symfony console app:reload-fixtures` et `symfony console app:reload-fixtures --env=test`
      - Créer un nouvel élément : `symfony console make:ELEMENT` où ELEMENT = `entity`, `migration`, `test`, `command`...
      - Vérifier s'il y a des migrations pending : `symfony console d:m:status` et `symfony console d:m:status --env=test`
      - Exécuter les migrations pending : `symfony console d:m:migrate` et `symfony console d:m:migrate --env=test`
      - Analyser le code : `bash staticAnalysis.sh`
      - Lancer les tests : `php bin/phpunit`

## Archives

Initialisation du projet :
- [Création de l'environnement Docker](Création-de-l'environnement-Docker)
- [Création du projet Symfony](Création-du-projet-Symfony)
- [Création du repository GitHub](Création-du-repository-GitHub)