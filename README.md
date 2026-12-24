Suivi de travaux — Topographie (Suivi_TRVX)

Bienvenue sur l'outil de suivi des travaux du service Topographie. Cette application web permet à chaque collaborateur de saisir ses interventions quotidiennes et de consulter automatiquement les statistiques individuelles et du service, avec toutes les durées affichées au format HH:mm.

🌐 Accéder au tableau de bord

Ouvrez l'adresse suivante dans votre navigateur (PC, tablette ou téléphone) :

👉 https://coeurloic-sys.github.io/Suivi_TRVX/

🧭 Comment utiliser l'application (guide collaborateurs)

1. Choisir sa vue (Service ou Individuelle)

En haut à droite de la page, utilisez le menu déroulant pour filtrer l'affichage :

Vue générale (Service) : regroupe l'activité de toute l'équipe.

Nom d'un collaborateur : affiche uniquement ses interventions et son tableau de bord personnel.

2. Saisir une intervention

Cliquez sur l'onglet Saisie des affaires.

Renseignez les champs :

Date (calendrier intégré).

Collaborateur (votre nom).

N° Dossier / Chantier et Client / Commune.

Affaire : choisissez parmi les 11 types de levés topographiques ou les 3 affaires générales (Entretien matériel, Administratif, DT/DICT).

Statut : À faire, En cours, Terminé ou En attente.

Horaires : sélectionnez la plage de 07:30 à 18:00 (par tranches de 15 minutes).

Temps détaillés (HH:mm) : Temps terrain, Temps bureau / DAO et Déplacement véhicule.

Cliquez sur Enregistrer & Synchroniser sur GitHub.

Astuce : Le Temps total et les synthèses du tableau de bord se recalculent automatiquement à chaque saisie.

3. Lire le Tableau de bord

L'onglet Tableau de bord présente :

Les 6 indicateurs clés (nombre d'interventions, temps terrain, bureau/DAO, véhicule, total global et moyenne).

Deux tableaux séparés pour distinguer les Levés topographiques des Affaires générales.

La Synthèse par Numéro de dossier.

Un graphique de répartition du temps total.

🔄 Synchronisation automatique (première configuration sur un poste)

Pour que vos saisies soient enregistrées directement dans le dépôt partagé (data.json) :

Cliquez sur le bouton ⚙️ Synchro GitHub en haut à droite de l'application.

Vérifiez que le dépôt est bien coeurloic-sys/Suivi_TRVX et la branche main.

Collez le Token GitHub fourni par le responsable du service (permission Contents : Read and write).

Cliquez sur Enregistrer.

Le token reste stocké uniquement dans votre navigateur (localStorage).

Pour voir les dernières saisies ajoutées par vos collègues, cliquez sur ↻ Actualiser (en haut à droite) ou rechargez la page.

📂 Fichiers du dépôt

index.html : l'application web complète (tableau de bord, formulaire de saisie et synchronisation GitHub).

data.json : la base de données centrale contenant la liste des collaborateurs et toutes les interventions.

README.md : le présent guide d'utilisation.

🛟 En cas de problème

Les données ne se sauvegardent pas : vérifiez que votre token GitHub est bien renseigné dans ⚙️ Synchro GitHub et qu'il dispose du droit Contents: Read and write sur Suivi_TRVX.

Les dernières modifications d'un collègue n'apparaissent pas : cliquez sur ↻ Actualiser ou attendez ~1 minute que GitHub Pages termine sa mise à jour.
