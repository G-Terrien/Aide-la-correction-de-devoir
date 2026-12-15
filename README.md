# Correction

Aide à la correction de devoirs : création du barème, tableau de saisie élèves × questions, statistiques de réussite par question et export PDF (une fiche par élève, 2 par page A4 paysage).

## Utilisation
Ouvrir `index.html` dans un navigateur — aucune installation.

1. **Devoir & barème** : titre, classe, note sur X, exercices et questions (numéro, dénomination, points), élèves.
2. **Saisie des notes** : tableau à double entrée ; case vide = absent ; navigation clavier ; totaux et taux de réussite en direct.
3. **Statistiques** : moyenne, extrêmes, réussite par question, histogramme des notes.
4. **Générer le PDF** : fiches individuelles imprimables.

## Fonctions avancées
- **Historique** : chaque devoir est sauvegardé automatiquement dans le navigateur (stockage local) ; sélecteur en haut, « Nouveau » / « Supprimer » ; onglet **Bilan de période** : réussite par critère à travers tous les devoirs + moyennes.
- **Options PDF** : 1/2/4 élèves par page, taille de police, cases à cocher (page stats, lignes à compléter « Réussite/À retravailler », remarques, trait de découpe).
- **Remarque individuelle** par élève (colonne dans le tableau de saisie), imprimée sur sa fiche.
- **Raccourcis de saisie** : `a` = absent, `m` = barème complet, Entrée = élève suivant, Ctrl+Entrée = question suivante, double-clic = barème, clic droit = absent ; bouton « abs. » = absent à tout le devoir.
- **Jeux de critères récurrents** : enregistrer/appliquer une palette de critères.
- **Classes** : enregistrer/importer une liste d'élèves, ou importer un CSV.
- **Statistiques par élève** : percentile, 3 critères les plus faibles, vue compétences (seuils réglables), moyenne (μ) sur l'histogramme.
- **Export CSV** du tableau de saisie : `Nom;Prénom;questions…` uniquement (sans colonnes Total/Note ni ligne de réussite), séparateur `;`, nombres à **point décimal** (0.5).
- **Import CSV** d'un devoir (bouton « Importer CSV » dans l'en-tête) : reconnaît le format exporté par l'application et reconstruit exercices, questions, critères, élèves et notes. Décimales acceptées au format point ou virgule ; le point-virgule (ou tabulation) est le seul séparateur de colonnes. Barème déduit du maximum de chaque colonne — à vérifier après import.
- **Thème sombre** (bouton ◐).
- **Menu « Fichiers ▾ »** : toutes les opérations de données regroupées (sauvegarde locale, export/import JSON, export/import CSV), avec indicateur du stockage local utilisé et alerte si l'espace approche sa limite.
- **Remarques auto** (option cochable dans Options PDF) : si l'élève n'a pas de remarque saisie, une remarque est générée à partir de ses critères (« Bien réussi : … À retravailler : … »).
- **Numéro de version** affiché en bas à gauche et dans le titre de l'onglet.
- **Bouton « Recalculer »** sur les écrans Statistiques et Bilan de période.
- **Bouton « Sauvegarde locale »** : sauvegarde immédiate du devoir dans le navigateur, avec message de confirmation ; une sauvegarde locale est aussi déclenchée aux exports JSON et CSV.
- **PDF** : cadre de fiche plus épais, en-têtes sans critère (nom de l'élève) sur fond noir, page de statistiques visuelle (blocs colorés, cartes par critère avec barres, histogramme). Les questions non traitées s'affichent « non fait ».
- **Découpage auto des fiches longues** (case « Découpage auto ») : si le tableau d'un élève dépasse la hauteur utile de la page, il est réparti sur 2 ou 3 colonnes dans sa fiche ; s'il est encore trop long, l'élève obtient ses propres pages et le tableau se scinde proprement page après page — aucun chevauchement.

Sauvegarde/chargement manuel du devoir en JSON également disponible.
