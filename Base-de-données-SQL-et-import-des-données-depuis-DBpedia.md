## Base de données SQL

Pour ce projet, nous avons élaboré une base de données qui centralise toutes les informations nécessaires pour répondre à nos diverses interrogations.

Cette base de données a été développée avec l’aide du logiciel SQLite Studio. Elle respecte le modèle conceptuel que nous avons présenté plus tôt. : 

* [Commentaire du modèle conceptuel](https://github.com/mroylem/archivist/wiki/Commentaire-du-mod%C3%A8le-conceptuel)
* [Modèle logique ou relationnel](https://github.com/mroylem/archivist/wiki/Mod%C3%A8le-logique-ou-relationnel)

Pour ce projet, nous avons créé deux bases de données différentes. Vous trouverez une explication ci-dessous.

### 1ère Base de données SQL

La première est réalisée manuellement, et fait office de premier test. 

Elle possède les mêmes tables du modèle conceptuel ou MCD (voir commentaire du [modèle conceptuel](https://github.com/mroylem/archivist/wiki/Commentaire-du-mod%C3%A8le-conceptuel)) ainsi qu'une dizaine de lignes représentant les informations de 8 archivistes. Deux vues SQL sont aussi présentes pour schématiser les deux requêtes les plus courantes.

***

## Import DBpedia

Dans le but d'importer les données depuis DBpedia dans ma base de données SQLite studio, j'ai procédé à un nettoyage de cette dernière.
Vous trouverez donc deux bases de données dans la partie ''Code'' du Github.

***

### 2ème Base de données SQL - Données importées de DBpedia

La deuxième, donc, possède la même construction que la première, ainsi vous y trouverez les mêmes tables et les mêmes  _accointements_.

Pour réaliser l'import des données depuis DBpedia, j'ai dû dans un premier temps nettoyer les données enregistrées dans la première base de données.

Pour cela, j'ai utilisé un Script dans le logiciel DBearver, voici le script : 

```
PRAGMA foreign_keys = OFF;

-- Suppression des données dans chaque table
DELETE FROM birth ;
DELETE FROM documentary_production ;
DELETE FROM documentary_production_themes ;
DELETE FROM person_documentary_productions ;
DELETE FROM education ;
DELETE FROM employment_period ;
DELETE FROM geographical_place ;
DELETE FROM occupation ;
DELETE FROM organisation ;
DELETE FROM person ;
DELETE FROM person_educations ;
DELETE FROM relationship ;
DELETE FROM theme ;

-- Réinitialisation des auto-incrémentations
DELETE FROM sqlite_sequence WHERE name = 'birth';
DELETE FROM sqlite_sequence WHERE name = 'documentary_production';
DELETE FROM sqlite_sequence WHERE name = 'documentary_production_themes';
DELETE FROM sqlite_sequence WHERE name = 'person_documentary_productions';
DELETE FROM sqlite_sequence WHERE name = 'education';
DELETE FROM sqlite_sequence WHERE name = 'employment_period';
DELETE FROM sqlite_sequence WHERE name = 'geographical_place';
DELETE FROM sqlite_sequence WHERE name = 'occupation';
DELETE FROM sqlite_sequence WHERE name = 'organisation';
DELETE FROM sqlite_sequence WHERE name = 'person';
DELETE FROM sqlite_sequence WHERE name = 'person_educations';
DELETE FROM sqlite_sequence WHERE name = 'relationship';
DELETE FROM sqlite_sequence WHERE name = 'theme';

PRAGMA foreign_keys = ON;
```