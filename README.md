# NOVALAINE : Customer 360 et segmentation RFM

Projet de pairagogie n°1 du module Data Processing (M2 Data & IA, INSEEC 2026-2027), groupe 3 : Nour El Manar KHEZZAR, Amira HAMDI, Pierre Quentin NGANDJUI TIAKO et Hayat AKBI.

Le pipeline transforme les quatre exports bruts de NOVALAINE (clients, commandes, lignes de commande, produits) en une vue client unique, puis en segments RFM et en un jeu de données pour prédire le rachat à 6 mois. Soutenance le 10 décembre 2026.

## Contenu du dépôt

```
Projet_NOVALAINE/
├── NOVALAINE_pipeline.ipynb   notebook principal, une section par phase du brief
├── requirements.txt           bibliothèques Python à installer
├── sources_de_donnees/        les 4 CSV bruts (ne jamais les modifier)
├── sorties/
│   ├── donnees/               tables livrables (clients_360.csv, dataset_rachat_6m.csv…)
│   ├── tableaux/              tableaux d'audit, de réconciliation, de contrôles
│   └── figures/               graphes .png pour le rapport et la soutenance
├── docs/                      brief, fiche de cadrage, revues de code
└── Archives/                  notebooks de travail avant intégration, anciennes versions
```

## Avancement du pipeline

| Phase | État | Sorties produites |
|---|---|---|
| 0. Cadrage | rendue | `docs/Rendu Projet - Cadrage - Groupe 3.docx` |
| 1. Collecte et audit | intégrée au notebook principal | `sorties/tableaux/p1_*.csv` (9 tableaux), `sorties/donnees/p1_*_audite(e)s.csv` (4 tables de travail), `sorties/figures/p1_principales_anomalies.png` |
| 2. Nettoyage et standardisation | intégrée au notebook principal, choix de nettoyage validés | `sorties/donnees/p2_*_propres.csv` (4 tables nettoyées), `sorties/tableaux/p2_journal_regles.csv`, `p2_valeurs_manquantes_traitement.csv`, `p2_comparaison_phase1.csv`, `sorties/figures/p2_regles_nettoyage.png` |
| 3. Intégration et dédoublonnage | intégrée au notebook principal | `sorties/donnees/table_correspondance_clients.csv` (livrable), `p3_clients_uniques.csv`, `p3_commandes_rattachees.csv`, `sorties/tableaux/p3_journal_regles.csv`, `p3_paires_rapprochement.csv`, `p3_bilan_rattachement.csv`, `p3_pont_ca.csv`, `sorties/figures/p3_dedoublonnage.png`, `p3_pont_ca.png` |
| 4. Vue client 360 | intégrée au notebook principal | `sorties/donnees/clients_360.csv` (livrable), `sorties/tableaux/p4_journal_regles.csv`, `p4_analyse_seuil_retour.csv`, `sorties/figures/p4_segments.png` |
| 4 bis. Segmentation K-means (bonus) | intégrée au notebook principal, section optionnelle | `sorties/tableaux/p4bis_comparaison_segments.csv`, `p4bis_poids_axes.csv`, `sorties/figures/p4bis_*.png` (5 figures) |
| 5. Jeu prédictif et contrôles | intégrée au notebook principal, 13 contrôles sur 13 passent | `sorties/donnees/dataset_rachat_6m.csv` (livrable), `sorties/dictionnaire_donnees.md` et `.xlsx` (livrable), `sorties/tableaux/p5_rapport_controles.csv`, `p5_journal_regles.csv`, `p5_evaluation_modele.csv`, `p5_coefficients_modele.csv`, `sorties/figures/p5_modele_rachat.png` |
| 6. Restitution | intégrée au notebook principal | `sorties/synthese_ce_que_dit_la_base.pdf` (livrable, une page) et `.png`, `sorties/donnees/listes_cibles.csv` (livrable, 629 clients contactables), `sorties/tableaux/p6_poids_promotions.csv`, `p6_retours_categorie.csv`, `p6_recommandations.csv`, `sorties/figures/p6_promotions_retours.png` |
| 7. Industrialisation | intégrée au notebook principal : fonction `executer_pipeline(dossier_brut, dossier_sortie, date_coupure)` | mêmes tables livrables, dans le dossier choisi ; vérifications de reproductibilité ci-dessous |

Le notebook de travail de la phase 1 est conservé dans `Archives/Notebook_Auditrice_Qualite_NOVALAINE_v2.ipynb`. Celui de la phase 2 est dans `Archives/p2_nettoyage_pierre.ipynb`. Celui de la phase 3 est dans `Archives/p3_dedoublonnage_pierre.ipynb`. Ceux de la phase 4 sont dans `Archives/p4_features_pierre.ipynb` et `Archives/p4bis_kmeans_pierre.ipynb`, celui de la phase 5 dans `Archives/p5_rachat_pierre.ipynb`.

## Relancer le pipeline sur un nouvel export

Exécuter le notebook jusqu'à la phase 7, puis :

```python
executer_pipeline("sources_de_donnees", "sorties_2026T4", "2026-12-31")
```

`date_coupure` est la date de l'export (le 30/09/2026 dans le notebook). `clients_360` (RFM, segments, listes cibles) est calculée à cette date : c'est la photo qui sert aux campagnes. Le jeu prédictif sert à apprendre, il lui faut une période dont on connaît la suite : variables six mois avant `date_coupure`, cible sur les six mois jusqu'à `date_coupure`. La fonction enchaîne nettoyage, dédoublonnage, pont du CA, vue client 360, jeu prédictif, listes cibles et contrôles, s'arrête si un contrôle échoue, puis écrit les tables et le journal des volumes. Les analyses ponctuelles (audit de la phase 1, K-means, régression logistique, figures) n'en font pas partie.

## Reproductibilité

Vérifié le 06/12/2026 :

- `executer_pipeline` lancée au 30/09/2026 redonne exactement les tables calculées pas à pas dans le notebook, et des fichiers identiques octet par octet (section 7.1, vérification refaite à chaque exécution).
- Trois exécutions complètes depuis un noyau vide (« Restart & Run All ») : les 58 fichiers de `sorties/` sont identiques d'une exécution à l'autre avec pandas 3.1, et 57 sur 58 entre pandas 3.1 et pandas 2.2 (seul le dictionnaire Excel diffère, par la façon dont pandas écrit le fichier).
- Le PDF et le fichier Excel enregistraient leur heure de création : le PDF est maintenant écrit sans date et le fichier Excel porte la date de l'export.

Avant de pousser le notebook sur GitHub : Kernel > Restart & Clear Output, pour ne pas versionner les sorties.

## Installer le projet sur sa machine

Comptez une quinzaine de minutes la première fois. Les commandes sont données pour Windows (PowerShell), avec l'équivalent macOS juste en dessous quand il diffère.

### 1. Prérequis

- Python 3.11 ou plus récent. Vérifiez avec `py --version` sous Windows ou `python3 --version` sous macOS. Sinon, installez-le depuis python.org en cochant « Add python.exe to PATH ».
- GitHub Desktop (le plus simple) ou Git.
- VS Code avec les extensions Python et Jupyter de Microsoft. Jupyter dans le navigateur marche aussi.
- Un compte GitHub ajouté comme collaborateur du dépôt par Amira, sinon vous ne pourrez pas pousser vos changements.

### 2. Cloner le dépôt

Dans GitHub Desktop : File, puis Clone repository, onglet URL, et collez `https://github.com/Amirahamdi-201/Projet_NOVALAINE.git`.

En ligne de commande :

```
git clone https://github.com/Amirahamdi-201/Projet_NOVALAINE.git
```

Évitez si possible un dossier synchronisé par OneDrive, Dropbox ou iCloud. La synchronisation peut verrouiller les fichiers de git et créer des copies en conflit. `C:\Users\<vous>\Projets\` convient très bien.

### 3. Créer l'environnement virtuel

Ouvrez un terminal dans le dossier `Projet_NOVALAINE` (dans VS Code : Terminal, puis New Terminal), puis :

```
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Sous macOS :

```
python3 -m venv .venv
source .venv/bin/activate
```

Le nom de l'environnement, `(.venv)`, doit apparaître au début de la ligne du terminal. Le dossier `.venv/` est exclu de git par le `.gitignore` : chacun a le sien.

Si PowerShell refuse d'exécuter `Activate.ps1`, lancez une fois `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, répondez « O », puis recommencez.

### 4. Installer les bibliothèques

Environnement activé :

```
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Pour vérifier :

```
python -c "import pandas, numpy, matplotlib, seaborn, sklearn; print('pandas', pandas.__version__)"
```

La version de pandas affichée doit commencer par 3. Tout le groupe doit travailler avec la même version majeure, sinon le même code peut donner des résultats différents d'une machine à l'autre.

Avec Anaconda, l'équivalent est :

```
conda create -n novalaine python=3.12
conda activate novalaine
pip install -r requirements.txt
```

### 5. Ouvrir le notebook et choisir le noyau

Ouvrez `NOVALAINE_pipeline.ipynb` dans VS Code. En haut à droite, cliquez sur « Select Kernel », puis sur l'environnement `.venv` (ou `novalaine` avec conda). Lancez ensuite « Restart », puis « Run All ». La cellule de chargement doit afficher :

```
Chargement   clients      4160 ->    4160
Chargement   commandes    9583 ->    9583
Chargement   lignes      16868 ->   16868
Chargement   produits      120 ->     120
```

Si c'est le cas, l'installation est terminée.

## Règles de travail du groupe

- Les CSV de `sources_de_donnees/` ne sont jamais modifiés, ni à la main ni par le code. Toute sortie va dans `sorties/`, via les variables `DOSSIER_DONNEES`, `DOSSIER_TABLEAUX` et `DOSSIER_FIGURES` de la cellule de paramètres.
- Les chemins restent relatifs à la racine du dépôt. Aucun chemin du type `C:\Users\...`, et jamais `today()` : la date de référence est le 30/09/2026.
- On préfixe les fichiers de sortie par leur phase : `p1_audit.csv`, `p6_ca_par_segment.png`.
- On n'écrit pas directement dans `NOVALAINE_pipeline.ipynb`. Le code est d'abord développé dans un notebook de travail rangé dans `Archives/`, nommé par phase et par auteur (`Archives/p3_dedoublonnage_amira.ipynb`). Un autre membre le relit avec la grille de revue du brief et note ses remarques dans `docs/` et dans le ticket Jira. Le code n'est recopié dans le notebook principal qu'après les corrections, et on vérifie ensuite que « Restart & Run All » passe toujours. Le notebook de travail reste dans `Archives/` comme trace pour le journal de pairagogie.
- Avant de commencer à travailler, on récupère les derniers changements (Fetch puis Pull dans GitHub Desktop).
- Une branche par tâche, puis une pull request vers `main`. On ne pousse pas directement sur `main`.
- Un notebook se fusionne mal quand deux personnes le modifient en même temps. On se prévient dans le groupe avant de toucher `NOVALAINE_pipeline.ipynb`, et on fait « Clear All Outputs » avant de commiter, ce qui réduit beaucoup les conflits.

## Problèmes fréquents

`py` ou `python` n'est pas reconnu : Python n'est pas dans le PATH. Réinstallez-le en cochant l'option, ou utilisez le chemin complet de `python.exe`.

GitHub Desktop affiche les 5 CSV comme modifiés alors que personne n'y a touché : ce sont des différences de fins de ligne entre Windows et macOS. Ne les commitez pas. Pour régler le problème une fois pour toutes, lancez `git config core.autocrlf true` sous Windows, ou `git config core.autocrlf input` sous macOS.

`ModuleNotFoundError` dans le notebook : le noyau sélectionné n'est pas celui de `.venv`. Revenez à l'étape 5.

`FileNotFoundError` sur un CSV : le notebook ne tourne pas depuis la racine du dépôt, souvent parce qu'il a été copié ou déplacé dans un sous-dossier. Il doit rester à côté de `sources_de_donnees/`. Ouvrez aussi le dossier `Projet_NOVALAINE` entier dans VS Code (File, puis Open Folder), pas seulement le fichier.
