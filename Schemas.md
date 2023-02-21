# Maquettes

![Vacances_Maquettes](https://user-images.githubusercontent.com/81592096/220364633-585cbd65-5ea0-45bc-b29b-90f446a2f58b.png)

# Schéma d'interaction

![schema-interaction]() **[A VENIR]**

# Diagramme de la base de donnée

![Schema DB](https://user-images.githubusercontent.com/83407013/220366173-98e5a2c0-84e8-4edb-8209-1fdf9ffe6964.png)




<details> 
  <summary>Code pour le générer sous dbdiagram.io</summary>
  
```
Table Pokemon {
  id int
  stats_id int
  name string
  obtainable bool
}

Table OwnedPokemon{
  id int
  pokemon_id int
  user_id int
  current_area_id int
  request_area_id int
  current_happiness int
}

Table User {
  id int
  name string
  is_admin bool
  password string
  current_cash int
}

Table Area {
  id int
  name string
  size int
}

Table Stats {
  id int
  name string
  max_hapiness int
  cost int
  cash_factor double  
}

Ref: User.id < OwnedPokemon.user_id
Ref: Pokemon.stats_id > Stats.id
Ref: Pokemon.id > OwnedPokemon.pokemon_id
Ref: OwnedPokemon.current_area_id > Area.id
Ref: OwnedPokemon.request_area_id > Area.id
```
</details>
