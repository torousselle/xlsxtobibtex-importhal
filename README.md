# xlsxtobibtex-importhal
Petit scripts en python dans le but de transformer un fichier excel en un fichier bibtex importable par lot dans HAL (avec x2hal par exemple)

Choisir le script correspondant au type de document concerné
Remplacer le nom des champs dans le fichier avec ceux du script (ceux entre [] dans le code)

ajouter une colone citationkey avec la formule excel (=GAUCHE(A2;TROUVE(" ";A2&" ")-1) & E2 & GAUCHE(D2;TROUVE(" ";D2&" ")-1) & GAUCHE(G2;TROUVE(" ";G2&" ")-1) & LIGNE()-1)
l'adapter avec les numéros du fichier puis l'étirée

Ajouter la colonne Domain et y ajouter le code domaine HAL

format auteur : "nom prénom and nom prénom and nom prénom" ou mieux "nom, prénom and nom, prénom and nom, prénom"

Si dépot avec TI, ajouter dans le code les champs :
bib_entry += f"  pdf = {{{row['PDF URL']}}},\n"
bib_entry += f"  x-filesource = {{{row['Origine']}}},\n"  (ajouter un champ Origine  avec l'un de ces items : author,greenPublisher,publisherAgreement,publisherPaid)

keywords sous le format mots1;mots2;mots3 . vérifier que les mots-clés ne contient pas de virgule interne et remplacer l'ensemble des virgules de séparement par des points virgules

format langue = code iso 2 3166



Pour les communications ajouts des champs ou colonnespossibles si pas par valeure par defaut
 x-invitedcommunication = {Valeurs possibles : Oui, Yes, Non, No},
 x-peerreviewing = {Valeurs possibles : Oui, Yes, Non, No},
 x-popularlevel = {Valeurs possibles : Oui, Yes, Non, No},
 x-proceedings = {Valeurs possibles : Oui, Yes, Non, No},
 x-audience = {Valeurs possibles : Internationale, International, Nationale, National, Non spécifiée, Not set},

Vérifier le format adress pour que cela soit Ville,Pays
AJouter champ et colonne DOI si besoin


Pour les rapports, ajouter une colonne Type avec l'une des typologies pour les rapports
x-reporttype = {Valeurs possibles : 'Rapport de recherche, Research Report, Rapport Technique, Technical Report, Rapport d\' expert, Expert report,Contract, Contrat,DMP},

