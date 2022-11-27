**Prérequis : disposer de [Docker](https://docs.docker.com/desktop/install/windows-install/) et [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/).**

1. Ouvrir un terminal.

2. Installer le code source avec `git clone https://github.com/cbrichau/todolist-symfony6`.

3. Entrer dans le projet avec `cd todolist-symfony6`.

4. Démarrer les containers avec `docker-compose up -d --build`.

5. Entrer dans le container PHP avec `docker-compose exec php-service bash`.

6. Installer les dépendances du projet avec `composer install`.

7. Créer et remplir la base de données avec `symfony console app:reload-fixtures` et `symfony console app:reload-fixtures --env=test`.

8. Accéder à l'API sur http://localhost:8080/api/docs (login = email@email.com ; mdp = password).

9. Accéder à la base de données sur http://localhost:8081/.