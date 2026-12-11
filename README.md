# Suidepro — Suivi de production

Application de suivi de plusieurs lignes de production par listes de tâches, en trois onglets : **Production**, **Social**, **À faire**.
Tout tient dans `index.html`. Les données sont stockées dans le navigateur (IndexedDB) et restent après un redémarrage du PC.

## Utilisation rapide
- **Nouvelle liste** : bouton en haut (ou `Alt+N`). Cliquer sur le titre pour le renommer.
- **Ajouter une tâche** : taper dans le champ de la liste puis `Entrée` (le champ reste actif pour enchaîner).
  `!` en début de texte = importante, `!!` = urgente.
- **Priorité** : clic sur la pastille ronde (normale → importante → urgente).
- **Réorganiser** : glisser une tâche (dans sa liste ou vers une autre), glisser une liste par son en-tête.
  Déposer une liste sur un onglet la déplace dans cet onglet.
- **Trier par priorité** : icône ⇅ de la liste.
- **Terminer** : cocher. Les tâches terminées descendent dans « Terminées (n) », repliable, avec « Effacer ».
- **Supprimer** : icône corbeille (liste) ou ✕ (tâche). Toujours annulable quelques secondes (ou `Ctrl+Z`).
- **Onglets** : `Ctrl+1`, `Ctrl+2`, `Ctrl+3`.
- **Guide** : les astuces principales sont affichées en fond d'écran ; le guide complet s'ouvre avec le bouton « Guide » ou `F1`.
- **Thème** : bouton soleil / lune pour passer du thème clair au thème sombre (mémorisé).
- **Date et rappel** : icône calendrier au survol d'une tâche (raccourcis Aujourd'hui / Demain / Lundi / +1 semaine, heure facultative, rappel de « à l'heure » à « 1 semaine avant » ; sans heure, le rappel se base sur 8h00).
- **Cloche** : compte les rappels arrivés et liste toutes les échéances de tous les onglets (rappels, en retard, aujourd'hui, demain, 7 jours, plus tard). « Vu » arrête un rappel ; un clic sur un élément ouvre la tâche.
- **Bulles des onglets** : rouge = urgentes, orange = importantes, gris = normales (tâches en cours).
- **Options** (roue dentée) : notifications Windows (activables / désactivables), thème, astuces en fond d'écran, Sauvegarder / Restaurer (fichier `.json`).
- **Zoom** : loupe dans l'en-tête = mode zoom (150 %) en un clic ; `−` / `+`, `Ctrl +` / `Ctrl −` / `Ctrl 0` ou Ctrl + molette (70 à 200 %).
- **Mode sidebar** : bouton à côté du zoom. Suidepro se range sur un bord de l'écran (gauche ou droite, bouton ⇄) et affiche une liste à la fois (flèches ‹ › ou ← →). L'affichage passe aussi tout seul en une colonne quand la fenêtre est étroite. Version installée : la fenêtre se redimensionne ; dans un onglet : une petite fenêtre s'ouvre (autoriser les pop-up si besoin).
- **Notes** : icône note au survol d'une tâche (Maj+Entrée pour aller à la ligne).
- **Rappel précis** : dans la fenêtre date, « Date et heure précises… » (possible même sans date d'échéance).
- **Terminer une colonne** : bouton en bas de chaque colonne (ou déposer la colonne sur l'onglet « Terminé »). Elle disparaît du tableau mais reste dans l'onglet **Terminé** (`Ctrl+4`) avec toutes ses cases cochées ou non, ses notes et ses dates : recherche, filtre par onglet, rouvrir, imprimer, supprimer.
- **Imprimer** : icône imprimante d'une liste, ou `Ctrl+P` pour tout l'onglet.
- **Mots rapides** : à activer par onglet dans Options. Glisser un mot dans une liste crée une tâche qui commence par ce mot ; sur une tâche ou un titre, il s'ajoute au texte ; un clic l'insère dans le champ en cours.
- Les notifications Windows ne fonctionnent que sur la version en ligne / installée (pas en ouvrant le fichier en local).

## Utilisation locale
Double-cliquer sur `index.html`. (L'installation en application nécessite de passer par GitHub Pages, voir ci-dessous.)

> Les données sont liées à l'adresse de la page : la version locale (`file://`) et la version GitHub Pages ont chacune leurs propres données.
> Utilisez « Sauvegarder » / « Restaurer » pour passer de l'une à l'autre.

## Mise en ligne sur GitHub Pages (PWA installable)
1. Créer un dépôt sur GitHub et y déposer tous les fichiers de ce dossier (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`).
2. Dans le dépôt : **Settings → Pages → Branch : `main` / `(root)` → Save**.
3. Ouvrir l'adresse donnée (`https://<utilisateur>.github.io/<depot>/`) dans Chrome ou Edge.
4. Cliquer sur l'icône **Installer** dans la barre d'adresse : l'application apparaît avec son icône dans le menu Démarrer et fonctionne hors ligne.

Lors d'une mise à jour d'`index.html`, changer `VERSION` dans `sw.js`.
