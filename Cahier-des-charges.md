Membres :
- Mayer Sarah
- Allemann Jonas
- Guyaz Loïc

# Contexte

Le projet s'inscrit dans le cadre du cours `Developpement Web` de la HES au sein de la HE-Arc, pour la formation de bachelor en ingénierie logicielle, en 3e année.

Il consiste à réaliser, par groupe de trois, un projet libre respectant certains critères.
Il doit s'agir d'un projet Web développé avec Django et Laravel.

# But du projet

Le projet choisi consiste à créer un jeu sur navigateur.

Le joueur est le manageur d'une pension Pokémon. Son rôle est de veillé que ses pensionnaires soit satisfait et ainsi obtenir de l'argent pour accueilir de nouveaux pokémons. Pour veillez à se boneur, le joueur devra répondre aux demandes des pokémons, qui souhaiterons être placé dans différents endroits à tout moment de la partie.

Le but en tant que joueur, est de remplire le pokédex disponible.

Le site est accompagnée d'une partie `Administrateur`. C'est dans cette section que de nouveaux pokémons pourront être ajouter au jeu.

# Objectifs principaux

- Système d'administrateur
  - Permet d'effectué le CRUD sur les pokémons existant (qui constitue le pokédex du jeu)
- Système du joueur
  - Les joueurs possèdent un compte
  - La pension du joueur possède des zones fixes
  - Le joueur peut placer des pokémons dans les zones (capacité maximale)
  - Zone neutre (les pokémons son "inertes" (pas de demandes, n'entraine pas de gain de bonheur/argent))
  - Magasin de type "gatcha" (pour acheter de nouveau pokémon aléatoire)
- Système des pokémons dans la pension
  - Niveau de bonheur
  - Quand le bonheur est rempli, le joueur gagne de l'argent. Le bonheur du pokémon redéscend à 0
  - Demande aléatoire pour changer de zone

- Données
  - Utilisateur
    - Nom
    - Mot de passe
    - Est-ce un admin ?
  - Pokémons
    - CRUD possible que par un admin
    - Catégorie (cout d'achat, niveau de bonheur max, etc)
    - Niveau de bonheur actuel (pokémon d'un joueur)
    - Nom
    - Image
  - Pension (terrain de jeu)
    - Appartient à un joueur
    - Les pokémons que le joueur à
    - Zones (nombre max de pokémon simultanés)


# Objectifs secondaires

- Système de "`glisser-déposer`" pour placer les pokémons dans les zones de la pension.
- `Leaderboard` entre les joueurs (qui à le plus d'argent, complété le pokédex, etc.)


# Contraintes

- Utilisation de Django pour le BackEnd
- Utilisation de VueJS pour le FrontEnd
- Déploiement du site web

# Rendu intermédiaire
Les tâches qui seront réalisées pour le rendu intermédiaire sont :
- Mise en place de la DB
- Page des pokémons (partie administrateur) (liste + CRUD)
- Page d'accueil
- Déploiement de l'application sur le serveur dédié