# 10292025 — Comment éditer les documents MaPrimeRénov' après leur génération sur Marius ?

Environnement : test.marius-renov.fr, compte fanny.marius31+mar, ménage fictif Arsene Lupin, missions jetables du banc GEN-MAR-29-181226 (/ExecutifFinal, reprise réelle) et GEN-MAR-30-181226 (onglet Documents, lecture seule), générées pour ce lot. Sur GEN-MAR-29 : reprise de l'étape « Projet de Travaux » confirmée (le code ne notifie personne : événement d'historique, documents de l'étape supprimés, demandes d'avance / d'acompte / de solde de la mission effacées, retour du parcours à « Enregistrement des devis »), description des travaux corrigée puis « Sauvegarder ». Aucun document régénéré, aucune signature demandée. Emails remplacés à l'affichage.

- 01-bouton-donnees-brutes.png : onglet Mission, bascule « Parcours / Données Brutes » sur « Données Brutes », premier bloc « Création du contrat » avec « Reprendre à cette étape » → 1. Accéder aux données du dossier.
- 02-donnees-brutes-projet-de-travaux.png : bloc « Projet de Travaux » (« Etape en cours ») en lecture seule avec « Reprendre à cette étape » → 1 et 2 (bouton de reprise).
- 03-avertissement-documents-ecrases.png : fenêtre « Reprise à une étape précédente » : liste des documents qui seront supprimés (attestation de travaux, formulaires Éco-PTZ, plans de financement) → 2. Lire l'avertissement.
- 04-confirmation-de-la-reprise.png : case « J'ai compris que les documents générés seront supprimés… » cochée, bouton « Je confirme » actif → 2. Confirmer.
- 05-projet-de-travaux-editable.png : bloc « Projet de Travaux » devenu modifiable (entreprise, montants HT/TTC, devis) → 3. Effectuer les corrections (montants et renseignements).
- 06-correction-description-attestation.png : « Description des travaux (matériaux, quantité…) » corrigée, compteur 350 caractères / 7 lignes → 3 (description de l'attestation de travaux).
- 07-sauvegarder.png : bas du bloc : « Sauvegarder » / « Annuler » → 3. Sauvegarder.
- 08-modifications-enregistrees.png : message « Vos changements ont été mis à jour ! » → 3.
- 09-retour-au-parcours.png : vue « Parcours » : la mission est revenue à « Enregistrement des devis » (7. Projet de Travaux), « Suivant » pour repasser les étapes et régénérer → 4. Regénérer les documents.
- 10-onglet-documents-menu-du-document.png : onglet Documents, menu « ⋮ » d'un document : Voir, Télécharger, Substituer, Partager par mail → astuce (télécharger avant de reprendre) et « Refaire un seul document ».

Non couvert : 4. la régénération et la demande de signature (il faudrait repasser les étapes jusqu'à « Signature des formulaires », qui envoie les documents à signer au ménage) ; l'option « Régénérer » de l'onglet Documents (absente sur la mission du banc, dont les documents sont des fichiers déposés et non générés par Marius) ; le re-téléversement des documents inchangés.

## Écarts article / écran
- La reprise ne notifie pas le ménage : ni l'avertissement ni le code n'envoient de message (l'article dit « Le ménage sera automatiquement notifié »). C'est la nouvelle demande de signature, plus tard, qui le prévient.
- Libellés : « Données Brutes » (bascule à côté de « Parcours », pas un bouton isolé), « Reprendre à cette étape » (et « Editer cette étape » pour une étape à venir), « Je confirme » après une case à cocher obligatoire.
- La reprise efface aussi les demandes de paiement (avance, acompte, solde) déjà créées sur la mission (code : ResetStep avec suppression des demandes) : non dit dans l'article.
- Le bloc « Projet de Travaux » regroupe devis, mise à jour de l'audit, aides, synthèse de l'audit (avant/après travaux), description des travaux et dérogations : tout se corrige au même endroit, puis un seul « Sauvegarder ».
- Après la reprise, le parcours revient au début de la phase (« Enregistrement des devis »), pas à l'étape de génération.
