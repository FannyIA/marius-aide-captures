# 10291251 — À quoi ressemblent les emails envoyés par Marius aux ménages ?

Aucun email envoyé. Paramètres > Modèles > Email ne contient que le message de confirmation du formulaire (pas d'aperçu des emails de mission) : captures 01-04 = rendu local (fichier HTML hors application, script parcours-mar/lot5-mail/render.py) des gabarits MissionEmail.cshtml / BasicEmail.cshtml avec le Model d'emails DÉJÀ envoyés en base de test à des ménages fictifs (lecture SELECT). En-tête « De / À / Objet » ajouté pour la lisibilité (expéditeur hello@marius-renov.fr = appsettings « From »). Adresses et téléphones remplacés ; dans 04 le nom « Recette BAN3255 » est affiché « Arsene Lupin ». Captures 05-06 dans l'application (test.marius-renov.fr, compte +mar).

- 01-email-signature-rapport-fin-de-prestation.png : objet « Dossier MAR - <dossier> - … », en-tête (logo, accompagnateur, entreprise, email, téléphone, dossier, lien Récapitulatif), message, bouton « Signer le rapport… », pied de page → Structure 1 à 6, signature en ligne.
- 02-email-telechargement-rapport-audit.png : bouton « Télécharger le rapport d'audit énergétique » → Téléchargement de documents.
- 03-email-mandat-pret-pour-signature.png : « Référence Contrat » dans l'en-tête, bouton « Signer en ligne » → En-tête / Appel à l'action.
- 04-email-confirmation-formulaire.png : email de confirmation du formulaire (gabarit simple) → Pied de page (lien sécurisé).
- 05-message-personnalisable-avant-envoi.png : étape « Date de visite confirmée » : case « Envoyer par mail au ménage » et texte du message modifiable (non envoyé) → Contenu principal / Personnalisation.
- 06-historique-email-envoye-au-menage.png : historique : « Email "…" envoyé à M Emmett Brown » → traçabilité des envois.

## Écarts article / écran
- L'objet suit « Dossier <type> - <nom du dossier> - <titre> » ; la référence contrat s'affiche dans l'en-tête quand elle existe.
- Le pied de page a 3 blocs : « Des questions sur le document ? », « Ne partagez pas cet e-mail », « En savoir plus sur Marius Rénov' ? » ; un lien « Récapitulatif de la mission » (à mettre en favori) est ajouté.
