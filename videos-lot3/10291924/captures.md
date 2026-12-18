# 10291924 — Comment charger et transmettre un audit énergétique sur Marius ?

Environnement : test.marius-renov.fr (navigateur en français), compte fanny.marius31+mar, ménage fictif Arsene Lupin, missions jetables du banc GEN-MAR-13 à GEN-MAR-18-181226, générées pour ce lot. Choix, dates et types de restitution remplis à l'affichage seulement : ni « Suivant » ni « Finaliser l'étape » sur les écrans capturés. Seuls enregistrements : dépôt d'un PDF d'audit fictif (r3208/pdf/audit-fictif-v1.pdf) sur GEN-MAR-16 et ouverture de la lecture IA (données déjà extraites le 16/12, aucun crédit débité, fenêtre fermée par « Annuler »). Emails remplacés à l'affichage.

- 01-choix-du-parcours-d-audit.png : étape « Choix du parcours d'audit », les 3 options → 1. Choix du parcours d'audit.
- 02-choix-audit-realise-soi-meme.png : option « Vous faites vous-même l'audit… » sélectionnée → 1, option 3 (cas le plus fréquent).
- 03-date-du-releve-d-etat-des-lieux.png : « Date de relevé d'état des lieux » remplie (15/01/2027, 09:30, 2 heures, informations, intervenants) → 2.1 Relevé d'état des lieux.
- 04-date-de-releve-confirmee.png : « Date de relevé confirmée » (récapitulatif, case « Envoyer par mail au ménage » décochée) → 2.2 Notification au ménage.
- 05-notification-au-menage-message.png : case cochée à l'affichage, message pré-rédigé modifiable → 2.2 (envoi « paramétrable depuis l'interface »).
- 06-envoi-de-l-audit-vide.png : « Envoi de l'audit énergétique », zone de dépôt vide, « Suivant » grisé → 2.3 Dépôt de l'audit.
- 07-audit-depose-envoi-au-menage.png : audit déposé, bloc « Extraction automatique par IA », case « Envoyer par mail au ménage » + message → 2.3 (dépôt + envoi automatique au ménage).
- 08-lecture-ia-de-l-audit.png : fenêtre « Extraction des données » : PDF à gauche, champs pré-remplis (IA / valeur actuelle / à vérifier) → 2.3 (lecture IA, non décrite dans l'article).
- 09-lecture-ia-ajouter-a-la-mission.png : bas de la fenêtre (auditeur, scénario, champs non trouvés), bouton « Ajouter les données dans la mission » → 2.3 (lecture IA).
- 10-restitution-rv-physique.png : « Date de restitution de l'audit énergétique », type « RV Physique » (date, horaire, durée) → 2.4 Restitution, cas rendez-vous physique.
- 11-restitution-visio.png : type « RV Visio », champ « Lien pour la Visio » → 2.4, cas visio.
- 12-restitution-par-mail.png : type « Envoi par mail » : date et horaire, plus de durée ni d'informations complémentaires → 2.4, cas restitution par mail.
- 13-restitution-non-requise-audit-existant.png : « Date de restitution confirmée » quand le maître d'ouvrage dispose déjà d'un audit (« vous pouvez passer à l'étape suivante »), bouton « Finaliser l'étape » → 1, option 1 (aucun rendez-vous ni restitution) et fin de l'étape.

Non couvert : l'écran « Date de restitution confirmée » avec un vrai rendez-vous (il faudrait enregistrer la restitution par « Suivant », ce qui programme un rappel par email au ménage) ; le passage à l'étape suivante (« Finaliser l'étape »).

## Écarts article / écran
- Le relevé et sa confirmation sont deux écrans : on saisit la date puis « Suivant » ; la case d'envoi au ménage est sur l'écran suivant « Date de relevé confirmée », décochée par défaut. Champs non cités : « Informations complémentaires », « Intervenants » (obligatoire). L'écran rappelle que la date d'état des lieux doit figurer dans le rapport de fin de prestation.
- Dépôt : la case « Envoyer par mail au ménage » est COCHÉE par défaut dès qu'un audit est déposé (l'article dit « vous pouvez activer ») : à décocher pour ne pas prévenir le ménage. Format : pdf ou doc, 5 Mo maximum.
- Lecture IA (« Extraction automatique par IA », BETA) absente de l'article : « Extraire les données » ouvre une fenêtre de contrôle avant d'injecter les données dans la mission ; une extraction déjà faite est reprise sans débiter de crédit.
- Restitution : libellés « RV Physique », « RV Visio », « Envoi par mail » ; en visio, le champ « Lien pour la Visio » est obligatoire ; par mail, le champ « Informations complémentaires » disparaît aussi.
- Options 1 et 2 : quand le maître d'ouvrage dispose déjà d'un audit, les écrans de restitution se réduisent à un message « vous pouvez passer à l'étape suivante ».
- L'article numérote deux sous-parties « 3. » (Dépôt et Restitution).
- Le récapitulatif affiche l'heure au format anglais (« 3:00 PM ») et la durée en décimal (« 2.75 heures »), alors que le message au ménage dit « 15:00 » et « 2 heures et 45 minutes ».
