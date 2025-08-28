# L'essor de la discipline archivistique du XIXème au XXème siècle

## Introduction

![Le Service de renseignement de la Confédération (SRC)](https://media.lematin.ch/4/image/2023/11/10/aaacd796-3d78-4c3a-83d5-7396cdd21d5c.jpeg?auto=format%2Ccompress%2Cenhance&fit=max&w=1200&h=1200&rect=0%2C0%2C640%2C427&fp-x=0.5&fp-y=0.5011709601873536&s=7d778a3066a574137764f7089b9549c4)
> [!NOTE]
> Photographie des archives du Service de renseignement de la Confédération (SRC).

Ce travail est réalisé dans le cadre du cours Humanité Numérique I : Production et gestion des données et Humanité Numérique II : Introduction à l'analyse des données à l'Université de Neuchâtel. Il a été effectué dans le cadre du Master en _Patrimoine régional et Humanité numérique_ ([informations ici](https://www.unine.ch/formation/patrimoine-regional-et-humanites-numeriques) ).

Ce cours à pour objectif d'introduire les étudiants aux méthodes et outils numériques appliqués aux sciences humaines et plus particulièrement les sciences historiques. Ainsi, les étudiants sont amenées à développer des compétences dans la gestion de donnée, mais également dans l'extraction de data dans un environnement du web sémantique (tel que DBpedia, Wikidata) le tout appliqué dans un cas pratique d'étude historique.

Ainsi, pour notre projet, nous allons explorer l’évolution de la discipline archivistique aux XIXᵉ et XXᵉ siècles.

## Méthodologie

Vous trouverez les points importants suivis pour la réalisation de ce projet ci-dessous : 

* Création d'un wiki sur GitHub avec une table des matières renvoyant aux différentes pages du projet.
* Identification des sources numériques et catalogage des informations
* Présentation de notre projet de recherche et élaboration des questions de recherche.
* Conception d'un Modèle conceptuel (MCD) au format draw.io avec une explication détaillée, des exemples et un export en .png.
* Conception d'un Modèle logique des données listant toutes les tables (classes et relations) avant la création de notre base de donnée.
* Création d’une base de données relationnelle avec SQLite.
* Créer manuellement deux Vues SQL afin de tester notre base de donnée.
* Extraction des données via des requêtes SPARQL sur DBpedia.
* Import des données avec SQLite et DBeaver.
* Création d'une base de donnée RDF sur le serveur Allegrograph.
* Import des données de Wikidata sur le serveur Allegrograph.
* Export de sa base de donnée sur un dépôt GitHub.
* Création d'une liste des informations disponible sur Wikidata
* Création d'une documentation du code SPARQL utilisé pour récupéré les données sur Wikidata
* Application et adaptation de 3 à 5 notebook Jupyter qui documente les analyses effectuées, avec au moins : 
* > Un notebook concernant la distribution de variable qualitative avec évolution dans le temps
* > Un notebook avec une analyse bivariée de variable qualitatives et test du Chi-2
* >  Un notebook avec une analyse de réseau


Vous pouvez retrouver la page explicative des consignes reçues pour la réalisation de notre dossier lors du premier semestre [ici](https://github.com/mroylem/archivist/wiki/Objectifs-du-cours) et pour le second semestre [ici](https://github.com/mroylem/archivist/wiki/Objectifs-du-cours#dossier-en-vue-de-l%C3%A9valuation-interne-not%C3%A9e---semestre-ii)

## Système d'information

***

Table des matières

### Phase d'exploratoire

* [Problématique et questionnement](https://github.com/mroylem/archivist/wiki/Probl%C3%A9matique-et-questionnement)
* [Listes des archivistes](https://github.com/mroylem/archivist/wiki/Liste-d'archiviste)
* [Catalogue des informations](https://github.com/mroylem/archivist/wiki/Catalogue-des-informations)

### Base de donnée

* [Modèle logique ou relationnel](https://github.com/mroylem/archivist/wiki/Mod%C3%A8le-logique-ou-relationnel)
* [Commentaire du modèle conceptuel](https://github.com/mroylem/archivist/wiki/Commentaire-du-mod%C3%A8le-conceptuel)
* [Requêtes et vues SQL](https://github.com/mroylem/archivist/wiki/Requ%C3%AAtes-et-vues-SQL)

### Récupération et analyse de données existantes

* [DBpedia_explorer](https://github.com/mroylem/archivist/wiki/DBpedia_explorer)
* [Base de donnée SQL et Import des données DBpedia](https://github.com/mroylem/archivist/wiki/Base-de-donn%C3%A9es-SQL-et-import-des-donn%C3%A9es-depuis-DBpedia)
* [Visualisation des données de DBpedia](https://github.com/mroylem/archivist/wiki/Visualisation-des-donn%C3%A9es-de-DBpedia)

### Base de données RDF et information Wikidata
* [Export de la base de données compressé ](https://github.com/mroylem/archivist/wiki/Export-de-la-base-de-donn%C3%A9es-compress%C3%A9)
* [Liste des informations disponibles sur Wikidata ](https://github.com/mroylem/archivist/wiki/Liste-des-informations-disponisbles-sur-Wikidata)
* [Importation des données Wikidata - SPARQL](https://github.com/mroylem/archivist/wiki/Importation-des-donn%C3%A9es-Wikidata-%E2%80%90-SPARQL)

### Notebooks Jupyter
* [Distribution des naissances](https://github.com/mroylem/archivist/blob/main/sparqlnotebook/wdt_distribution_naissances_triplestore.ipynb)
* [Distribution de variable qualitative avec évolution dans le temps](https://github.com/mroylem/archivist/blob/main/sparqlnotebook/wdt_distribution_continents_triplestore.ipynb)
* [Analyse bivariée de variables qualitatives et test du Chi-2](https://github.com/mroylem/archivist/blob/main/sparqlnotebook/wdt_bivariee_generations_continents_triplestore.ipynb)
* [Analyse de réseaux](https://github.com/mroylem/archivist/blob/main/sparqlnotebook/wdt_organisations_networks.ipynb)

### Résultats observés et analysés
* [https://github.com/mroylem/archivist/blob/main/La%20r%C3%A9partition%20de%20la%20population%20d'archivistes%20au%20XX%C3%A8me%20si%C3%A8cle.md](https://github.com/mroylem/archivist/blob/main/La%20r%C3%A9partition%20de%20la%20population%20d'archivistes%20au%20XX%C3%A8me%20si%C3%A8cle.md)
*[La répartition du genre des archivistes entre le début et le milieu du XXème siècle](https://github.com/mroylem/archivist/blob/main/La%20r%C3%A9partition%20du%20genre%20des%20archivistes%20entre%20le%20d%C3%A9but%20et%20le%20milieu%20du%20XX%C3%A8me%20si%C3%A8cle.md)
*[Exploration des fonctions et professions de la population d'archvisite
](https://github.com/mroylem/archivist/blob/main/Exploration%20des%20fonctions%20et%20professions%20de%20notre%20population.md)
