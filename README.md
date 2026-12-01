# MLOps : projet fil rouge, prédiction d'attrition client (Customer Churn)

Pipeline MLOps de bout en bout pour prédire l'attrition client : versioning du code et des données (Git, DVC), suivi d'expériences et registre de modèles (MLflow), puis déploiement et monitoring.

**Auteur** : Iliass ERAHOUTEN

Le projet évolue par étapes dans ce même dépôt. Chaque étape terminée est repérée par un tag Git.

| Étape | Contenu                                         | Tag Git    | Statut   |
|-------|-------------------------------------------------|------------|----------|
| 1     | Git, DVC, MLflow Tracking et Model Registry     | `tp1-done` | Terminé  |
| 2     | API FastAPI, Docker, détection de drift         | `tp2-done` | À venir  |

## Structure du dépôt

```
.
├── data/raw/churn.csv.dvc   # fichier pointeur DVC (le CSV n'est pas dans Git)
├── docs/                    # rapport LaTeX et captures d'écran
│   └── captures/
├── src/
│   ├── generate_data.py     # génération des jeux de données (v1, v2, drifted)
│   └── train.py             # entraînement et suivi MLflow
├── params.yaml              # paramètres des données et du modèle
├── requirements.txt         # dépendances Python figées
└── .dvc/                    # configuration DVC
```

## Reproduire l'étape 1

Prérequis : Python 3.10 à 3.12 (les versions figées dans `requirements.txt` ne sont pas compatibles avec Python 3.14).

```powershell
# 1. Environnement virtuel et dépendances
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# 2. Générer le jeu de données (v2 : 1500 clients)
python src/generate_data.py v2

# 3. Entraîner un modèle (modifier params.yaml pour changer de modèle)
python src/train.py

# 4. Ouvrir l'interface MLflow
mlflow ui --port 5001
```

Sous Linux ou macOS, activer l'environnement avec `source .venv/bin/activate`.

## Résultats de l'étape 1

Trois entraînements sur le jeu de données v2 (jeu de test : 20 %).

| Run | Modèle                                    | Accuracy | F1     | ROC-AUC |
|-----|-------------------------------------------|----------|--------|---------|
| 1   | Random Forest (100 arbres, profondeur 6)  | 0,6933   | 0,7401 | 0,7673  |
| 2   | Régression logistique (C = 0,5)           | 0,7000   | 0,7443 | 0,7637  |
| 3   | Random Forest (250 arbres, profondeur 10) | 0,6867   | 0,7374 | 0,7472  |

Le modèle enregistré dans le Model Registry s'appelle `churn-predictor` (version 1, alias `production`).

## Versions des données

Les données sont versionnées avec DVC, et chaque version est liée à un tag Git.

| Tag       | Contenu           |
|-----------|-------------------|
| `data-v1` | 1000 clients      |
| `data-v2` | 1500 clients      |

Pour revenir à une version précise des données :

```powershell
git checkout data-v1
dvc checkout
```

Pour revenir à la dernière version : `git checkout main` puis `dvc checkout`.

## Notes

- Le stockage DVC est un dossier local (`C:\Temp\dvc-remote-storage`), non partagé. Après un clone, `dvc pull` ne fonctionnera pas : le jeu de données se régénère avec `python src/generate_data.py v2`.
- Le dossier `mlruns/` (runs MLflow) est ignoré par Git. Les captures d'écran du dossier `docs/captures` servent de trace des expériences.
- Rapport de l'étape 1 : `docs/` (source LaTeX et captures).