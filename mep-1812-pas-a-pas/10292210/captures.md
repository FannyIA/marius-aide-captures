# 10292210 — Fin de prestation étape 2 : rendez-vous final et génération du rapport

Missions jetables du banc GEN-MAR-45-181226 (Rapport de fin de prestation, projet c948d2da-…) et GEN-MAR-46-181226 (Fin de la mission, projet 49af0d80-…). Rapport généré (aperçu) mais jamais signé ni envoyé ; emails remplacés à l'affichage (y compris dans l'image PDF de la page de garde).

- 01-ecran-du-rapport-informations-pre-remplies.png : écran « Rapport de fin de prestation », informations client et projet pré-remplies, date de visite finale → 1. Comment commencer.
- 02-dates-de-visites-supplementaires.png : bloc « Dates de visites supplémentaires » (Ajouter visite intermédiaire / Ajouter visite complémentaire) et « Ajouter un reportage photographique » → 2. Enrichir le rapport (point 1).
- 03-fenetre-visite-intermediaire.png : fenêtre « Visite intermédiaire » (date, horaire, durée, informations, intervenants) → 2. point 1 (Annuler, rien d'enregistré).
- Reportage photographique : déjà fait, ../../mep-1812/10292210/1-visites-et-reportage-photographique.png → 2. point 2.
- 04-generer-et-envoi-au-menage.png : ligne « Rapport de fin de prestation » (Générer / Déposer / Docs transmis) et case « Envoyer par mail au ménage » cochée et grisée avec le message → 2. point 3 et 5. Processus de signature (point 3).
- 05-apercu-rapport-cerfa.png : fenêtre « Signature Rapport de fin de prestation », page 1 = Cerfa « Rapport d'accompagnement » pré-rempli → 3. Éléments automatiquement générés (Cerfa en tête).
- 06-apercu-rapport-page-de-garde.png : page de garde (accompagnateur / ménage) → 3. et 4. Informations pré-remplies.
- Signature : déjà fait, ../../mep-1812/10292210/2-signature-signer-maintenant.png → 5. point 2.
- 07-fin-de-mission-telecharger-le-zip.png : écran « Fin de la mission », liste des annexes et bouton « Télécharger le Zip » → 6. Téléchargement des documents.

Non couvert :
- Alerte « plan de financement modifié » : non obtenue. Dans l'onglet Documents, le « Plan de financement définitif » n'a que Voir / Télécharger / Substituer / Partager par mail (pas de Régénérer), et revenir à l'étape PdFinancement - Travaux exécutés demanderait de rejouer les étapes intermédiaires (dont la signature des formulaires, qui envoie). Le texte de l'alerte est dans le code (RapportFinPrestation.razor) : « Le rapport a été généré le …, avant la dernière génération du plan de financement définitif (…) : ses montants peuvent ne plus être à jour. Cliquez sur « Recommencer » puis « Générer »… ».
- 7. Dépôt selon votre situation : texte seul, pas d'écran dédié.

## Écarts article / écran
- Il n'y a pas de bouton « Déposer » pour les factures et photos dans ce bloc : les factures sont déposées aux étapes précédentes (Facture de solde), les photos via « Ajouter un reportage photographique » ; « Déposer » sert à déposer un rapport déjà signé.
- Pas de bouton « Signer le document » : c'est « Générer », qui ouvre directement la fenêtre de signature (bouton « SIGNER MAINTENANT »).
- « Ajouter visite intermédiaire » ouvre une fenêtre (date, horaire, durée, intervenants obligatoires) ; tant qu'elle est ouverte ou incomplète, « Générer » est bloqué.
- Le Cerfa en tête s'intitule « MaPrimeRénov' Parcours accompagné — RAPPORT D'ACCOMPAGNEMENT ».
- Écran final : « Fin de la mission », bouton « Télécharger le Zip » (article : « télécharger le zip »).
- Le menu « Plan de financement définitif » de l'onglet Documents n'a pas de « Régénérer » sur cette mission, alors que l'alerte de l'article dit qu'elle s'affiche « aussi quand le plan est refait avec Régénérer ».
