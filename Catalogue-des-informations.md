## Objets (avec leurs propriétés)
### Personne
* nom
* date de naissance
* date de mort
* lieu de naissance
* genre
* nationalité

### Relation entre personne
* Nature
* Personne 1 (fk)
* Personne 2 (fk)

### Formation
* nom
* type
* lieu géographique (fk)

### Prise de fonction
* fonction
* type
* année de prise de fonction
* année de fin de fonction

### Lieu
* nom
* type
* coordonnées géographiques

### Publication
* fonds ou articles publiés
* référence bibliographique
* thème ou domaine 
* année de publication
* lieu de publication

## Relations entre objets

N.B. Il n'y a ici que quelques exemples, généralement le domaine des relations est le plus riche et important

* personne est née dans lieu
* relation lie une personne à une autre
* personne a une ou plusieurs prise de fonction
* une prise de fonction a un lieu
* formation a un lieu
* publication a pour auteur personne
* publication a un lieu