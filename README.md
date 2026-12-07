# BestLife

Ton journal de quêtes : une appli installée sur ton téléphone, qui marche sans connexion. Tes données ne quittent jamais le téléphone.

Version actuelle : **5.1**. Le numéro de la version installée est en bas de l'onglet **Plus**.

---

## Mettre l'appli à jour depuis le navigateur

À faire chaque fois que Claude te donne une nouvelle version (un fichier zip).

### Sur l'ordinateur (le plus simple)

1. **Dézippe** le fichier reçu. Tu obtiens un dossier `bestlife-app`.
2. Ouvre ton dépôt sur GitHub : `https://github.com/TON-PSEUDO/bestlife`
3. Clique sur **Add file**, puis **Upload files**.
4. **Glisse tous les fichiers** du dossier dans la page. Ne glisse pas le dossier lui-même, ni le zip.
   Les fichiers qui portent le même nom sont remplacés automatiquement. Pas besoin de supprimer les anciens.
5. En bas, clique sur le bouton vert **Commit changes**.
6. Attends **1 à 2 minutes**, le temps que GitHub publie la nouvelle version.
   Pour vérifier : onglet **Actions** du dépôt. Quand la dernière ligne a une coche verte, c'est en ligne.

### Sur le téléphone

7. Ouvre l'appli **depuis son icône**, avec internet.
8. Un bandeau violet « **Nouvelle version disponible** » apparaît en haut. Touche **Mettre à jour**.
9. Vérifie dans **Plus**, tout en bas, que le numéro de version a changé.

Si le bandeau n'apparaît pas : ferme complètement l'appli (balaye-la hors de la liste des applis ouvertes), attends quelques secondes et rouvre-la. Recommence une ou deux fois si besoin.

### Depuis le téléphone, sans ordinateur

C'est possible, mais moins pratique :
1. Dézippe le fichier dans l'app Fichiers (iPhone : touche le zip ; Android : appli Fichiers, puis Extraire).
2. Ouvre `github.com` dans le navigateur, connecte-toi et va dans ton dépôt `bestlife`.
3. **Add file**, puis **Upload files**, puis « choose your files » : sélectionne tous les fichiers du dossier.
4. **Commit changes**, puis continue à l'étape 6 ci-dessus.

---

## Les 3 règles pour ne jamais perdre tes données

1. **Ne change jamais l'adresse de l'appli**. Ne renomme pas le dépôt et ne change pas ton pseudo GitHub. Les données sont liées à l'adresse `https://TON-PSEUDO.github.io/bestlife/`.
2. **Ne supprime pas** l'icône de l'appli sans avoir fait une copie de secours. Sur iPhone, supprimer l'icône efface ses données.
3. Fais une **copie de secours** de temps en temps : Plus, Sauvegarde, Exporter une copie. L'appli te le rappelle toutes les 2 semaines.

Une mise à jour ne touche jamais tes données. Chaque nouvelle version sait convertir les données des versions précédentes.

---

## Restaurer une copie de secours

Ouvre l'appli **depuis son icône**, puis Plus, Sauvegarde, **Importer une copie**. Choisis le fichier ou colle le texte, puis **Importer**.
Une copie d'une ancienne version marche aussi : elle est convertie automatiquement.

---

## Première installation (pour mémoire)

1. Dépôt GitHub public `bestlife` avec tous ces fichiers.
2. Settings, Pages, Branch `main` et `/ (root)`, Save.
3. Sur le téléphone, ouvre `https://TON-PSEUDO.github.io/bestlife/` :
   - iPhone : Safari, Partager, puis « Sur l'écran d'accueil » ;
   - Android : Chrome, menu ⋮, puis « Installer l'application ».

---

## Rappels des rendez-vous

Une appli installée depuis le navigateur ne peut pas programmer de notifications toute seule. C'est donc le calendrier du téléphone qui s'en charge :
1. Dans **Plus**, section Rendez-vous, choisis l'heure du rappel, puis touche **Ajouter au calendrier**.
2. **iPhone** : « Enregistrer dans Fichiers », puis dans l'app Fichiers, touche le fichier et choisis « Tout ajouter ».
3. **Android** : ouvre le fichier avec ton calendrier. Avec Google Agenda, importe-le sur calendar.google.com (Paramètres, Importer).

À refaire après avoir ajouté ou modifié des rendez-vous. Supprime d'abord les anciens rendez-vous BestLife du calendrier pour éviter les doublons.

---

## Nouveautés de la 5.1

- **Rendez-vous à toucher** dans « Rendez-vous du jour » : sans étape, un toucher le valide (animation) et il disparaît jusqu'à la prochaine fois. Une erreur ? « Fait aujourd'hui » juste en dessous : touche-le pour l'annuler.
- **Étapes dans les rendez-vous** (Plus › Rendez-vous, une par ligne) : le rendez-vous s'ouvre pour cocher les étapes, et il est validé à la dernière.
- **Jours qui changent d'une semaine à l'autre** : dans le calendrier « Bientôt », touche un jour puis « Pas ce jour » pour retirer un rendez-vous, ou « + Ajouter un rendez-vous ce jour-là » pour en ajouter un. Les jours habituels ne bougent pas. Un rendez-vous peut aussi n'avoir aucun jour habituel : tu le places au fur et à mesure.
- **« + Ajouter »** à côté de « Rendez-vous du jour » : pour un rendez-vous pas prévu aujourd'hui que tu fais quand même.
- Ces ajustements sont aussi repris dans le fichier pour le calendrier du téléphone (à réexporter).

## Nouveautés de la 5.0

- **Durée estimée** sur chaque étape : 15 min, 30 min, 1 h ou 2 h+. Touche la durée d'une étape pour la changer. Les étapes existantes reçoivent une durée selon leur couleur (vert 15 min, jaune 30 min, orange 1 h, rouge 2 h+), à ajuster.
- **« J'ai : 15 min / 30 min / 1 h / 2 h+ »** sur « Ce soir » : seules les quêtes dont la prochaine étape tient dans ce temps restent affichées. Le choix est oublié le lendemain.
- **Ton année** (onglet Héros) : une case par jour sur 12 mois, plus elle est foncée, plus tu as fait de sessions.
- **Progression** (onglet Héros) : la courbe d'XP de tes 4 compétences principales sur 12 semaines.
- **17 succès** à débloquer, avec leur progression : premières étapes et quêtes, quête épique, séries de semaines, niveaux, peinture, menuiserie, escalade, copie de secours…
- **Recherche et filtres** dans l'onglet Quêtes : par nom (y compris le nom des étapes), par domaine et par couleur.

## Nouveautés de la 4.4

- Bouton retour d'Android : depuis n'importe quel onglet (Quêtes, Courses, Héros, Plus) sans fiche ouverte, il ramène à Aujourd'hui. Depuis Aujourd'hui, il quitte l'appli.

## Nouveautés de la 4.3

- Le nom d'une étape se modifie en le touchant, dans les quêtes comme dans les modèles.
- La poignée pour changer l'ordre des étapes est maintenant à gauche, avant la couleur de difficulté.
- Bouton retour d'Android : il ferme la fiche ouverte au lieu de quitter l'appli. Pendant une création (quête, modèle ou rendez-vous), il l'annule. Pendant une modification, il remet tout comme avant.

## Nouveautés de la 4.2

- En modifiant une quête ou un modèle : le bouton du bas **Sauvegarder les modifications** enregistre, la croix (ou « Annuler ») remet tout comme avant.
- Pour changer l'icône d'une quête ou d'un modèle, touche l'icône en haut de la fiche : toutes les icônes s'affichent, il suffit d'en choisir une.

## Nouveautés de la 4.1

- Jours du mois affichés 01, 02… 31. Pour un rendez-vous annuel, la liste des jours s'adapte au mois choisi (29 jours en février).
- « Une fois par semaine, mois ou an » : on choisit la date de première apparition. La période se répète ensuite à partir de cette date.
- Nouveau réglage dans Plus : le nombre de quêtes en avant (de 1 à 6). L'objectif de sessions par semaine est mieux expliqué.
- Une quête sans étape (par exemple une idée notée en 10 secondes) se valide d'un seul « Fait ».
- L'ordre des étapes se change en glissant la poignée ⠿ à droite de chaque étape.

## Nouveautés de la 4.0

- Création de quête : la croix annule, le bouton du bas **Sauvegarder la quête** enregistre. On peut partir d'un modèle directement dans cette fiche. Même chose pour les modèles.
- Une quête se termine toute seule quand sa dernière étape est cochée, avec une animation, et part dans les quêtes terminées.
- Feu d'artifice à chaque étape, préparatif ou rendez-vous coché. Il ne bloque jamais l'écran.
- L'onglet « Backlog » s'appelle maintenant « En attente ».
- Le choix du domaine est une vraie liste (la liste de suggestions ne s'ouvrait pas sur iPhone), avec « + Nouveau domaine… ».
- Nouveaux domaines avec icône : Ménage (balai), Mariage (alliances), Association (groupe).
- Rendez-vous : certains jours de la semaine, chaque mois à une date (ou le dernier jour du mois), chaque année à une date, une fois par semaine, mois ou an (le jour que tu veux : il reste affiché jusqu'à ce que tu le coches, puis revient à la période suivante), ou une seule fois.
- Calendrier « Bientôt » sur l'écran Aujourd'hui : les 3 prochaines semaines, touche un jour pour voir ses rendez-vous.
- Rappels des rendez-vous via le calendrier du téléphone (voir plus haut).

## Nouveautés de la 3.0

- Une icône par domaine, choisie automatiquement ou à la main.
- 4 couleurs de difficulté pour les quêtes et chaque étape : vert, jaune, orange, rouge.
- « Ce soir » trie les quêtes de la plus simple à la plus dure.
- L'XP dépend de la difficulté.
