# 9805509 — Personnaliser son contrat

Environnement : test.marius-renov.fr, compte fanny.marius31+mar, mission du banc GEN-MAR-03-181226 (ménage fictif Arsene Lupin). Rien n'est sauvegardé : aucun clic sur « Sauvegarder les changements » ni « Remplacer… », nouvelle clause affichée puis abandonnée, cases cochées à l'affichage sans « Suivant ». Emails remplacés à l'affichage.

- 01-menu-parametres.png : menu du nom en bas à gauche (Crédits, Paramètres, Centre d'aide, Déconnexion) → Étape 1, point 2.
- 02-onglet-modeles-choix-du-contrat.png : Paramètres > Modèles, sélecteur Contrat MAR / MPA / MPLD / Audit-EcoPTZ / Email, encadré sur les variables → Étape 1, points 3-4.
- 03-editeur-et-variables.png : éditeur (barre de mise en forme) et colonne des variables rouge / orange / bleu → Étape 3 et encadré variables.
- 04-remplacer-previsualiser-sauvegarder.png : bas de l'éditeur ([Cachet] [Signature] [SignatureClient]), avertissement, « Remplacer par le modèle Marius », « Remplacer par le modèle de l'ordre des architectes », « Prévisualiser le contrat », « Sauvegarder les changements » → Étapes 2 et 3.
- 05-previsualisation-du-contrat.png : fenêtre « Prévisualisation du contrat » (PDF), bouton Fermer → Étape 3 (Prévisualiser).
- 06-onglet-clauses.png : onglet Clauses, les 3 mandats préconfigurés (nom grisé, prix HT/TTC, description, « Activer cette clause par défaut… ») et « Ajouter une nouvelle clause » → Étape 4.
- 07-nouvelle-clause-non-enregistree.png : nouvelle clause vide, « C'est une clause financière » cochée (Prix HT / Prix TTC apparaissent), « Activer… par défaut », « Supprimer cette clause » → Étape 4, points 2 à 5 (non sauvegardée).
- 08-cout-de-la-mission-clauses-cochees.png : étape « Coût de la mission/options », encadré avec lien « Paramètres », bloc « Clauses optionnelles du contrat » avec mandataire administratif et financier cochés, montants et descriptions modifiables, total recalculé → Étape 5.

Non couvert : Étape 6 (génération et signature) : couverte par l'article 9816739 (captures mep-1812-pas-a-pas/9816739, 08 à 11).

## Écarts article / écran
- Le sélecteur de l'onglet Modèles a une 5e entrée « Email » (modèle de l'email de confirmation du formulaire), absente de l'article.
- La variable [ClauseTZEE] n'apparaît pas dans la colonne des variables du compte de test (sans accès TZEE) : cohérent avec l'article (« organisations ayant accès à TZEE »), mais à savoir si on montre la capture.
- La colonne des variables contient aussi [TVA], [MarPricingTTC], [AccompteMAR], [CoutTotalMission], [DateCreation], [ReferenceContrat] ; [OptionFacultative] est en bleu (facultative).
- Le bouton « Remplacer par le modèle de l'ordre des architectes » est bien là sur le Contrat MAR ; l'avertissement dit « Veuillez notez que tout remplacement effacera… » (faute « notez » à l'écran).
- Chaque clause a aussi une case « Cette mission n'est pas facturée » à l'étape Coût de la mission (non citée). Sur la mission, seules les clauses mandataire administratif et financier sont proposées (pas le mandat CEE), comme l'indique l'article.
- Le titre de l'étape à l'écran est « Coût des missions et choix des options » (menu : « Coût de la mission/options »).
