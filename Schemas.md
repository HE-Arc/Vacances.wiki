# Maquettes

![Vacances_Maquettes](https://user-images.githubusercontent.com/81592096/220626345-e0f064be-aa07-4db5-abd1-c1c24bce0bbb.png)

Le joueur non-admin peut également visualiser le Pokédex mais ne peut pas faire de modification, de suppression ou de création.

# Gantt

![image](https://user-images.githubusercontent.com/81592096/220620762-1613db8e-672a-43cf-8a31-a2d9cb2d399e.png)

# Schéma d'interaction

![schema-interaction]() **[A VENIR]**

# Diagramme de la base de donnée

![Vacances_SchemaBaseDeDonnees](https://user-images.githubusercontent.com/81592096/220366537-08171b43-57b8-4277-90d3-045dd7e3ff2a.png)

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
