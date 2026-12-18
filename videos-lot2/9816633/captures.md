# 9816633 — Comment créer une nouvelle mission sur Marius (3 méthodes)

Environnement : test.marius-renov.fr, compte fanny.marius31+mar (Standard). Demande et client fictifs « Recette DOUBLON AVANT » (recette précédente), mission du banc GEN-MAR-01-181226. Lecture seule : les fenêtres de choix sont fermées par « Annuler », aucune mission créée, le formulaire « Nouvelle demande » n'est pas envoyé. Emails remplacés à l'affichage.

- 01-demandes-a-traiter.png : menu Demandes, page « Mes demandes », bloc « demandes à traiter », bouton « Nouvelle demande » → Méthode 1, étape 2 (accéder à la demande).
- 02-demande-ouverte-convertir-en-mission.png : demande ouverte (« Consulter ») : informations client et ménage, boutons « Convertir en mission » / « Archiver » → Méthode 1, étape 3.
- 03-choix-du-type-de-mission.png : fenêtre « Démarrez une mission pour … » : Audit énergétique, MaPrimeRénov' Parcours accompagné, MaPrimeAdapt', MPLD, Audit-EcoPTZ (+ cartes « Prochainement ») → Méthode 1, étape 3 (choix MAR / Audit).
- 04-convertir-donnees-importees.png : MaPrimeRénov' choisi : « Importer les données d'un formulaire existant » présélectionné avec le formulaire reçu, boutons Valider / Annuler → Méthode 1, étape 3 (informations intégrées).
- 05-bouton-nouvelle-demande.png : bouton « Nouvelle demande » de la page Demandes → Méthode 2, étape 1.
- 06-formulaire-nouvelle-demande.png : formulaire ouvert dans un nouvel onglet (haut : renseignements du ménage), non envoyé → Méthode 2, étape 2.
- 07-fiche-client-onglet-missions.png : fiche client, onglet Missions, bouton « Nouvelle mission » → Méthode 3, étape 1.
- 08-choix-du-type-de-mission.png : même fenêtre de choix depuis la fiche client → Méthode 3, étape 2.
- 09-deux-options-donnees-client-ou-formulaire.png : « Importer les données Client seulement » → Méthode 3, étape 2, 1re option.
- 10-option-formulaire-existant.png : « Importer les données d'un formulaire existant » + liste « Choisissez le formulaire à importer » → Méthode 3, étape 2, 2e option.
- 11-missions-mar.png : menu « Missions MAR », liste des missions → 4. Accès aux missions créées.
- 12-mission-parcours-etapes-a-droite.png : mission ouverte, affichage « Parcours », étapes listées à droite → 4. (partie « Parcours »).

Non couvert :
- Méthode 1, étape 1 (notification email de la demande) : il faudrait soumettre un formulaire, donc envoyer un email.
- Méthode 1, étape 4 (assigner la mission à un collaborateur, compte Premium) : le compte de test est Standard et il faudrait valider la création.
- Méthode 2, étape 3 (la demande saisie apparaît dans les demandes à traiter) : formulaire non envoyé ; la liste 01 montre l'état équivalent.

## Écarts article / écran
- La conversion ne propose pas seulement « MAR ou Audit » : 5 parcours actifs (Audit énergétique gratuit, MaPrimeRénov' Parcours accompagné 10 crédits, MaPrimeAdapt' 7, Ma Prime Logement Décent 7, Audit-EcoPTZ 5) et 3 « Prochainement » (CEE, MaPrimeRénov' Monogeste, Fonds propres). Le coût en crédits est affiché sur chaque carte.
- « Convertir » ne crée pas la mission en un clic : choix du parcours, puis choix des données importées, puis « Valider ».
- Méthode 3 : les deux options s'appellent « Importer les données Client seulement » et « Importer les données d'un formulaire existant » ; si le client n'a aucun formulaire, seul un encadré « Les données Client … seront importées » s'affiche.
- « Nouvelle demande » ouvre le formulaire public dans un nouvel onglet (même lien que celui à envoyer aux clients, Paramètres > Profil).
- Accès : le menu s'appelle « Missions MAR » / « Missions Audit » (+ MPA, MPLD, Audit-EcoPTZ) ; la page rappelle que la création passe par un client existant. Le libellé de l'onglet de la fiche client est « Missions » (article : « Mission »).
