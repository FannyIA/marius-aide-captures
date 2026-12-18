# 9859269 — Faire une demande d'avance avec Marius

Environnement : test.marius-renov.fr (navigateur en français), compte fanny.marius31+mar, ménage fictif Arsene Lupin (très modeste), mission jetable du banc GEN-MAR-32-181226 (projet 76c082a6-…), générée pour ce lot. Préparation (lot4-prep-aide.mjs) : « Précédent » vers « Suivi des demandes d'aides », ajout d'une aide MaPrimeRénov' fictive accordée (n° MPR-2027-000123, 8 000 €), « Suivant » (aucun email) : sans elle, la liste « Numéro de demande de subvention » est vide. Mandataire fictif (Isidore Beautrelet) saisi à l'affichage puis décoché. RIB fictif (rib-test.pdf) déposé. « Suivant » de la fenêtre a généré le Cerfa et ouvert la vérification : fermée par « Annuler » (l'envoi en signature n'a lieu qu'à « Valider »). Emails remplacés à l'affichage.

- 01-etape-8-faire-une-demande-d-avance.png : étape « Demande d'avance ou d'acompte » (catégorie du ménage, rappel des règles), bouton « Faire une demande d'avance » → 1. Accès à la demande.
- 02-fenetre-demande-d-avance.png : fenêtre « Demande d'avance avec paiement » vide (rappel, Subvention, Mandataire, RIB, Devis - Entreprise) → 2. Constitution du dossier (conditions rappelées en tête).
- 03-numero-subvention-et-montant-de-l-avance.png : numéro de demande choisi, subvention accordée 8 000 €, avance 2 400 €, pourcentage calculé 30.00% → 3. Identification et montants.
- 04-mandataire-active.png : case mandataire cochée, champs nom, prénom, qualité, email, adresse → 3. Gestion du mandataire.
- 05-rib-et-devis-du-poste-de-travaux.png : RIB déposé (Consulter / Supprimer), poste de travaux « Chaudière à granulés - APPFORCE », « Suivi des signatures » → 3. Documents requis.
- 06-verification-cerfa-demande-d-avance.png : fenêtre « Vérification du dossier de Demande d'avance avec paiement » (Cerfa n°13 934_05 + Devis entreprise, Annuler / Valider) → 4. Documents générés.
- 07-cerfa-identite-du-demandeur-pre-remplie.png : page 2 du Cerfa pré-remplie (ménage, adresse du logement, date et n° de dossier) → 4. (Cerfa prérempli).
- 08-verification-devis-entreprise.png : onglet « Devis entreprise » de la vérification → 4. (devis formaté ; le devis du banc est un document fictif d'une page).

Non couvert :
- 4. Processus de signature et 5. Finalisation (horloge → coche, téléchargement) : il faudrait « Valider » la vérification, ce qui envoie les demandes de signature au ménage et à l'entreprise. Aucune demande d'avance constituée n'existe sur les missions du compte de test (la seule, GEN-MAR-32-071226, a été purgée).

## Écarts article / écran
- Le numéro de dossier ANAH est une liste (« Numéro de demande de subvention ») alimentée par les aides accordées saisies à l'étape « Suivi des demandes d'aides » : sans aide avec numéro, la liste est vide et la demande impossible. L'article dit « renseigner le numéro ».
- Le montant de l'avance n'est pas pré-rempli à 30 % : il faut le saisir, Marius affiche le pourcentage (« 30.00% », point décimal).
- L'encadré de la page dit « uniquement les propriétaires occupants » ; l'article parle des ménages MO/TMO sans cette précision.
- « Suivant » n'envoie pas directement : il ouvre une fenêtre de vérification (Cerfa et devis) ; l'envoi en signature part à « Valider ».
- Le texte du mandataire parle de « demande d'acompte » alors qu'on est dans la demande d'avance.
- Titre de la fenêtre : « Demande d'avance avec paiement ». Le Cerfa affiché est le n°13 934*05.
