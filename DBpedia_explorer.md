## Le point de départ: Wikpedia

***

### Liste des archivistes par pays

* Suisse
>*  [Archiviste suisse](https://fr.wikipedia.org/wiki/Cat%C3%A9gorie:Archiviste_suisse)

* France
>* [Archiviste français](https://fr.wikipedia.org/wiki/Cat%C3%A9gorie:Archiviste_fran%C3%A7ais)

* Belgique
>* [Archiviste belge](https://fr.wikipedia.org/wiki/Cat%C3%A9gorie:Archiviste_belge)

* Canada
>* [Archiviste canadien](https://fr.wikipedia.org/wiki/Cat%C3%A9gorie:Archiviste_canadien)

* Autre
>* [Notice de la catégorie "Archiviste"](https://fr.wikipedia.org/wiki/Cat%C3%A9gorie:Archiviste)

*  Listes des archivistes spécialisés

>* [Archiviste paléographe](https://fr.wikipedia.org/wiki/Cat%C3%A9gorie:Archiviste_pal%C3%A9ographe)

## Requêtes d'exploration

***

Test 1 : Listing

`PREFIX dbr: <http://dbpedia.org/resource/>`
`PREFIX dbp: <http://dbpedia.org/property/>`
`PREFIX dbo: <http://dbpedia.org/ontology/>`
`PREFIX dbc: <http://fr.dbpedia.org/resource/Catégorie:>`

`SELECT DISTINCT ?person ?birthYear ?birthDate `
`WHERE`
`{`
`{?person dbo:wikiPageWikiLink dbc:Archiviste_suisse}`
`UNION`
`{?person dbo:wikiPageWikiLink dbc:Archiviste_francais}`
`UNION`
`{?person dbo:wikiPageWikiLink dbc:Archiviste_belge}`
`UNION`
`{?person dbo:wikiPageWikiLink dbc:Archiviste_canadien}`
`UNION`
`{?person dbo:wikiPageWikiLink dbc:Archiviste_paléographe}`

`OPTIONAL `
`{ `
               `?person dbo:birthDate | dbo:birthYear ?birthDate .`
               `}`
`BIND(xsd:integer(SUBSTR(STR(?birthDate), 1, 4)) AS ?birthYear)`
`}`
`ORDER BY ?birthYear`

