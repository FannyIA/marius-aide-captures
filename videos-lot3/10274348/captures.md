# 10274348 — Modifier le Revenu Fiscal de Référence (RFR)

Environnement : test.marius-renov.fr, compte fanny.marius31+mar, ménage fictif Arsene Lupin, mission jetable du banc GEN-MAR-30-181226 (/MPRPA-SuiviConsoInitial), générée pour ce lot. Reprise de l'étape « Création du contrat » confirmée (aucun email ; documents liés supprimés et demandes d'avance / d'acompte effacées sur cette mission jetable ; parcours revenu à « Identité du demandeur »), RFR passé de 19 873 € à 42 500 €, « Sauvegarder ». Aucun document régénéré. Emails remplacés à l'affichage.

- 01-donnees-brutes-creation-du-contrat.png : bascule « Données Brutes », bloc « Création du contrat » (« Etape validée ») avec « Reprendre à cette étape » → 1. Accéder aux données brutes.
- 02-champ-rfr-et-categorie.png : « Information du ménage » en lecture seule : composition du foyer 2, RFR 19 873 €, catégorie « Très modeste » → 2. Localiser le champ RFR.
- 03-reprise-confirmation.png : fenêtre de reprise : documents qui seront supprimés (contrat, grille d'analyse, attestation, plans de financement…), case cochée, « Je confirme » → 2. Reprendre à cette étape, confirmer.
- 04-rfr-modifie-categorie-recalculee.png : RFR modifiable saisi à 42 500 €, catégorie recalculée « Intermédiaire » → 3. Modifier le RFR.
- 05-sauvegarder.png : bas du bloc « Création du contrat » : « Sauvegarder » / « Annuler » → 3. Sauvegarder.
- 06-modifications-enregistrees.png : message « Vos changements ont été mis à jour ! » → 3. Message de confirmation.
- 07-retour-au-parcours.png : vue « Parcours » : retour à « Identité du demandeur » (1. Création du contrat), informations conservées → 4. Finaliser.

Non couvert : la régénération des documents (repasser les étapes Contrat / Mandat… enverrait des documents à signer au ménage).

## Écarts article / écran
- Le RFR est dans le premier bloc « Création du contrat », section « Information du ménage » ; la catégorie du ménage est recalculée dès la saisie, avant même de sauvegarder.
- La reprise supprime TOUS les documents générés depuis le contrat (contrat MAR, synthèse de la grille d'analyse, attestation de travaux, plans de financement, formulaires Éco-PTZ), pas seulement ceux liés au RFR : à télécharger avant (lien « depuis l'onglet Documents » dans la fenêtre).
- La reprise efface aussi les demandes de paiement (avance, acompte, solde) déjà créées sur la mission (non dit dans l'article).
- Le parcours repart de la toute première étape « Identité du demandeur » : il faut repasser toutes les étapes de la création du contrat, d'où le conseil de décocher les envois d'emails.
- Après reprise, le bouton du bloc devient « Editer cette étape » (étape en cours) : on peut corriger à nouveau sans nouvelle confirmation.
- Libellés : « Données Brutes », « Reprendre à cette étape » (l'article écrit aussi « reprendre à cette étape »), « Je confirme ».
