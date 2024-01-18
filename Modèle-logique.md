Le modèle logique ici présenté est la transcription sous forme relationnelle du modèle conceptuel. 

**personne**(pk_personne, nom, prenom, sexe, notes)

**activite**(pk_activite, nom, definition, notes, fk_activite)

**lieu**(pk_lieu, nom, definition, longitude, latitude, fk_type_de_lieu)

**type de lieu**(pk_type_de_lieu, nom, definition)

**pursuit**(pk_pursuit, date_de_debut, date_de_fin, fk_personne, fk_prix_litteraire, fk_organisation, fk_activite, fk_langue)

**organisation**(pk_organisation, nom, definition, fk_type_d_organisation, fk_lieu)

**type_d_organisation**(pk_type_d_organisation, nom, definition)

**langue**(pk_langue, nom, notes, fk_lieu)

**naissance**(pk_naissance, date, fk_lieu, fk_personne (père), fk_personne (mère), fk_personne (enfant))

**prix_litteraire**(pk_prix_litteraire, nom, notes)