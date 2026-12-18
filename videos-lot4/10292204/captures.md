# 10292204 — Gestion de la fin de prestation – Étape 1 : Génération des documents

Environnement : test.marius-renov.fr (navigateur en français), compte fanny.marius31+mar, ménage fictif Arsene Lupin, missions jetables du banc GEN-MAR-36/37/38/39/41/42/43/44-181226, générées pour ce lot. Aucun « Suivant » ni « Envoyer et continuer ». Plan de financement : « Générer » puis « Valider » dans la fenêtre de signature (document créé, statut « Prêt pour l'envoi », aucun email), puis « Recommencer » (document supprimé). Attestations : fenêtres ouvertes puis « Annuler ». Visite de fin : date saisie à l'affichage, non enregistrée. Mandataire coché à l'affichage puis décoché. Emails remplacés à l'affichage, y compris le « Mèl » dans l'image du Cerfa (capture 04).

- 01-renseignements-1-2-synthese.png : « Renseignements 1/2 » (synthèse de l'audit, référence MPR, situation avant / après travaux, frais) → 1. Attestation de travaux, première page.
- 02-renseignements-2-2-postes-de-travaux.png : « Renseignements 2/2 » (dépôt des factures analysées par IA, poste de travaux, entreprise, montants HT/TTC, descriptif, documents) → 1. seconde page (postes et montants).
- 03-plan-de-financement-generer-deposer-docs-transmis.png : écran « Plan de financement - Travaux exécutés », ligne « Cerfa : plan de financement » (Générer / Déposer / Docs transmis) → 2. Plan de financement définitif.
- 04-fenetre-signature-cerfa-plan-de-financement.png : fenêtre « Signature Plan de financement - Propriétaire occupant », Cerfa n°13 460*03 pré-rempli (Annuler / Télécharger / Valider) → 2. Générer.
- 05-plan-de-financement-pret-pour-l-envoi.png : après Valider : « Prêt pour l'envoi », « généré via Marius le … », bouton « Recommencer » → 2. (Recommencer pour remplacer).
- 06-bouton-envoyer-et-continuer.png : bas de page, « Suivant » devenu « Envoyer et continuer » → 2. (le ménage reçoit un mail à ce clic).
- 07-signature-des-formulaires.png : « Signature des formulaires » : Attestation de travaux - facture (choix du modèle après / avant 09.2026) et Attestation CEE, chacune Générer / Déposer / Docs transmis → 3. Documents complémentaires.
- 08-attestation-de-travaux-signer-maintenant.png : fenêtre « Signature Attestation de travaux - facture », Cerfa pré-rempli, bouton « SIGNER MAINTENANT » → 3. (signez votre partie).
- 09-attestation-cee-numero-de-dossier.png : fenêtre « Signature Attestation CEE », champ « Numero Dossier (facultatif) » et « TERMINER » → 3. (numéro de dossier MPR).
- 10-date-de-visite-de-fin-de-prestation.png : « Date de visite de fin de prestation » (date, horaire, durée, informations, intervenants, rappels) → 4. Planification.
- 11-date-de-visite-confirmee-case-decochee.png : « Date de visite de fin de prestation confirmée » (récapitulatif, rappels, case « Envoyer par mail au ménage » décochée) → 4. (communication au ménage).
- 12-facture-de-solde.png : « Facture de solde - prestation MAR » (Déposer le fichier / Documents transmis) → 5. facture de solde.
- 13-paiement-sur-un-compte-tiers-rib.png : « Paiement sur un compte tiers » : case mandataire, « RIB du ménage ou du mandataire » → 5. RIB.
- 14-mandataire-active-generer-la-procuration.png : mandataire coché : champs du mandataire, « Suivant » devient « Générer » (procuration) → 5. mandataire financier.

Non couvert :
- « Déposer » un Cerfa de plan de financement déjà signé (variante sans demande de signature) : non rejoué, seul le bouton est visible (03).
- Signature effective de l'attestation de travaux et envoi des attestations : signer puis valider la page envoie les documents au ménage.
- Message au ménage de la visite confirmée : sur la mission du banc la case d'envoi est décochée et grisée (non modifiable), le message n'apparaît pas.

## Écarts article / écran
- Les « deux pages » de l'attestation de travaux sont les écrans « Renseignements 1/2 » (synthèse de l'audit) et « Renseignements 2/2 » (postes, factures analysées par IA), qui alimentent aussi le plan de financement et les formulaires Éco-PTZ.
- Plan de financement : « Générer » ouvre une fenêtre de signature avec « Valider » ; ce n'est qu'ensuite que le bouton de page devient « Envoyer et continuer ». « Recommencer » remet la ligne à zéro sans confirmation.
- Le plan généré sur la mission du banc indique 0 € d'aides (la mission n'a pas d'aide saisie) : à compléter à « Suivi des demandes d'aides » avant de générer.
- Attestation de travaux : deux modèles (« après 09.2026 » / « avant 09.2026 ») à choisir, non mentionnés. Le Cerfa est « Attestation de travaux (factures) ».
- Attestation CEE : le numéro de dossier se saisit dans la fenêtre de signature (« Numero Dossier », facultatif), pas sur la page.
- Visite de fin : le récapitulatif affiche l'heure au format anglais (« 4:00 PM ») et la durée en décimal (« 1.75 heures ») ; pas de « messagerie intégrée » sur cet écran, seulement la case « Envoyer par mail au ménage ».
- RIB et mandataire sont sur un écran à part, « Paiement sur un compte tiers » ; avec mandataire, le bouton « Suivant » devient « Générer ».
- Le titre de l'article colle deux intitulés : « Organisation du rendez-vous4. Planification ».
