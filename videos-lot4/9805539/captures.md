# 9805539 — Générer le rapport de fin de prestation

Environnement : test.marius-renov.fr (navigateur en français), compte fanny.marius31+mar. Nouvelles captures : mission jetable GEN-MAR-45-191226 (projet 41e350fb-…, ménage fictif Jules Maigret, client du jour du 19/12 : la mission a été générée après minuit). Dépôt d'un rapport PDF fictif (r3208/pdf/rapport-visite-amelio-fictif.pdf) puis « Recommencer » (le document déposé est supprimé) ; jamais « Suivant ». Emails remplacés à l'affichage (jules.maigret@exemple.fr).

Captures déjà faites, même écran (lot MEP 18/12, mission GEN-MAR-45-181226), à réutiliser :
- ../../mep-1812-pas-a-pas/10292210/01-ecran-du-rapport-informations-pre-remplies.png → 1. Comment commencer (rapport pré-rempli).
- ../../mep-1812-pas-a-pas/10292210/02-dates-de-visites-supplementaires.png et 03-fenetre-visite-intermediaire.png → 2. Enrichir le rapport, point 1.
- ../../mep-1812/10292210/1-visites-et-reportage-photographique.png → 2. point 2 (photos).
- ../../mep-1812-pas-a-pas/10292210/04-generer-et-envoi-au-menage.png → 2. point 3 (Générer).
- ../../mep-1812-pas-a-pas/10292210/05-apercu-rapport-cerfa.png et 06-apercu-rapport-page-de-garde.png → 3. Éléments générés / 4. Informations pré-remplies.
- ../../mep-1812/10292210/2-signature-signer-maintenant.png → 5. Processus de signature, point 2.
- ../../mep-1812-pas-a-pas/10292210/07-fin-de-mission-telecharger-le-zip.png → 6. Téléchargement des documents.
- Mise à jour préalable (1. Comment commencer : attestation de travaux, audit, plan de financement) : ../10292204/01-renseignements-1-2-synthese.png, 02-renseignements-2-2-postes-de-travaux.png, 03-plan-de-financement-generer-deposer-docs-transmis.png.

Nouvelles captures :
- 01-rapport-genere-case-envoi-cochee-grisee.png : ligne « Rapport de fin de prestation » (Générer / Déposer / Docs transmis), case « Envoyer par mail au ménage » cochée et grisée, message au ménage → 5. point 3 (rapport généré par Marius : envoi automatique).
- 02-rapport-depose-case-envoi-cochee-modifiable.png : rapport déposé (« Déposé », Consulter / Recommencer), case d'envoi devenue modifiable mais restée COCHÉE → 5. point 3 (rapport déposé manuellement).
- 03-confirmation-recommencer.png : confirmation « Êtes-vous sûr de vouloir recommencer la génération ou le dépôt du rapport… ? » → 5. point 3 (Recommencer) et section « Plan de financement modifié… », point 1.
- 04-apres-recommencer-case-cochee-grisee.png : retour à Générer / Déposer / Docs transmis, case de nouveau cochée et grisée → 5. point 3 (« la case repasse à l'état coché »).

Non couvert :
- Alerte « Plan de financement modifié après la génération du rapport » : non obtenue (même raison qu'au lot MEP 18/12 : il faudrait régénérer le plan définitif d'une mission dont le rapport est généré, donc rejouer des étapes qui envoient).
- 7. Dépôt selon votre situation : texte seul, pas d'écran dédié.

## Écarts article / écran
- Rapport déposé manuellement : la case d'envoi n'est PAS décochée par défaut sur l'écran actuel : elle reste cochée, seulement dégrisée (modifiable). Cliquer « Suivant » sans la décocher enverrait l'email au ménage.
- « Recommencer » demande une confirmation (Annuler / Valider).
- Pas de bouton « Signer le document » : c'est « Générer », qui ouvre la fenêtre de signature (« SIGNER MAINTENANT ») ; pas de « Déposer » pour factures et photos dans ce bloc (photos : « Ajouter un reportage photographique »), « Déposer » sert à déposer un rapport déjà signé (écarts déjà notés au lot 10292210).
