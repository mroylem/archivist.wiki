Ce document contient le commentaire, avec exemples, du modèle conceptuel.

## Person

Tout être humain.

### Propriétés

Nom standard, le genre, la date de mort, le nom de jeune fille si existant, la nationalité. Il s'agit d'une classe objet (persistent item).

***

## Birth

La naissance d'une personne.

### Propriétés

Date de naissance. Il s'agit d'une classe temporalité (temporal entity).

La naissance 

***

## Relantionship

Le type de relation entre deux personnes.

### Propriétés

Nature de la relation, définition. Il s'agit d'une classe objet (persistent item).

### Relations

Cela définit le type de relation que peuvent avoir deux personnes. Une relation est constituée de deux personnes.

***

## Education

L'institution qui a éduqué (formé) la personne. C'est une classe temporalité (temporal entity).

### Propriété

Nom, type, définition.

### Relations

La même _éducation _ peut être réalisée par plusieurs personnes et à différents endroits.

***

## Employment period

Une fonction, un emploi occupé par la personne durant une période donnée. Il s'agit d'une classe temporalité (temporal entity).

### Propriétés

Année de prise de fonction, année de fin de fonction.

### Relations

_Employment period_ fait référence à la période durant laquelle Personne (_person_) à exercer un poste (_occupation_) dans une organisation (_organisation_)

***
## Occupation

Le poste occupé par la personne. Il s'agit d'une classe temporalité (temporal entity)

### Propriété

Poste, définition du poste, type de poste

### Relations

Plusieurs contrats de travail ont pu être réalisés pour le même poste.

***

## Organisation

L'institution qui emploi la personne. Il s'agit d'une classe objet (persistent item).

### Propriété

Nom, définition.

### Relations

Plusieurs organisations peuvent être situées dans le même lieu.

***

## Documentary production

Les œuvres, fonds ou publications scientifiques produites par la personne. C'est une classe objet (persistent item).

### Propriété production

Référence bibliographique, année de publication.

### Relations

Une personne peut réaliser plusieurs productions documentaires avec différents thèmes et différents lieux de publication.

***

## Theme

La thématique ou le domaine dans lequel la production documentaire se classe. C'est une classe objet (persistent item).

### Propriété

Nom, domaine

### Relations

Une production documentaire peut avoir un thème similaire à celui d'une autre.

***

## Geographical place

Un lieu géographique. C'est une classe objet (persistent item).

### Propriété

Nom, définition, latitude, longitude.