# 9805501 — Qualifier les ménages avec le formulaire intégré

Environnement : test.marius-renov.fr (navigateur en français, fenêtre 1440×900), compte fanny.marius31+mar. Ménages fictifs uniquement ; adresses email remplacées à l'affichage par des adresses d'exemple (prenom.nom@exemple.fr, contact@accompagnateur-exemple.fr), téléphones portables par 0612345678. Formulaire public /client-form/<id du compte +mar> rempli avec le ménage fictif Arsene Lupin (adresse arsene.lupin@exemple.fr saisie), JAMAIS envoyé : la soumission envoie un email de confirmation au ménage (ExternalClientForm), donc arrêt avant « Envoyer le formulaire » (aucune requête d'envoi observée). Demande consultée : formulaire de recette « Recette BAN3255 » (fictif) ; fenêtre « Convertir en mission » fermée sans choisir.

- 01-parametres-profil-lien-et-code-du-formulaire.png : Paramètres > Profil : « Votre formulaire de contact », code HTML (iframe) et lien, boutons Copier → Accéder au formulaire.
- 02-formulaire-renseignements-du-menage.png : en-tête au nom de l'entreprise, Renseignements du ménage (nom, email, téléphone, adresse fiscale) → Contenu 1.
- 03-historique-des-aides.png : « Obtention d'une aide dans les 5 dernières années » (EcoPTZ, PTZ, ANAH, MaPrimeRénov…) → Historique des aides.
- 04-formulaire-renseignements-du-projet.png : occupants, revenus, adresse du bien, statut, usage, type, année, surface, niveaux, classe énergétique → Contenu 2.
- 05-sections-optionnelles-etat-et-projet.png : sections dépliables « Etat général du logement » (chauffage, ECS, isolation, menuiseries, postes de travaux) et « Caractéristiques du projet » (objectifs, stade, financement, « Comment vous nous avez connu ? ») → Contenu 3 et 4.
- 06-pieces-a-joindre-et-consentement.png : pièces à joindre, consentement RGPD, « Envoyer le formulaire » (non cliqué) → Informations supplémentaires.
- 07-mes-demandes.png : Demandes : demandes à traiter, archivées, validées en mission → Réception et gestion.
- 08-consulter-une-demande.png : consultation d'une demande : informations, fiche client rattachée, champs modifiables → Consulter / modifier.
- 09-boutons-convertir-ou-archiver.png : « Gestion du Formulaire » : Convertir en mission / Archiver → Transformer ou archiver.
- 10-convertir-en-mission-choix-du-type.png : choix du type de mission à la conversion → Transformer en mission MAR / Audit.

Non couvert :
- Message de confirmation après envoi et email de confirmation au ménage (l'envoi crée un email) ; rendu de cet email : voir 10291251/04-email-confirmation-formulaire.png.
- Dépôt de pièces dans le formulaire public (non fait).

## Écarts article / écran
- La « source de connaissance » est un champ libre « Comment vous nous avez connu ? » dans Caractéristiques du projet.
- Les sections optionnelles sont « Etat général du logement » et « Caractéristiques du projet » (repliées) ; un bandeau précise qu'elles peuvent être renseignées par l'accompagnateur.
- La conversion propose tous les types de mission (Audit, MPR, MPA, MPLD, Audit-EcoPTZ), pas seulement MAR / Audit.
