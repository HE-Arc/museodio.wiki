
## Diagrammes

### Maquette

La maquette de la page principale: 
![Maquette_Museodio](https://user-images.githubusercontent.com/55545596/66130040-57893680-e5f1-11e9-97ff-7895c6753fe5.JPG)

Les notes audio sont représentées ici par des triangles.
### Schéma de la base de données

Au début du projet, nous avons réfléchi et fait un schéma représentant la base de données à priori du projet. Bien sur, cette base de données va très certainement être modifié. 

![MuseodioDB](https://user-images.githubusercontent.com/55545596/66131379-9fa95880-e5f3-11e9-973a-0c86f5a3398a.JPG)

Notre relation N-N sera la relation d'amitié entre des utilisateurs. Un utilisateur peut être ami avec plusieurs utilisateurs qui lui-même peut avoir plusieurs amis. Il y aura donc une table "amis" reliant les id de deux utilisateurs.