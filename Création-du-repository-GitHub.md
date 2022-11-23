1. Dans [GitHub](https://github.com/new), création d'un nouveau repository public nommé `todolist-symfony6`.

2. En ligne de commande, dans le container PHP, suppression du repository auto-généré avec `rm -rf ./.git`.

3. Sortie du container avec `exit` et création du nouveau repository (contenant la configuration Docker) avec : 
   - `touch .gitignore` complété simplement de `mysql`
   - `git init`
   - `git config --global user.email "mon@mail.com"`
   - `git config --global user.name "MonPrénom MonNom"`
   - `git add *`
   - `git commit -m"Initial commit"`
   - `git remote add origin https://github.com/cbrichau/todolist`