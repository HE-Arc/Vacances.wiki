# Maquettes

![Vacances_Maquettes](https://user-images.githubusercontent.com/81592096/220626345-e0f064be-aa07-4db5-abd1-c1c24bce0bbb.png)

Le joueur non-admin peut également visualiser le Pokédex mais ne peut pas faire de modification, de suppression ou de création.

# Gantt

![image](https://user-images.githubusercontent.com/81592096/220620762-1613db8e-672a-43cf-8a31-a2d9cb2d399e.png)

![image](https://user-images.githubusercontent.com/81592096/226902097-ad1ad20f-029c-4161-8a3f-810ad1c41129.png)

# Schéma d'interaction

![image](https://user-images.githubusercontent.com/81592096/220685007-23a2e1b6-b6fe-45a7-bbb7-273ec184006d.png)

# Diagramme de la base de donnée

![Vacances_SchemaBaseDeDonnees](https://user-images.githubusercontent.com/83407013/221421467-8d2383a0-3703-41e0-8ce7-811394134f58.png)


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
  is_admin bool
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

Table Area {
  id int
  name string
  size int
}

Table OwnedPokemon {
  id int
  pokemon int
  player int
  current_area int
  request_area int
  current_happiness int
}


Ref: User.id - Player.user
Ref: Player.id < OwnedPokemon.player
Ref: Pokemon.pokemon_type > PokemonType.id
Ref: Pokemon.id > OwnedPokemon.pokemon
Ref: OwnedPokemon.current_area > Area.id
Ref: OwnedPokemon.request_area > Area.id
```
</details>
