# Sujet_Greentech_S3 · GreenTech DPE

Rapport Power BI sur la performance énergétique des logements en Nouvelle-Aquitaine, réalisé pour **Enedis** par **GreenTech Solutions** (société de service fictive).
Projet BUT SD 2, ressource R3.01 Reporting, semestre 3 (2026).

## Contexte

Avec la hausse des prix de l'énergie, la sobriété énergétique est au cœur des préoccupations. Enedis souhaite un état des lieux de la performance énergétique des logements.

Le rapport s'appuie sur les **diagnostics de performance énergétique (DPE)** et présente trois niveaux d'analyse : la **Nouvelle-Aquitaine**, la **Haute-Vienne** et une **commune au choix** (Arnac-la-Poste par défaut).

L'indicateur central est la **part de passoires thermiques** (logements classés F ou G), qui permet de repérer les territoires où les rénovations sont les plus urgentes.

## Liens

| Livrable | Lien |
|---|---|
| Rapport publié sur Power BI en ligne | _à compléter_ |
| Maquette (Figma / Canva) | _à compléter_ |
| Vidéo de démonstration (YouTube, privée) | _à compléter_ |

## Contenu du dépôt

```
Sujet_Greentech_S3/
├── README.md
├── powerbi/
│   ├── GreenTech_DPE.pbix              Rapport Power BI (fichier unique)
│   ├── GreenTech_DPE.pbip              Format projet, lisible dans Git
│   ├── GreenTech_DPE.SemanticModel/    Modèle sémantique (TMDL)
│   └── GreenTech_DPE.Report/           Définition du rapport
├── data/                               Fichiers CSV sources
├── docs/
│   ├── Documentation_technique.pdf     Orientée développeur (3 pages)
│   ├── Documentation_fonctionnelle.pdf Orientée utilisateur (3 pages)
│   └── perf_analyseur.json             Export de l'Analyseur de performances
└── maquette/                           Export de la maquette
```

_Adaptez l'arborescence à l'état réel du dépôt._

## Le rapport en bref

Le rapport compte **5 pages et 1 infobulle**, avec un menu de navigation commun :

| Page | Rôle |
|---|---|
| **Accueil** | Vue d'ensemble des trois niveaux et message « À retenir » |
| **Région** | Passoires par département et par commune (carte de points) |
| **Département** | Haute-Vienne comparée à la région, période de construction, énergie de chauffage |
| **Commune** | Profil d'une commune et simulation de rénovation |
| **Comparateur** | Deux communes côte à côte |
| Infobulle | Fiche de la commune affichée au survol de la carte |

## Fonctionnalités principales

- **Définition des passoires paramétrable** : F et G (officiel), E, F et G (élargi) ou G seulement (strict).
- **Carte des communes** en nuage de points (longitude / latitude), sans dépendance à un service cartographique en ligne.
- **Simulation de rénovation** : effet d'un programme sur le nombre de passoires, l'énergie et la facture.
- **Comparateur de deux communes** avec phrase de synthèse générée automatiquement.
- **Sécurité par rôles (RLS)** : Administrateur, Responsable Haute-Vienne, Responsable territorial.

## Données

| Fichier | Contenu |
|---|---|
| `dpe_haute_vienne.csv` | Un DPE par ligne en Haute-Vienne (07/2021 à 10/2026) |
| `dpe_region_agregats.csv` | Agrégats par commune, type de logement et étiquette |
| `dpe_region_energie.csv` | DPE par commune et énergie de chauffage |
| `communes.csv` | Communes de Nouvelle-Aquitaine : département, population, coordonnées |

Sources : **ADEME** (DPE des logements existants, Licence Ouverte, extraction du 21/10/2026), **INSEE** et **IGN** (référentiel des communes).

## Architecture technique

- **Power Query** : typage, suppression des doublons, traitement des valeurs vides et aberrantes, trois paramètres (`DossierDonnees`, `SeuilSurfaceMax`, `SeuilConsoMax`).
- **Modèle sémantique** : 3 tables de faits, 6 dimensions, 58 mesures DAX, table `Date` calculée.
- **Sécurité** : 3 rôles RLS, dont un rôle dynamique basé sur la table `Habilitations`.
- **Performance** : diagnostic réalisé avec l'Analyseur de performances de Power BI Desktop.

Le détail est dans la [documentation technique](docs/Documentation_technique.pdf).

## Prise en main

### Ouvrir le rapport
1. Installer **Power BI Desktop** (Windows).
2. Ouvrir `powerbi/GreenTech_DPE.pbix`.
3. Si le dossier `data/` a été déplacé, modifier le paramètre `DossierDonnees` dans **Transformer les données > Gérer les paramètres**.

### Mettre à jour les données
Remplacer les quatre CSV de `data/` (mêmes noms, mêmes colonnes), puis **Accueil > Actualiser**.

### Publier
**Accueil > Publier**, choisir l'espace de travail, puis ajouter les membres de chaque rôle dans la sécurité du modèle sémantique du service Power BI.

## Documentation

- [Documentation fonctionnelle](docs/Documentation_fonctionnelle.pdf) : guide d'utilisation du rapport.
- [Documentation technique](docs/Documentation_technique.pdf) : données, modèle, DAX, RLS, performances, maintenance.

## Équipe

| Nom | Contribution |
|---|---|
| _à compléter_ | _à compléter_ |

## Licence et sources

Données ADEME sous Licence Ouverte. Projet réalisé dans un cadre pédagogique.
