# DeviseTrack Pro

**Démo en ligne :** [Voir l'application en direct](https://devise-track-pro-8r3yulwsdpnjkl2smsnirr.streamlit.app/)

Application web interactive de suivi et d'analyse des taux de change en temps réel. Développée en Python, elle permet de visualiser l'évolution des devises, de générer des graphiques dynamiques et de configurer des alertes personnalisées.

## Fonctionnalités

- **Données en temps réel** : Consommation de l'API REST publique Frankfurter pour récupérer les taux de change.
- **Base de données** : Stockage de l'historique des taux et des alertes dans une base de données relationnelle SQLite.
- **Tableau de bord interactif** : Interface créée avec Streamlit (thème sombre) permettant de filtrer par devise et par période.
- **Visualisation des données** : Graphiques interactifs générés avec Plotly.
- **Système d'alertes** : Création d'alertes personnalisées avec déclenchement visuel si le seuil de taux est atteint.
- **Qualité et Tests** : Écriture de tests unitaires avec Pytest pour garantir la fiabilité des calculs.
- **Déploiement continu** : Configuration d'un pipeline CI/CD avec GitHub Actions pour automatiser les vérifications lors des mises à jour.

## Technologies utilisées

- **Langage** : Python 3
- **Interface** : Streamlit
- **Manipulation de données** : Pandas, Requests
- **Visualisation** : Plotly
- **Base de données** : SQLite (module natif `sqlite3`)
- **Tests** : Pytest
- **Versionnage et CI/CD** : Git, GitHub, GitHub Actions

## Architecture du projet

Le code est structuré de manière modulaire pour séparer la logique métier de l'interface :

```text
DeviseTrack-Pro/
│
├── app.py                        # Point d'entrée de l'application (Streamlit)
├── requirements.txt              # Dépendances du projet
├── .gitignore                    # Fichiers ignorés par Git
├── README.md                     # Documentation du projet
│
├── database/                     # Gestion de la base de données
│   ├── connection.py             # Connexion SQLite
│   └── repository.py             # Requêtes SQL (CRUD)
│
├── services/                     # Logique métier
│   ├── exchange_api.py           # Appels à l'API et récupération des données
│   └── exchange_calculations.py  # Calculs (moyenne, variation)
│
└── tests/                        # Tests unitaires
    └── test_calculations.py      # Tests des fonctions de calcul
```
## Auteur

**Mohamed El Addouti**
- GitHub : [@MOHAMEDELADDOUTI77](https://github.com/MOHAMEDELADDOUTI77)
- LinkedIn : [Mohamed El Addouti](https://linkedin.com/in/mohamed-el-addouti)
