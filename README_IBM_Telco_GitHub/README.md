<div align="center">

# 📊 IBM Telco Customer Churn
### Business Intelligence · Knowledge Discovery · Machine Learning

**Comprendre l'attrition. Anticiper les départs. Personnaliser la fidélisation.**

<img src="assets/churn-banner.png" alt="Illustration de la fidélisation client" width="500" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-Explainable%20AI-DB2777?style=for-the-badge)

**Projet académique — ENSA Fès | KADA Meryem**

[Présentation](#-présentation) · [BI](#-business-intelligence) · [KDD](#-knowledge-discovery) · [Classification](#-classification) · [Clustering](#-clustering) · [Décision](#-aide-à-la-décision)

</div>

---

## 🎯 Présentation

Dans le secteur des télécommunications, la fidélisation représente un enjeu stratégique. Ce projet combine la Business Intelligence (BI) et le Knowledge Discovery in Databases (KDD) pour comprendre les caractéristiques associées à l'attrition, identifier les clients à risque et proposer des actions adaptées à leurs profils.

| Indicateur | Résultat |
|:--|--:|
| Clients étudiés | **7 043** |
| Clients partis | **1 869** |
| Taux global de churn | **26,54 %** |
| ROC-AUC Gradient Boosting (validation croisée) | **0,9122** |
| ROC-AUC Gradient Boosting (test indicatif) | **0,9107** |
| Recall au seuil de 0,30 | **80,21 %** |
| Segments de clientèle | **5** |

### Architecture de la démarche

```mermaid
flowchart TD
    A[IBM Telco : 5 tables sources] --> B[ETL / Power Query]
    B --> C[Data Warehouse / Schéma en étoile]
    C --> D[Power BI / DAX / OLAP]
    C --> E[TableKDD / Python]
    E --> F[Nettoyage et Feature Engineering]
    F --> G[Information mutuelle / Apriori / Khi-deux]
    F --> H[Classification / Gradient Boosting]
    F --> I[Clustering / K-means]
    H --> J[SHAP / Explication des prédictions]
    D --> K[Aide à la décision]
    G --> K
    J --> K
    I --> K
    K --> L[Ciblage, priorisation et fidélisation]
```

## 🗂️ Données et préparation

Le dataset IBM Telco Customer Churn est composé de cinq tables :

| Table | Informations |
|---|---|
| Demographics | Profil démographique |
| Services | Contrats, services et facturation |
| Status | Statut, churn, satisfaction et CLTV |
| Location | Localisation géographique |
| Population | Population par code postal |

Les contrôles portent sur l'unicité des clés, l'intégrité référentielle, les valeurs manquantes et la cohérence métier. La table intégrée KDD contient initialement **7 043 lignes et 53 colonnes**.

## 📈 Business Intelligence

Construction d'un modèle en étoile, transformations Power Query, mesures DAX et analyses multidimensionnelles OLAP. Le rapport Power BI comporte sept pages d'analyse.

### Vue globale du churn

<img src="assets/dashboard-global.png" alt="Tableau de bord Power BI : vue globale du churn" width="100%" />

### Profil démographique et services

<table><tr><td width="50%"><img src="assets/dashboard-demographie.png" alt="Analyse démographique" /></td><td width="50%"><img src="assets/dashboard-services.png" alt="Analyse des services" /></td></tr></table>

<details>
<summary>Voir les analyses géographique et financière</summary>

<img src="assets/dashboard-geographie.png" alt="Analyse géographique du churn" width="100%" />

<img src="assets/dashboard-finance.png" alt="Analyse financière du churn" width="100%" />

</details>

**Constats majeurs :**

- Contrats mensuels : 45,84 % de churn, contre 2,55 % pour les contrats de deux ans.
- Première année d'ancienneté : 47,44 % de churn.
- Seniors sous contrat mensuel : 81,37 % de churn.
- Fibre optique : 40,72 % de churn.
- Les charges mensuelles moyennes des clients partis sont d'environ 74 $, contre 61 $ pour les autres.

## 🔎 Knowledge Discovery

### Prétraitement et sélection des variables

- Prévention des fuites de données : retrait notamment de Churn Score, Satisfaction Score, Churn Reason et des variables directement liées à la cible.
- Analyse de Pearson pour identifier les redondances ; retrait de Total Revenue, corrélée à 0,97 avec Total Charges.
- Séparation stratifiée 80/20 : 5 634 clients pour l'apprentissage et 1 409 pour le test.
- Feature Engineering : nombre de services, indicateurs de remboursements et de frais supplémentaires de données.
- Pipeline : StandardScaler, OneHotEncoder, OrdinalEncoder et variables binaires ; 49 variables transformées.
- Information mutuelle : seuil empirique de 0,0123 établi par 100 permutations de la cible. L'essai à 22 variables n'améliorant pas la régression logistique, les 49 variables sont finalement conservées pour la classification.

<img src="assets/correlation.png" alt="Matrice de corrélation de Pearson" width="75%" />

### Apriori et associations statistiques

Apriori explore les combinaisons de caractéristiques associées au départ. Une règle marquante est :

> **Contrat mensuel + senior + absence de sécurité en ligne → Churn**

| Support | Confiance | Lift |
|:---:|:---:|:---:|
| 5,59 % | 83,55 % | 3,149 |

Le test du khi-deux entre contrat et churn donne χ² = 1 179,01, p < 0,001 et V de Cramér = 0,457. Ces observations sont exploratoires et ne démontrent pas de causalité.

## 🤖 Classification

Quatre modèles ont été comparés en validation croisée stratifiée à cinq plis. La régularisation et la recherche d'hyperparamètres visent à limiter le surapprentissage.

| Modèle optimisé | ROC-AUC CV |
|---|---:|
| **Gradient Boosting** | **0,9122** |
| Logistic Regression | 0,9018 |
| Random Forest | 0,9014 |
| Decision Tree | 0,8787 |

<img src="assets/comparaison-modeles.png" alt="Comparaison des modèles optimisés" width="85%" />

Le Gradient Boosting retenu utilise 300 arbres, une profondeur maximale de 3, un learning rate de 0,05, un minimum de 5 observations par feuille et un subsample de 0,8.

### Optimisation du seuil de décision

<img src="assets/seuil-decision.png" alt="Optimisation du seuil selon précision, rappel et F1" width="85%" />

| Métrique sur le test | Seuil 0,50 | Seuil ≈ 0,30 |
|---|---:|---:|
| Accuracy | 86,23 % | 83,04 % |
| Precision | 76,79 % | 64,52 % |
| Recall | 68,98 % | **80,21 %** |
| F1-score | 72,68 % | 71,51 % |
| ROC-AUC | 0,9107 | 0,9107 |
| Average Precision | 0,8083 | 0,8083 |

Le seuil retenu maximise le F1 hors fold sur le train et favorise la détection des départs sur le test, au prix de davantage de fausses alertes.

### Interprétabilité avec SHAP

<img src="assets/shap.png" alt="SHAP Beeswarm du Gradient Boosting" width="85%" />

Le contrat, le nombre de recommandations, les charges mensuelles et l'ancienneté dominent les explications du modèle. Les contributions SHAP sont exprimées en log-odds et décrivent les prédictions, non les effets causaux.

## 🧩 Clustering

K-means, clustering hiérarchique (Ward) et K-prototypes sont comparés pour K = 2 à 10, sur 11 variables métier, sans utiliser le churn comme variable d'apprentissage.

<img src="assets/comparaison-clustering.png" alt="Comparaison des trois algorithmes de clustering" width="100%" />

**K-means, K = 5** est retenu pour sa simplicité et la finesse de ses segments (Silhouette ≈ 0,178 ; Davies-Bouldin ≈ 1,686). Le score de silhouette faible indique un chevauchement des groupes.

<table><tr><td width="50%"><img src="assets/pca.png" alt="Projection PCA des clusters" /></td><td width="50%"><img src="assets/profils-clusters.png" alt="Profils standardisés des clusters" /></td></tr></table>

La projection PCA explique 43,14 % de la variance et sert uniquement à la visualisation.

| Segment | Effectif train | Churn train | Action proposée |
|---|---:|---:|---|
| C2 — Récents et vulnérables | 1 866 | **51,18 %** | Accompagnement et rétention |
| C0 — Jeunes connectés | 698 | 31,38 % | Offres numériques adaptées |
| C1 — Premium et engagés | 1 281 | 14,52 % | Avantages et support personnalisé |
| C3 — Économiques | 1 324 | 8,16 % | Offres simples et accessibles |
| C4 — Familiaux et ambassadeurs | 465 | 5,81 % | Offres familiales et parrainage |

Le cluster C2 représente 33,12 % des clients et concentre 63,88 % des départs du train.

<img src="assets/train-test.png" alt="Comparaison des taux de churn par cluster sur train et test" width="85%" />

La hiérarchie des taux de churn se maintient sur le test, sans démontrer une stabilité complète des clusters.

## 💡 Aide à la décision

| Composant | Question métier |
|---|---|
| Power BI | Que se passe-t-il ? |
| Apriori | Quelles combinaisons sont associées au churn ? |
| Gradient Boosting | Qui cibler ? |
| SHAP | Pourquoi ce client est-il considéré à risque ? |
| K-means | Comment adapter l'action ? |
| Risque × CLTV | Dans quel ordre intervenir ? |

<img src="assets/decision.png" alt="Combinaison des résultats de classification et clustering" width="100%" />

Un exemple issu du jeu de test : le client d'indice 5216 appartient au segment Économiques (8,16 % de churn sur le train), mais présente un risque individuel prédit de 93,93 %. Cet exemple illustre la complémentarité du ciblage individuel et de la segmentation.

Le score de priorité proposé est `probabilité de churn × CLTV`. Il s'agit d'une heuristique métier, et non d'une perte financière attendue validée.

## 🛠️ Technologies

| Domaine | Outils |
|---|---|
| Business Intelligence | Power BI, Power Query (M), DAX, OLAP |
| Analyse de données | Python, pandas, NumPy, SciPy |
| Machine Learning | scikit-learn, kmodes |
| Règles d'association | mlxtend |
| Visualisation | Matplotlib, Seaborn, SHAP |
| Environnement | Jupyter Notebook |

### Reproduire la démarche

Installer les bibliothèques dans un environnement Python dédié :

```bash
python -m pip install pandas numpy scipy scikit-learn matplotlib seaborn mlxtend kmodes shap joblib jupyter
```

Importer les cinq tables IBM dans Power BI, reproduire les transformations et exporter TableKDD au format CSV. Exécuter ensuite les cellules du notebook du projet dans l'ordre : préparation, associations, classification, interprétabilité, clustering et aide à la décision.

Les chemins des données, versions des dépendances et noms de fichiers doivent être adaptés au dépôt réel. Ce README ne fournit pas à lui seul le notebook, le fichier Power BI ou les données.

## ⚠️ Limites et perspectives

- Le jeu de test a été consulté antérieurement : les scores sont indicatifs et nécessitent une validation indépendante, idéalement temporelle.
- La calibration des probabilités et la disponibilité des variables avant le départ doivent être vérifiées.
- Les associations et SHAP ne prouvent pas la causalité ; les clusters restent exploratoires.
- Tester les campagnes de fidélisation en conditions réelles et mesurer leurs coûts, leur efficacité et leur impact.

## 👩‍💻 Autrice

**KADA Meryem** — École Nationale des Sciences Appliquées de Fès  
Projet académique de Business Intelligence et Data Mining.

Les résultats et figures proviennent des expérimentations et tableaux de bord du projet IBM Telco Customer Churn. L'illustration de couverture a été fournie pour le projet ; vérifier les droits de réutilisation avant publication publique.

---

<div align="center">

**Data → Information → Connaissance → Décision**

⭐ Si ce projet vous intéresse, n'hésitez pas à laisser une étoile au dépôt.

</div>
