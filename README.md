# Correcteur — Aide à la correction de devoirs

Un petit outil simple pour corriger vos devoirs : vous entrez le barème, vous tapez les points de chaque élève, et l'outil calcule tout (notes, moyennes, taux de réussite par question) et imprime une fiche individuelle par élève.

**Aucune installation, aucun compte, aucune connexion internet nécessaire.**

---

## 🚀 Démarrer en 3 minutes

1. **Téléchargez le fichier `index.html`** (bouton « Code » puis « Download raw file », ou cliquez sur le fichier puis sur l'icône de téléchargement).
2. **Double-cliquez dessus** : il s'ouvre dans votre navigateur (Firefox, Chrome…), comme un site web.
3. Cliquez sur **« Exemple »** (en haut) pour voir un devoir complet avec des notes déjà saisies, et explorez.

⚠️ Ne faites pas « Enregistrer sous » depuis la page GitHub : cela enregistre le site de GitHub, pas l'outil !

---

## ✏️ Corriger un devoir, pas à pas

### 1. Créer le devoir (onglet « Devoir & barème »)

- Donnez un **titre** et une **classe**, et la note sur laquelle vous notez (sur 10, 20…).
- Créez vos **exercices** (« + Ajouter un exercice »), puis dans chaque exercice vos **questions** : numéro (A1, B2…), dénomination/critère (Calcul, Dérivation…) et **points**. L'outil vérifie que le total des points correspond à la note visée.
- Ajoutez vos **élèves** un par un, en collant une liste complète, ou en important une classe enregistrée.

### 2. Entrer les notes (onglet « Saisie des notes »)

Un tableau : une ligne par élève, une colonne par question. Cliquez sur une case et tapez les points.

- **Entrée** = passer à l'élève suivant ; flèches = se déplacer ; **double-clic** = tous les points ; **clic droit** = non fait ; **a** = non fait ; **m** = tous les points.
- Une case vide = **non fait** (affichée en jaune).
- Impossible de mettre plus que le barème de la question.
- La **note de chaque élève** se met à jour en direct dans les colonnes Total / Note (figées à droite).
- La colonne **Remarque** permet d'écrire un commentaire qui sera imprimé sur la fiche de l'élève.
- Le bouton **NF** en fin de ligne marque un élève non fait à tout le devoir.

### 3. Analyser (onglet « Statistiques »)

Moyenne de la classe, notes extrêmes, taux de réussite **par critère** et par question, répartition des notes (histogramme), et un tableau par élève : sa position dans la classe et ses critères les plus faibles.

### 4. Imprimer les fiches (bouton « Générer le PDF »)

Une fiche par élève : détail du barème, points obtenus, lignes « Réussite : / À retravailler : » à remplir par l'élève, et sa note. La fenêtre d'impression s'ouvre : choisissez « Enregistrer au format PDF » ou imprimez directement. Par défaut 2 fiches par page A4 paysage, à découper (trait de découpe inclus).

**Options PDF ▾** : 1, 2 ou 4 élèves par page · portrait ou paysage · marges et taille de police · page de statistiques de la classe · remarques individuelles ou **remarques automatiques** (générées d'après les points faibles de l'élève) · découpage automatique des devoirs longs sur plusieurs colonnes ou pages.

---

## 💾 OÙ SONT MES DONNÉES ? (important)

**Tout reste dans le navigateur de votre ordinateur** (« stockage local »). Rien n'est envoyé sur internet, rien n'est stocké sur GitHub ou dans un cloud : l'outil fonctionne totalement hors ligne. Conséquences à connaître :

- Vos devoirs sont **enregistrés automatiquement** et retrouvés à la réouverture ; le bouton « **Sauvegarde locale** » force un enregistrement immédiat (message de confirmation).
- **Les données sont liées au navigateur ET à l'ordinateur** utilisés : pas retrouvées depuis un autre PC, ni depuis un autre navigateur. Le menu « Fichiers ▾ » affiche l'espace utilisé (limite ~5 Mo, soit des années de devoirs).
- **Pour transférer un devoir** sur un autre ordinateur : « Fichiers ▾ → Sauvegarder en JSON » (un petit fichier copié sur clé USB), puis « Charger un JSON » sur l'autre machine. Le JSON est aussi votre **sauvegarde de sécurité** : pensez à en faire de temps en temps.
- Les noms d'élèves ne quittent jamais votre ordinateur ; si vous publiez l'outil, publiez uniquement le fichier `index.html`, jamais vos exports JSON/CSV.

---

## 📁 Menu « Fichiers ▾ »

| Action | À quoi ça sert |
|---|---|
| **Sauvegarde locale** | Enregistre immédiatement dans le navigateur (confirmé par un message) |
| **Sauvegarder en JSON** | Crée un fichier de sauvegarde du devoir (clé USB, autre ordinateur…) |
| **Charger un JSON** | Rouvre un devoir sauvegardé |
| **Exporter en CSV** | Tableau des notes ouvert dans Excel / LibreOffice |
| **Importer un CSV** | Reconstruit un devoir complet depuis un CSV exporté par l'outil |

---

## 🧰 Fonctions utiles

- **Historique des devoirs** : menu déroulant en haut + « Nouveau » / « Supprimer » ; l'onglet **« Bilan de période »** compare les critères à travers tous vos devoirs.
- **Vos critères récurrents** : enregistrez une fois vos critères habituels (Dérivation, Récurrence…) et réappliquez-les en un clic à chaque nouveau devoir.
- **Vos classes** : enregistrez une liste d'élèves et réimportez-la pour chaque devoir.
- **Raccourcis pour modifier les seuils** : dans Statistiques, les seuils « maîtrisé / fragile » sont réglables.
- **Thème sombre** : bouton ◐ en haut à droite.
- **Recalculer** : bouton sur les écrans Statistiques et Bilan.
- Le numéro de **version** s'affiche en bas à gauche — utile pour vérifier que vous avez la dernière version.

## 🔄 Mettre à jour l'outil

Retéléchargez `index.html` et remplacez l'ancien fichier : vos devoirs enregistrés dans le navigateur sont conservés. Comparez le numéro de version en bas à gauche.
