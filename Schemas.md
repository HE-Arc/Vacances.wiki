# Maquettes

![Vacances_Maquettes](https://user-images.githubusercontent.com/81592096/220626345-e0f064be-aa07-4db5-abd1-c1c24bce0bbb.png)

Le joueur non-admin peut également visualiser le Pokédex mais ne peut pas faire de modification, de suppression ou de création.

# Gantt

![image](https://user-images.githubusercontent.com/81592096/220620762-1613db8e-672a-43cf-8a31-a2d9cb2d399e.png)

![image](https://user-images.githubusercontent.com/81592096/226902097-ad1ad20f-029c-4161-8a3f-810ad1c41129.png)

# Schéma d'interaction

## Backend

![Backtend](https://user-images.githubusercontent.com/83407013/235656975-2701a9e7-cf51-432b-b984-510538ae10d2.png)

## Frontend

![Frontend](https://user-images.githubusercontent.com/83407013/235657083-36b2e23a-5567-4779-bc79-436f9e44f392.png)

# Diagramme de la base de donnée

![Vacances_SchemaBaseDeDonnees](https://user-images.githubusercontent.com/83407013/235657654-407a9cea-6358-4f59-affa-77699d649d36.png)


<details> 
  <summary>Code pour le générer sous dbdiagram.io</summary>
  
```
Table User {
  id int
  name string
  password string
}

Table Player {
  id int
  user int
  username varchar
  is_manager bool
  money int
}

Table PokemonType {
  id int
  name string
  max_hapiness int
  cost int
  cash_factor double  
}

Table Pokemon {
  id int
  pokemon_type int
  name string
  obtainable bool
}


Table OwnedPokemon {
  id int
  pokemon int
  player int
  current_happiness int
}


Ref: User.id - Player.user
Ref: Player.id < OwnedPokemon.player
Ref: Pokemon.pokemon_type > PokemonType.id
Ref: Pokemon.id > OwnedPokemon.pokemon
```
</details>
