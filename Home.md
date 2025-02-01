# L'essor de la discipline archivistique dans la francophonie du XIXème au XXème siècle

## Introduction

![Le Service de renseignement de la Confédération (SRC)](https://media.lematin.ch/4/image/2023/11/10/aaacd796-3d78-4c3a-83d5-7396cdd21d5c.jpeg?auto=format%2Ccompress%2Cenhance&fit=max&w=1200&h=1200&rect=0%2C0%2C640%2C427&fp-x=0.5&fp-y=0.5011709601873536&s=7d778a3066a574137764f7089b9549c4)
> [!NOTE]
> Photographie du Service de renseignement de la Confédération (SRC).

Ce projet vise à tracer un portrait de l’évolution de la discipline archivistique durant le XIXème et le XXème siècle dans la francophonie. Principalement en Suisse, en Belgique, en Canada (Québec) et en France.

## Méthodologie

Vous trouverez les points importants que nous avons suivis pour la réalisation de ce projet ci-dessous : 

* Création d'un wiki sur GitHub avec une table des matières renvoyant aux différentes pages du projet.
* Identification des sources numériques et catalogage des informations
* Présentation de notre projet de recherche et élaboration des questions de recherche.
* Conception d'un Modèle conceptuel (MCD) au format draw.io avec une explication détaillée, des exemples et un export en .png.
* Conception d'un Modèle logique des données listant toutes les tables (classes et relations) avant la création de notre base de donnée.
* Création d’une base de données relationnelle avec SQLite.
* Créer manuellement deux Vues SQL afin de tester notre base de donnée.
* Extraction des données via des requêtes SPARQL sur DBpedia.
* Import des données avec SQLite et DBeaver

Vous pouvez retrouver la page explicative des consignes reçues pour la réalisation de notre dossier [ici](https://github.com/mroylem/archivist/wiki/Objectifs-du-cours)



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

### Récupération et analyse de données existantes

* [DBpedia_explorer](https://github.com/mroylem/archivist/wiki/DBpedia_explorer)
* [Base de donnée SQL et Import des données DBpedia](https://github.com/mroylem/archivist/wiki/Base-de-donn%C3%A9es-SQL-et-import-des-donn%C3%A9es-depuis-DBpedia)