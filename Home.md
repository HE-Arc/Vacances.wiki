**Vacances ?**

# Comité de pilotage

Membres du groupe :
- Mayer Sarah
- Allemann Jonas
- Guyaz Loïc

Superviseurs :
- Wohlfahrt Alexander
- Grunenwald David

# Liens importants
- Description du projet : https://github.com/HE-Arc/slides-devweb/wiki/Projets-2022-2023
<html>
<body>
<!--StartFragment-->

team | ssh port | ssh user | url | api_url
-- | -- | -- | -- | --
vacances | 30343 | django | https://vacances.k8s.ing.he-arc.ch | https://api-vacances.k8s.ing.he-arc.ch

<!--EndFragment-->
</body>
</html>

# Contenu du wiki

- [Cahier des charges](./Cahier-des-charges)
- [Schémas](./Schemas)

# Présentation

[Présentation.pptx]() **[A VENIR]**

[Présentation.mp4]() **[A VENIR]**

# Logiciels et versions

## Serveur

| Nom | Version (local) | Version (VM) |
|---|-----|---|
| NGINX | - | 1.18.0 |
|Image Docker| - | Ubuntu 22.04.1 LTS |
|Gunicorn|-|20.1.0|
|Python|3.11.1|3.10.6|
|pip|22.3.1|22.0.2|
|Node.js|18.13.0|18.13.0|
|NPM|8.19.3|8.15|

## Logiciels pour la documentation
| Nom | Version | Utilité |
|---|-----|---|
| [dbdiagram.io](http://dbdiagram.io/)| Outil en ligne | Pour le diagramme de la BdD |
| [Draw.io](https://app.diagrams.net/) | 20.6.2 | Pour les maquettes, schémas |
| Excel | Office 365 | Pour le schéma d'interaction |

## Logiciels pour le développement

| Nom | Version | Utilité |
|---|-----|---|
| VS Code | 1.75.1 | IDE pour le développement
| Git | 2.38.0 | Pour le gestionnaire de version, couplé avec GitLab |
| Django Framework | 4.1.5 | Framework utilisé pour le projet (BackEnd)
| VueJS | 3.2.45 | Framework utilisé pour le projet (FrontEnd)


### Bibliothèques ajoutées
Aucune spécifique en dehors des dépendances automatiques lors de la création d'un projet **Django**

# Commandes utiles

## Getting started

§§§ TODO c'est encore les données Laravel §§§

- Après avoir clone le projet : 
  - `composer install` (installation des dépendances)
  - Faire une copie du fichier `.env.exemple` vers `.env` (à la racine du projet), puis changer : 
    - `DB_DATABASE=GiraffePalladium` (ou tout autre nom de BDD)
    - `DB_USERNAME=root`
  - `php artisan key:generate` (génération de la clé d'application)
  - `php artisan migrate` (créé la structure de la BDD)
  - `php artisan db:seed` (envoie des données tests sur la BDD)

# Sources
- Déploiement du site sur le Docker : [Projet Vapeur](https://github.com/HE-Arc/Vapeur/wiki/Manuel-du-developpeur)team

ssh port

ssh user

url

api_url

vacances

30343

django

https://vacances.k8s.ing.he-arc.ch/

https://api-vacances.k8s.ing.he-arc.ch/