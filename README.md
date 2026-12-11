# MLOps : projet fil rouge, prédiction d'attrition client (Customer Churn)

[![MLOps CI Pipeline](https://github.com/iliasserahouten/MLops/actions/workflows/mlops-ci.yml/badge.svg)](https://github.com/iliasserahouten/MLops/actions/workflows/mlops-ci.yml)

Pipeline MLOps de bout en bout pour prédire l'attrition client : versioning du code et des données (Git, DVC), suivi d'expériences et registre de modèles (MLflow), puis déploiement et monitoring.

**Auteurs** : Iliass ERAHOUTEN, Anass ZAOUI

Le projet évolue par étapes dans ce même dépôt. Chaque étape terminée est repérée par un tag Git.

| Étape | Contenu                                         | Tag Git    | Statut   |
|-------|-------------------------------------------------|------------|----------|
| 1     | Git, DVC, MLflow Tracking et Model Registry     | `tp1-done` | Terminé  |
| 2     | API FastAPI, Docker, détection de drift, CI     | `tp2-done` | Terminé  |

## Structure du dépôt

```
.
├── .github/workflows/
│   └── mlops-ci.yml                       # CI : tests pytest + build Docker
├── data/raw/
│   ├── churn.csv.dvc                      # pointeur DVC des données d'entraînement (v1, v2)
│   └── churn_production_drifted.csv.dvc   # pointeur DVC des données de production simulées
├── docs/                                  # rapports et captures d'écran
│   └── captures/
├── models/production_model/               # modèle churn-predictor@production exporté (servi par l'API)
├── src/
│   ├── app.py                             # API FastAPI (/health, /predict)
│   ├── generate_data.py                   # génération des jeux de données (v1, v2, drifted)
│   ├── monitor.py                         # détection de drift avec Evidently AI
│   └── train.py                           # entraînement et suivi MLflow
├── tests/
│   └── test_api.py                        # tests de l'API
├── Dockerfile                             # image de l'API
├── .dockerignore
├── params.yaml                            # paramètres des données et du modèle
├── pytest.ini                             # racine du projet ajoutée au chemin d'import
├── requirements.txt                       # dépendances Python figées
└── .dvc/                                  # configuration DVC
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

Le modèle enregistré dans le Model Registry s'appelle `churn-predictor` (version 1, alias `production`) : c'est la régression logistique (run 2).

## Reproduire l'étape 2

Prérequis : l'environnement de l'étape 1, et Docker Desktop démarré. Le modèle servi est déjà exporté dans `models/production_model` : le registre MLflow local n'est pas nécessaire.

```powershell
# 1. API en local (documentation interactive : http://127.0.0.1:8000/docs)
uvicorn src.app:app --reload --port 8000

# 2. Image Docker et conteneur
docker build -t churn-api:v1 .
docker run -d --name churn-service -p 8080:8000 churn-api:v1
Invoke-RestMethod http://localhost:8080/health
Invoke-RestMethod -Method Post -Uri http://localhost:8080/predict -ContentType "application/json" -Body '{"anciennete_mois": 48, "facture_mensuelle": 45.0, "appels_sav": 0, "type_contrat": "Deux_ans"}'
docker stop churn-service
docker rm churn-service

# 3. Détection de drift (génère drift_report.html)
python src/generate_data.py v2
python src/generate_data.py drifted
python src/monitor.py
start drift_report.html

# 4. Tests de l'API
pytest -v
```

Sous Linux ou macOS, utiliser `curl` à la place de `Invoke-RestMethod` et `open` (ou `xdg-open`) à la place de `start`.

## Résultats de l'étape 2

**API** : les entrées sont validées par Pydantic avant d'atteindre le modèle.

| Requête `POST /predict`                                | Réponse                                     | Code |
|--------------------------------------------------------|---------------------------------------------|------|
| 2 mois, facture 95,5 €, 4 appels SAV, contrat mensuel  | `churn_prediction: 1`, risque `Eleve`       | 200  |
| 48 mois, facture 45 €, 0 appel SAV, contrat deux ans   | `churn_prediction: 0`, risque `Faible`      | 200  |
| Facture de -10 €                                       | erreur de validation (`greater_than`)       | 422  |

**Drift** : 600 clients de production simulés (factures +35 %, 80 % de contrats mensuels) comparés aux données v2. Dérive globale détectée : 2 variables sur 4.

| Variable            | Test                       | Score | Dérive |
|---------------------|----------------------------|-------|--------|
| `facture_mensuelle` | distance de Wasserstein    | 1,091 | oui    |
| `type_contrat`      | distance de Jensen-Shannon | 0,217 | oui    |
| `appels_sav`        | distance de Wasserstein    | 0,034 | non    |
| `anciennete_mois`   | distance de Wasserstein    | 0,031 | non    |

**Intégration continue** : à chaque push sur `main` et à chaque pull request vers `main`, GitHub Actions installe les dépendances (Python 3.9), lance les 3 tests de `tests/test_api.py`, puis construit l'image Docker.

## Versions des données

Les données sont versionnées avec DVC, et chaque version est liée à un tag Git.

| Tag       | Contenu           |
|-----------|-------------------|
| `data-v1` | 1000 clients      |
| `data-v2` | 1500 clients      |

Les données de production simulées de l'étape 2 (`data/raw/churn_production_drifted.csv`, 600 clients) sont aussi suivies par DVC.

Pour revenir à une version précise des données :

```powershell
git checkout data-v1
dvc checkout
```

Pour revenir à la dernière version : `git checkout main` puis `dvc checkout`.

## Notes

- Le stockage DVC est un dossier local (`C:\Temp\dvc-remote-storage`), non partagé. Après un clone, `dvc pull` ne fonctionnera pas : les jeux de données se régénèrent avec `python src/generate_data.py v2` et `python src/generate_data.py drifted`. Sous Windows, le fichier régénéré a exactement l'empreinte MD5 du pointeur ; sous Linux ou macOS, les fins de ligne (LF au lieu de CRLF) changent l'empreinte sans changer les données.
- Le dossier `mlruns/` (runs MLflow) est ignoré par Git. Les captures d'écran du dossier `docs/captures` servent de trace des expériences.
- `models/production_model` est versionné par Git : l'API, l'image Docker et la CI l'utilisent sans dépendre du registre MLflow local.
- Python 3.10 à 3.12 en local ; l'image Docker et la CI utilisent Python 3.9.
- Rapports : `docs/rapport_tp1.pdf` (étape 1) et `docs/rapport_tp2.pdf` (étape 2, source `docs/rapport_tp2.tex`). Captures 01 à 10 pour l'étape 1, 11 à 18 pour l'étape 2.