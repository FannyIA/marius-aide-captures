# 10234213 — Automatisation et conformité RGE avec Marius

Mission jetable du banc GEN-MAR-22-181226 (projet d860b43d-…, étape Enregistrement des devis), entreprise MARIUS RENOV (Siret 98355979000016, présente en base de test), email de contact forcé sur l'adresse de test +entreprise. Les emails des résultats de recherche (adresses réelles) sont remplacés à l'affichage.

- 01-choisir-un-poste-de-travaux.png : bloc du poste, liste des postes ouverte après saisie « Fen » (Fenêtre double ou triple vitrage, Fenêtres de toit, Personnalisé (non éligible ANAH)) → Comment ça marche, Étape 1 ; et « Le poste de travaux sélectionné ».
- 02-ajouter-une-entreprise-recherche-par-nom.png : fenêtre « Associer une entreprise à … », recherche par nom « MARIUS RENOV », cartes avec indicateur d'agrément → Étape 2 (recherche par nom).
- 03-recherche-par-siret-indicateurs.png : même fenêtre, recherche par Siret, badges « Pas d'agrément pour ce poste » / « Agrément valide pour ce poste » → Étape 2 (Siret) ; « La validité des certificats RGE ».
- 04-poste-sans-agrement-rge.png : poste avec l'entreprise, indicateur « Sans agrément RGE » → « La validité des certificats RGE » (Sans agrément RGE).
- 05-poste-rge-valide.png : poste avec indicateur « RGE valide » et ligne « Certificat RGE » récupérée automatiquement (CertificatRGE.pdf) → Étape 3 ; indicateur RGE valide.
- 06-annuaire-france-renov.png : encart « Informations supplémentaires » avec le lien vers l'annuaire des professionnels France-Rénov → Étape 2 (annuaire accessible depuis l'écran).
- 07-attestation-de-travaux-pre-remplie.png : attestation de travaux (devis) générée (aperçu Docuseal, non signée), description technique du poste pré-remplie avec montants HT/TTC → « Les descriptifs techniques sur les attestations de travaux » ; Étape 4.
- Message « Certificat RGE non récupéré automatiquement : déposez-le ici » : déjà fait, ../../mep-1812/10234213/poste-rge-certificat-non-recupere.png → Étape 3.

Non couvert : indicateur « RGE non vérifiable » (poste personnalisé) : non reproduit.

## Écarts article / écran
- La fenêtre d'ajout s'intitule « Associer une entreprise à "<poste>" » ; ses badges sont « Agrément valide pour ce poste » / « Pas d'agrément pour ce poste », alors que l'indicateur du poste affiche « RGE valide » / « Sans agrément RGE » (deux vocabulaires).
- Le certificat RGE n'apparaît pas tout de suite après la sélection : il est récupéré au rechargement de l'écran (constaté : visible à la visite suivante).
- L'annuaire France-Rénov est un lien dans l'encart « Informations supplémentaires » en bas de page, pas dans la fenêtre d'ajout ; la fenêtre conseille la recherche par Siret (« importer depuis la base SIRENE/RGE France Rénov' »).
- Le bouton du poste devient « Modifier l'entreprise » (RGE valide) ou « Retirer l'entreprise » (sans agrément).
