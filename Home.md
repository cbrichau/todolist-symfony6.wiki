# Table des matières

- [Installation locale](Installation-locale)

## Initialisation

- [Création de l'environnement Docker](Création-de-l'environnement-Docker)
- [Création du projet Symfony](Création-du-projet-Symfony)
- [Création du repository GitHub](Création-du-repository-GitHub)

## Développement

1. Création des entités à l'aide de `symfony console make:entity`.
2. Création des Fixtures à l'aide de `symfony console make:fixtures` et [fakerphp/faker](https://fakerphp.github.io/).
3. Test Driven Design (TDD):
   - Création de Unit Tests sur les entités à l'aide de `symfony console make:test`, puis implémentation de la [Validation](https://symfony.com/doc/current/validation.html). Nouvelle dépendance : `composer require symfony/validator`.
   - Création d'un premier Application Test et de son endpoint. Nouvelle dépendances : `composer require --dev symfony/browser-kit symfony/http-client`.
   - Création d'une commande pour renouveler les fixtures facilement (en garantissant de générer toujours les mêmes IDs, ce qui permet de les harcoder dans les tests).
   - Création des Application Tests et endpoints restants.