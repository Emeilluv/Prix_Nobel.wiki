Cette page contient les explications pour comprendre le [modèle conceptuel] (Fichier à insérer) 

# Personne

Tout être humain.

## Propriétés

Nom standard, notice, le genre, éventuellement la date de mort. Il s'agit d'une classe objet (persistent item)

# Activité

Un métier ou tout autre type d'occupation Il s'agit d'une classe objet (persistent item)

## Propriétés

Nom standard, notice

## Relations

Une relation réfléxive de spécialisation, termes plus génériques associés à des termes plus précis. Par exemple 'épicier' spécialise le terme de 'négociant'.

# Pursuit

Le fait d'avoir telle occupation ou activité durant telle période Il s'agit d'une classe temporalité (temporal entity)


## Relations

Une Pursuit peut comprend une et une seule personne, une et une seule occupation (ces deux relations sont nécessaires) et éventuellement on peut associer une (et une seule) organisation auprès de laquelle l'activité est exercée.

Si plusieurs organisation sont concernées par une activité, plusieurs individus de la classe Pursuit seront créées.

