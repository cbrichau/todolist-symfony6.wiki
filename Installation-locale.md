Prérequis : disposer de [Docker](https://docs.docker.com/desktop/install/windows-install/) et [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/).

1. Ouvrir un terminal.

2. Installer le code source avec `git clone https://github.com/cbrichau/todolist-symfony6`.

3. Entrer dans le projet avec `cd todolist-symfony6`.

4. Démarrer les containers avec `docker-compose up -d --build`.

5. Entrer dans le container PHP avec `docker-compose exec php-service bash`.

6. Installer les dépendances du projet avec `composer install`.

7. Exécuter les migrations avec `symfony console d:m:migrate` et `symfony console d:m:migrate --env=test`.

8. Générer les fixtures avec `symfony console app:reload-fixtures dev` et `symfony console app:reload-fixtures test`.

9. Ouvrir l'API sur http://localhost:8080/api/docs.