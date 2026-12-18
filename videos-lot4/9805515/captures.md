# 9805515 — Faire une demande d'acompte avec Marius

Environnement : test.marius-renov.fr (navigateur en français), compte fanny.marius31+mar, ménage fictif Arsene Lupin (très modeste, propriétaire occupant), mission jetable du banc GEN-MAR-32-181226 (projet 92a25a1e-…), générée pour ce lot et préparée comme pour 9859269 (aide MaPrimeRénov' fictive accordée, n° MPR-2027-000123, 8 000 €). Capture 01 prise sur la mission de l'avance (76c082a6-…), où aucun acompte n'existe encore. Saisies dans un brouillon de la mission jetable : subvention 8 000 €, facturation sur le poste Chaudière à granulés (facture fictive facture-appforce-chaudiere.pdf), RIB fictif. « Générer » a ouvert la vérification du Cerfa : fermée par « Annuler » (l'envoi en signature n'a lieu qu'à « Valider »). Emails remplacés à l'affichage.

- 01-etape-8-faire-une-demande-d-acompte.png : étape 8, bloc « Demande d'acompte » (règles, nombre d'acomptes selon la subvention), bouton « Faire une demande d'acompte » → Étape 1 : Initialisation (clic sur le bouton).
- 02-liste-des-acomptes-subvention-accordee.png : fenêtre « Demande d'acomptes » : subvention accordée saisie, cumul estimé, « Liste des demandes d'acomptes », bouton « Nouvelle demande », « Demandes archivées » → Étape 1 (montant de la subvention, puis Nouvelle demande).
- 03-nouvelle-demande-subvention-et-cumul.png : « Nouvelle demande d'acompte » : numéro de demande, subvention, avance déjà versée, acomptes précédents, présent acompte, cumul projeté, avertissement en orange → Règles de base + Cumul des versements.
- 04-facturation-poste-montant-facture.png : facturation : poste (Devis - Entreprise), montant du devis HT, travaux exécutés HT, pourcentage calculé, observation, facture déposée → Étape 2 : Constitution du dossier.
- 05-avertissement-premier-acompte-inferieur-25.png : 1 500 € HT facturés → 972 € de subvention (12,15 %) : avertissement « La première demande d'acompte doit être d'au moins 25% … » → Avertissement sur le montant du premier acompte.
- 06-premier-acompte-au-dessus-de-25.png : 6 000 € HT → 3 888 € (48,60 %) : l'avertissement disparaît → idem.
- 07-observations-et-rib.png : total, « Observations » (reportées sur le Cerfa), RIB déposé, « Suivi des signatures » → Étape 2 (observations) et Étape 3 : Documents.
- 08-mandataire.png : case mandataire cochée, champs du mandataire → Étape 3 (mandataire).
- 09-verification-cerfa-demande-d-acompte.png : « Vérification du dossier de Demande d'acompte », Cerfa n°13 467_02 pré-rempli (adresse des travaux, demandeur), Annuler / Valider → Étape 4 : Génération du CERFA.
- 10-cerfa-tableau-des-travaux-executes.png : tableau du Cerfa : entreprise, SIRET, montant du devis, travaux exécutés, pourcentage, observation → Étape 4 (contenu du Cerfa, format à plusieurs lignes).
- 11-liste-brouillon-a-reprendre.png : après « Précédent », « Demande d'acompte n°1 (brouillon à reprendre) 6 000,00 € HT » → Reprendre une demande en cours.

Images existantes réutilisables (même écran) : ../../mep-1412/9805515/liste-acomptes-brouillon.png (déjà dans l'article, même cas que 11) et ../../mep-1412/9805515/cumul-alerte-70.png (cumul au-delà de 70 %, non refait ici).

Non couvert :
- Étape 5 : Signature et finalisation (horloge → coche, téléchargement) : il faudrait « Valider » la vérification, ce qui envoie le Cerfa au ménage pour signature.

## Écarts article / écran
- Le numéro de demande de subvention est une liste alimentée par les aides accordées de l'étape « Suivi des demandes d'aides » (vide sinon).
- Le bouton du bloc devient « Voir la demande d'acompte » dès qu'une demande (même brouillon) existe.
- Le montant de la subvention se saisit dans la fenêtre de liste (« Demande d'acomptes »), avant « Nouvelle demande » ; dans la nouvelle demande il est affiché sans format (« 8000.00 »).
- L'avertissement des 25 % s'affiche aussi tant qu'aucun montant n'est saisi (0 %).
- Facturation : on choisit un devis d'entreprise (« Devis - Entreprise »), pas un « poste » ; le pourcentage exécuté est calculé et modifiable. Il y a deux zones « Observation(s) » : une par facturation et une globale.
- Le bouton final est « Générer », qui ouvre une vérification (Annuler / Valider) : l'envoi au ménage part à « Valider ».
- Dans le Cerfa vérifié, ni « 1er acompte » ni le n° de dossier ne sont cochés/remplis en page 1 (cases réservées à l'Anah pour le n°).
