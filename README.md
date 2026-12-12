# Exportations marocaines : base SQLite et requêtes SQL

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/guassabe-abdallahencg-lang/commerce-export-sql/blob/main/commerce_export_sql.ipynb)

Projet de bases de données : création d'une base SQLite pour suivre les **exportations d'entreprises marocaines** vers des pays clients (3 tables reliées), insertion des données, puis **5 questions SQL avec leurs réponses**. Tout est dans un seul notebook : [`commerce_export_sql.ipynb`](commerce_export_sql.ipynb).

## Schéma

![Schéma relationnel](schema_exportations.png)

Deux relations déclarées (clés étrangères) : une entreprise réalise plusieurs exportations (1,N) et un pays en reçoit plusieurs (1,N).

## Les 5 questions et leurs réponses

| Question | Réponse |
|---|---|
| 1. Nombre d'exportations et montant total par entreprise (JOIN + GROUP BY) | PhosChem Maroc 7 450 000 MAD, AutoParts Tanger 5 180 000, TextilAtlas 1 920 000, AgriSouss Export 1 270 000, ArganBeauté 775 000 (3 opérations chacune) |
| 2. Montant moyen par Incoterm (GROUP BY + AVG) | DAP 1 417 500 ; CIF 1 222 500 ; FOB 1 152 500 ; EXW 475 000 |
| 3. Pays ayant reçu au moins une exportation livrée (JOIN + DISTINCT) | 7 pays sur 9 (l'Italie, encore en transit, et le Brésil sont exclus) |
| 4. Plus grosse exportation par statut (sous-requête + MAX) | En transit : acide phosphorique, PhosChem → États-Unis, 3 200 000 ; Livrée : engrais phosphatés, PhosChem → Sénégal, 2 400 000 ; Annulée : pièces moteur, AutoParts → Espagne, 980 000 |
| 5. Pays sans aucune exportation (NOT IN) | Brésil |

Les requêtes, leurs résultats et les explications sont dans le notebook.

## Contenu

```
├── commerce_export_sql.ipynb     # notebook exécuté : schéma, données, 5 questions, réponses
├── schema_exportations.png       # schéma relationnel
├── data/
│   ├── entreprise.csv            # 5 entreprises
│   ├── pays.csv                  # 9 pays
│   └── exportation.csv           # 15 exportations
└── README.md
```

## Exécuter

Cliquez sur le bouton Colab en haut, puis **Exécution > Tout exécuter**. En local : `pip install pandas matplotlib jupyter` puis `jupyter notebook commerce_export_sql.ipynb`.

## Auteur

Abdallah Guassabe, Commerce International, ENCG Settat.
