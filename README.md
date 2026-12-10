# Ligue ZEI — appli de la ligue sportive AEFE-UNSS Europe ibérique

Version publique de l'appli, consultable par tous sans compte.

## Contenu

- `index.html` : l'appli complète (accueil, événements, démarches d'inscription, établissements affiliés, commission, COPIL), en français, espagnol et portugais.
- `dossiers/` : dossiers de candidature des événements (PDF).
- `tutoriel-affiliation-unss-2026-2027.pdf` : tutoriel d'affiliation UNSS.
- Icônes, motifs et `manifest.webmanifest` : affichage et installation sur téléphone.

## Fonctionnement

- Les données (événements, établissements, commission, news) sont intégrées au fichier `index.html`. Pour les mettre à jour, il faut remplacer ce fichier par une nouvelle version.
- Le bulletin d'adhésion se remplit en ligne, se télécharge en PDF et s'envoie par mail à l'IRF (irf.zei@lfb.es) et à l'EF2D EPS (seloua.kerbout@aefe.fr), avec copie à la direction de l'établissement.
- Les inscriptions aux événements ouvrent un mail prêt, adressé aux mêmes destinataires.

## Mise en ligne avec GitHub Pages

1. Créer un dépôt public (par exemple `ligue-zei`).
2. « Add file » › « Upload files » : glisser tout le contenu de ce dossier (fichiers et dossier `dossiers`), puis « Commit changes ».
3. « Settings » › « Pages » › « Branch : main » et dossier « / (root) » › « Save ».
4. Après une ou deux minutes, l'appli est en ligne à l'adresse `https://<nom-du-compte>.github.io/ligue-zei/`.
