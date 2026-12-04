# NYPD_2011_Fair_ML_Project

Projet du cours Fair Machine Learning (Marianne Clausel, aivancity PGE4). Soutenance de groupe le **3 février 2027** :
1. présentation du jeu de données et analyse de ses biais (5 min) ;
2. présentation d'une méthode de réduction des biais, par exemple tirée d'AIF360 (10 min).

**Jeu de données** : NYPD Stop, Question and Frisk 2011, soit 685 724 contrôles de police à New York et 112 colonnes.
C'est l'année record, étudiée lors du procès *Floyd v. City of New York* (2013).
Source officielle : https://www.nyc.gov/site/nypd/stats/reports-analysis/stopfrisk.page

## Démarrer

```bash
pip install -r requirements.txt
```

Ouvrir les notebooks **depuis ce dossier** : ils utilisent des chemins relatifs.

| Notebook | Contenu |
|---|---|
| `01_biais_presents_NYPD_2011.ipynb` | Les biais déjà présents dans les données, en 8 graphiques. Au premier lancement, il décompresse `data/sqf-2011-csv.zip` et crée un cache `data/sqf2011.parquet` (1 à 2 minutes). |
| `02_carte_interactive_NYPD_2011.ipynb` | Génère la carte interactive `carte_interactive_nypd_2011_en.html` et l'ouvre dans le navigateur. À lancer après le 01. |

La carte s'ouvre aussi directement : double-cliquer sur `carte_interactive_nypd_2011_en.html` (connexion Internet nécessaire pour le fond de carte).

Les deux notebooks ont une variable `LANG` en tête : `"en"` (par défaut, pour les slides) ou `"fr"`.

## Contenu du dépôt

| Chemin | Description |
|---|---|
| `data/sqf-2011-csv.zip` | Fichier officiel du NYPD (34 Mo). Le CSV décompressé (232 Mo) dépasse la limite de GitHub : il n'est pas versionné. |
| `data/commissariats.geojson` | Contours des commissariats (NYC Department of City Planning, version actuelle). |
| `figures/` | Les graphiques en PNG, prêts pour les slides. |

## Résultats clés (partie 1)

| Biais | Constat |
|---|---|
| Représentation | Les Noirs représentent 22,8 % de la ville (recensement 2010) mais 51 % des contrôles (x2,2). |
| Test du résultat | Une arme est trouvée sur 3,8 % des Blancs palpés ou fouillés, contre 1,7 % des Noirs. Pour les contrôles motivés par un soupçon de port d'arme : 12,3 % contre 2,6 %. |
| Par commissariat | 47 commissariats sur 64 trouvent moins souvent une arme chez les Noirs. L'écart persiste à l'intérieur des commissariats (x2,4), mais il est quasi nul dans le Queens : ne pas dire « dans chaque arrondissement ». |
| Mesure | « Mouvements furtifs » est cochée dans 51 % des contrôles et trouve une arme dans moins de 1 % des cas. |
| Variables proxy | Le commissariat lève à lui seul 32 % de l'incertitude sur la race : retirer la race du modèle ne suffit pas. |

## Points à vérifier

- Les codes de race (B, P, Q, W, A, I, Z, U) et `detailcm = 20` (port d'arme) sont à confirmer avec la documentation officielle *SQF file documentation zip* (même page que les données).
- Le label « arme trouvée » n'existe que pour les personnes palpées ou fouillées : c'est un biais de sélection à présenter.

## Prochaines étapes

- Modèle de base qui prédit « arme trouvée » à partir des seules informations connues avant la fouille, puis mesure de son équité.
- Méthode de correction : Reweighing (Kamiran et Calders) en profondeur, comparée à une seconde méthode.
