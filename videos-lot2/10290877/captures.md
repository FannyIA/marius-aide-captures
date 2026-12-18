# 10290877 — Ce que voit le ménage après la génération et l'envoi d'un contrat

Environnement : test.marius-renov.fr, navigateur SANS connexion (exactement ce que voit le ménage qui ouvre le lien du mail ; l'impersonation admin n'a pas été nécessaire). Mission fictive GEN-MAR-05-181126 du compte fanny.marius31+mar, ménage fictif « Marcel Pagnol » (projet 03e5116c-…), contrat signé électroniquement par l'accompagnateur puis le ménage le 23/11/2026. Lecture seule. Emails remplacés à l'affichage. Captures recadrées après coup (lot2-crop.mjs).

- 01-espace-menage-contrat-signe.png : page /ClientSign du ménage, contrat signé : « Votre contrat est signé », « L'équipe Mon Accompagnateur Rénov' va être prévenue ! », copie envoyée par email, « Fait », bouton « Récapitulatif de la mission » → 2 et 3 (accès à l'espace, signature effectuée).
- 02-recapitulatif-client.png : « Récapitulatif du dossier MAR - … », onglet Client (coordonnées, foyer, revenu, catégorie) → 4. Récapitulatif de la mission.
- 03-recapitulatif-mission-statut-et-etapes.png : onglet Mission : phases « Etape validée », « Etape en cours », « Etape à venir » et leurs sous-étapes → 4 (statut actuel et prochaines étapes).
- 04-recapitulatif-signatures.png : onglet Signatures : contrat, signé par l'accompagnateur puis par le client (dates) → 3 (contrat finalisé).
- 05-recapitulatif-documents.png : onglet Documents : dépôt de fichiers pour l'accompagnateur, contrat PDF, zips « En attente » → 4 (ajout possible).
- 06-recapitulatif-intervenants.png : onglet Intervenants : l'accompagnateur et ses coordonnées → 4 (ajout possible).

Non couvert :
- 1. L'email reçu par le ménage : aucune prévisualisation sans envoi dans l'application (seul l'envoi réel le produit).
- 2-3. L'état « prêt pour signature » et la signature du ménage : il faudrait que l'accompagnateur signe un contrat, ce qui envoie aussitôt l'email au ménage. Aucune mission de test n'est dans cet état (tous les contrats du compte sont signés des deux côtés).

## Écarts article / écran
- Le lien de l'email mène à la page « Votre contrat Mon Accompagnateur Rénov' est prêt pour signature » (/ClientSign), puis au « Récapitulatif du dossier » par un bouton ; le récapitulatif n'est pas « sur la même page ».
- Le récapitulatif a 6 onglets (Client, Intervenants, Mission, Documents, Signatures, Financement) ; le statut n'est pas un libellé unique type « Première phase » mais la liste des phases avec « Etape validée / en cours / à venir ».
- Le ménage peut aussi déposer des fichiers pour l'accompagnateur (onglet Documents), non mentionné.
