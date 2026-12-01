# Projet MLOps : prédiction de l’attrition client

Ce projet fil rouge met en pratique les outils MLOps autour de la prédiction du
churn client : Python, Git, DVC et MLflow. Les travaux pratiques viendront
progressivement enrichir le même dépôt.

## Travaux pratiques

| TP | Contenu | Tag |
| --- | --- | --- |
| TP1 | Git, DVC, MLflow | `tp1-done` |
| À compléter | À compléter | À compléter |

## Reproduire

```bash
python -m venv .venv
pip install -r requirements.txt
python src/generate_data.py v2
python src/train.py
mlflow ui --port 5001
```

Les données sont gérées par DVC. Le jeu de données peut être régénéré avec
`src/generate_data.py`.