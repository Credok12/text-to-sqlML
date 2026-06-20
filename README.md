# Classification de la complexité des requêtes Text-to-SQL

Ce projet a pour objectif de développer un modèle de Machine Learning de classification supervisée capable de prédire automatiquement le niveau de complexité d'une requête en langage naturel adressée à un système Text-to-SQL. 

Conçu dans le cadre du projet final MAL1471, le modèle classe les requêtes en trois catégories : **simple**, **medium** et **complex**. Il s'appuie sur le dataset public *Spider* pour extraire des caractéristiques textuelles de la question utilisateur, le but étant d'anticiper la difficulté de génération SQL et ainsi d'améliorer la fiabilité des systèmes de Text-to-SQL.

## Structure du projet

- `data/` : Dossier contenant les jeux de données bruts ou traités.
- `results/` : Dossier contenant les résultats des expérimentations.
- `phase3_textsql_complexity.ipynb` : Notebook Jupyter pour l'analyse et la modélisation (Phase 3).
- `text_to_sql_complexity_dataset.csv` : Jeu de données principal.

## Prérequis

- Python 3.x
- Environnement virtuel recommandé (ex: `.venv`)
- Les dépendances requises (comme `pandas`, `jupyter`, `scikit-learn`, etc. selon l'usage).

## Installation

1. Cloner le dépôt.
2. Créer un environnement virtuel :
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Sur Linux/Mac
   ```
3. Installer les dépendances nécessaires.

## Utilisation

Vous pouvez explorer le projet via le notebook principal :
```bash
jupyter notebook phase3_textsql_complexity.ipynb
```

## Extensions recommandées (VS Code)

Si vous utilisez Visual Studio Code, les extensions suivantes sont particulièrement utiles pour ce projet :
- **Python** (`ms-python.python`) : Support complet pour le langage Python.
- **Jupyter** (`ms-toolsai.jupyter`) : Pour lire et exécuter les notebooks Jupyter (`.ipynb`) directement dans l'éditeur.
