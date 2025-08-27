## Dossier en vue de l'évaluation interne notée - Semestre I

Cette page sert de rappel aux éléments présents dans le document intitulé ["**Dossier en vue de l'évaluation interne notée**"](https://moodle.unine.ch/mod/page/view.php?id=463995), que vous pouvez trouver sur le Moodle du cours Humanité Numérique I : Production et gestion des données.

Notre dossier doit comprendre ces parties :

1. Page d'accueil du wiki Github avec table des matières, renvoyant aux autres pages du dossier

2. Une demi-page de présentation de projet de recherche et du questionnement envisagé

3. Sources numériques avec listes d'objets sur lesquels on va collecter l'information

4. Catalogue des informations pertinentes en vue de la recherche envisagée

5. Modèle conceptuel (MCD) au format drawio accompagné d'une explication détaillée du MCD avec exemples et d’un export au format .png

6. Modèle logique qui indique toutes les tables (classes + relations) à créer dans la base de données

7. Base de données SQLite reproduisant le modèle logique

8. Une dizaine de lignes de données par table produites manuellement pour illustrer la production de données et tester si la structure de la base de données (et donc la conceptualisation adoptée) correspondent aux besoins de la recherche

9. Une ou deux vues SQL qui rendent permanentes et directement accessibles une ou deux requêtes SQL

10. Un fichier CSV exporté de la base de données grâce à une requète SQL, ou à une vue, comprenant éventuellement une visualisation dans un tableur (Excel ou Calc).

Nous pouvons ajouter une seconde partie à notre dossier. Ces éléments sont :

* Une ou plusieurs pages comprenant des requêtes SPARQL et une description de la démarche de collecte de l'information en lien avec les questions de recherche

* L'exportation sous forme de CSV des résultats de ces requêtes et l'importation dans la base de données SQLite sous forme d'une table par fichier ou CSV

* L’adaptation des deux notebooks Jupyter présentés au cours à son propre sujet, ainsi qu’une distribution dans le temps des années de naissance des personnes, et éventuellement de leur nationalité ou métier, etc.


***
## Dossier en vue de l'évaluation interne notée - Semestre II

Cette page sert de rappel aux éléments présents dans le document intitulé ["**Dossier en vue de l'évaluation interne notée**"](https://moodle.unine.ch/mod/page/view.php?id=488555), que vous pouvez trouver sur le Moodle du cours Humanité Numérique II : Introduction à l'analyse des données.

Notre dossier doit comprendre ces parties :

1. Une base de données RDF stockée sur un serveur Allegrograph et un export de la base de données compressé et déposé sur GitHub
un catalogue de questions de recherche et définition des objectifs du projet (cf. [cet exemple](https://github.com/Sciences-historiques-numeriques/astronomers/blob/main/documentation/Problematique-Questionnement.md))

2. Une liste des informations disponibles dans Wikidata ou autres sources (cf. [cet exemple](https://github.com/Sciences-historiques-numeriques/astronomers/blob/main/Wikidata/wdt_persons_properties_20250309.csv))

3. une documentation du code SPARQL utilisé pour récupérer les données de Wikidata (cf. [cet exemple](https://github.com/Sciences-historiques-numeriques/astronomers/blob/main/sparqlbooks/wdt_import_population.sparqlbook.md))

4 à 7. Entre 3 à 5 notebooks Jupyter qui document les analyses effectuées, et notamment au moins:

* > 5. Un notebook concernant une distribution de variable qualitative avec évolution dans le temps (cf. [cet exemple](https://github.com/Sciences-historiques-numeriques/astronomers/blob/main/notebooks_jupyter/wikidata_exploration/wdt_distribution_continents_triplestore.ipynb))

* > 6. Un notebook avec une analyse bivariée de variables qualitatives et test du Chi-2 ou analyse factorielle des correspondances (cf. [cet exemple](https://github.com/Sciences-historiques-numeriques/astronomers/blob/main/notebooks_jupyter/wikidata_exploration/wdt_bivariee_generations_continents_triplestore.ipynb))

* > 7. un notebook avec une analyse de réseaux (cf. [cet exemple](https://github.com/Sciences-historiques-numeriques/astronomers/blob/main/notebooks_jupyter/wikidata_exploration/wdt_organisations_networks.ipynb))

8. Enfin, 3 pages en markdown ou HTML qui contiennent les réponses à trois questionnements et résument la manière de les produire et quelques graphiques qui mettent en évidence des phénomènes ou évolutions (cf. [cet exemple](https://github.com/Sciences-historiques-numeriques/astronomers/blob/main/documentation/results/birth_places_spatiotemporal_distribution.md))