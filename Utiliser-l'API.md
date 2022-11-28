**Prérequis : [Installation locale](Installation-locale).**

Table des matières : 
- [Utilisation sur /api/docs](#utilisation-sur-apidocs)
- [Utilisation par requête HTTP](#utilisation-par-requête-http)
- [Bon à savoir](#bon-à-savoir)

# Utilisation sur /api/docs

- Ouvrir http://localhost:8080/api/docs.

![image](https://user-images.githubusercontent.com/47520641/204281415-3c39dd41-29db-4104-bf45-b10aa269613e.png)

- Cliquer sur l'endpoint à utiliser, remplir les paramètres demandés, et cliquer sur `Execute`.

![image](https://user-images.githubusercontent.com/47520641/204281812-edbc45ca-a319-42d1-a6c1-c293b3ceda02.png)

- Consulter la réponse affichée juste en-dessous du bouton `Execute`.

![image](https://user-images.githubusercontent.com/47520641/204282023-596732eb-c704-4a3a-97ad-85bd31e6f6ce.png)

# Utilisation par requête HTTP

- Ouvrir l'environnement de votre choix. Ici il s'agit d'[Insomnia](https://insomnia.rest/).

- Sélectionner la méthode et l'URL de l'endpoint à utiliser, entrer les headers obligatoires (et optionnellement le payload), et cliquer sur `Send`.

![image](https://user-images.githubusercontent.com/47520641/204283250-f15d0944-e5fe-453e-8f30-f81e3f502ec0.png)

- Consulter la réponse affichée dans l'outil.

![image](https://user-images.githubusercontent.com/47520641/204283339-1239cb1b-0128-4d05-be57-d3cf7475c6c0.png)

# Bon à savoir

Dans un payload, pour faire référence à un élément existant à lier et/ou modifier, il faut utiliser son uri. Exemple : 

![image](https://user-images.githubusercontent.com/47520641/204284795-99e49138-863b-40de-91e5-3d823c9f2d2c.png)
