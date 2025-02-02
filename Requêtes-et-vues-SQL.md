Cette page contient les requêtes des vues SQL les plus utilisées dans notre projet. 

***

##  Première requête SLQ - Emploi

### Description de la requête

Cette vue SQL regroupe la période (_employment perdiod_) et le type d'emploi (_occupation_) de chacune de nos personnes (_person_). 

Nous souhaitons mettre en évidence la temporalité de chacun des emplois de nos archivistes.

### Code pour la vue "_person_employment_occupation_"

```
SELECT 
    p.pk_person AS person_id,
    p.name AS person_name,
    p.gender AS person_gender,
    p.death_date AS person_death_date,
    p.nationality AS person_nationality,
    e.year_of_taking_office,
    e.year_of_ending_term,
    o.name AS occupation_name,
    o.type AS occupation_type,
    o.definition AS occupation_definition,
    org.name AS organisation_name,
    org.definition AS organisation_definition
FROM 
    person p
LEFT JOIN 
    employment_period e ON p.pk_person = e.fk_person
LEFT JOIN 
    occupation o ON e.fk_occupation = o.pk_occupation
LEFT JOIN
    organisation org ON e.fk_organisation = org.pk_organisation
```
Vous trouverez le document csv pour cette requête ici : Sql_view_person_eployment_occupation.csv

***
## Deuxième requête SQL - Naissance

### Description de la requête

La création d'une deuxième vue SQl, plus simple, permet de lister nos archivistes (_person_) avec leur date de naissance (_birth_).

### Code pour la vue "_persons_birth_"

```
SELECT p.name,gender,death_date,nationality,b.date_of_birth, gp.name
FROM person p
LEFT JOIN birth b ON p.pk_person = b.fk_person
LEFT JOIN geographical_place gp ON b.fk_geographical_place = gp.pk_geographical_place
```
