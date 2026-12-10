# Sujet_Greentech_S3

Rapport Power BI sur la performance énergétique des logements (DPE) en Nouvelle-Aquitaine, en Haute-Vienne et à Arnac-la-Poste, réalisé pour le client Enedis. Projet SD2 Reporting 2026, IUT Lumière Lyon 2.

## Liens

- Application Power BI Online : *à compléter*
- Maquette Figma : *à compléter* (sources dans `maquette/`)
- Vidéo de démonstration (YouTube, privée) : *à compléter*

## Chiffres clés (logements existants)

| Territoire | DPE réalisés | Passoires (F et G) | Facture énergie moyenne |
|---|---|---|---|
| Nouvelle-Aquitaine | 1 332 388 | 8,7 % | 1 880 € par an |
| Haute-Vienne | 94 877 | 11,8 % | 2 011 € par an |
| Arnac-la-Poste | 113 | 27,4 % | 2 654 € par an |

## Ouvrir le rapport

1. Ouvrir `powerbi/GreenTech_DPE.pbix` dans Power BI Desktop (ou `powerbi/GreenTech_DPE.pbip`, la version en fichiers texte).
2. Mettre à jour le paramètre `DossierDonnees` avec le chemin du dossier `data/` sur votre ordinateur : Transformer les données > Gérer les paramètres. Le chemin enregistré est celui de l'ordinateur où le rapport a été créé.
3. Cliquer sur **Actualiser**.

## Contenu du dépôt

| Dossier | Contenu |
|---|---|
| `data/` | les 4 fichiers CSV utilisés par le rapport |
| `powerbi/` | le rapport : `GreenTech_DPE.pbix` et le projet `GreenTech_DPE.pbip` (modèle au format TMDL) |
| `maquette/` | maquette HTML à importer dans Figma, charte graphique et une image par page |
| `docs/` | documentation technique et fonctionnelle (PDF et Markdown), schéma du modèle, export de l'Analyseur de performances, planning, script de la vidéo, suivi du cahier des charges |

## Fonctionnalités

- **Standard** : import des CSV, nettoyage Power Query (doublons, valeurs manquantes, erreurs, valeurs aberrantes), mesures DAX, visuels variés, filtres, thème, navigation.
- **Intermédiaire** : modèle en constellation (3 tables de faits, 6 dimensions), carte interactive des communes, filtre hiérarchique Région > Département > Commune, charte graphique et boutons de navigation.
- **Expert** : comparateur de deux communes, 3 rôles de sécurité (RLS statique et dynamique), diagnostic avec l'Analyseur de performances.

## Équipe

| Membre | Rôles tenus |
|---|---|
| Prénom 1 | chef de projet, UX/UI, data analyst |
| Prénom 2 | chef de projet, UX/UI, data analyst |
| Prénom 3 | chef de projet, UX/UI, data analyst |

## Sources

ADEME, DPE des logements existants et neufs (Licence Ouverte), données au 21/10/2026. Référentiel des communes INSEE/IGN.
