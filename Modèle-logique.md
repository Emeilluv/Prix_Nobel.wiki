Le modèle logique ici présenté est la transcription sous forme relationnelle du modèle conceptuel. 

**activite**(pk_activite, étiquette, definition, notes, metadata_importee, uri_original)

**lieu**(pk_lieu, nom, definition, longitude, latitude, fk_type_de_lieu)

**personne**(pk_personne, nom, prenom, definition,  sexe, notes)

**type de lieu**(pk_type_de_lieu, nom, definition, notes)

**pursuit**(pk_pursuit, etiquette, date_de_debut, date_de_fin, definition, notes, metadata_importee, fk_personne, fk_activite, fk_lieu)

