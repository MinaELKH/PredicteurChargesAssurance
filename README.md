# Prédicteur de Charges d'Assurance Maladie

## 📌 Contexte

Ce projet développe un modèle de **régression** afin de prédire les charges médicales des assurés à partir de leurs informations personnelles et médicales.  
Il s’inscrit dans le cadre d’un travail pratique visant à appliquer les techniques de **Machine Learning supervisé** (régression).

---

## 🎯 Objectifs

- Charger, explorer et analyser les données.
- Nettoyer et préparer le jeu de données (EDA + prétraitement).
- Entraîner plusieurs modèles de régression et comparer leurs performances.
- Optimiser les hyperparamètres pour améliorer la précision.
- Exporter le modèle final et l’utiliser pour prédire les charges.

---

## 📂 Structure du projet

├── definitionDonnees.ipynb # Notebook principal avec toutes les étapes
├── assurance_maladie.csv # Dataset (non inclus dans ce dépôt)
├── best_model_final.pkl # Modèle final sauvegardé (après entraînement)
└── README.md # Documentation


## 📊 Jeu de données

Le dataset contient les informations suivantes :  

- `age` : Âge de l’assuré 
- `sex` : Sexe (`male`, `female`)  
- `bmi` : Indice de masse corporelle  
- `children` : Nombre d’enfants à charge  
- `smoker` : Habitude tabagique (`yes`, `no`)  
- `region` : Région géographique (`northwest`, `southeast`, etc.)  
- `charges` : Montant des charges médicales (variable cible)  

---

## 🚀 Étapes du projet

### Feature Story 1 : Analyse et Préparation des Données
- Importation du dataset avec Pandas.  
- Analyse exploratoire : statistiques descriptives, distributions, corrélations.  
- Nettoyage : suppression des doublons.  
- Encodage des variables catégorielles (One-Hot Encoding).  
- Normalisation/standardisation des variables numériques .  
- Split du dataset (80% entraînement / 20% test).

### Feature Story 2 : Entraînement des Modèles
- Régression Linéaire (LinearRegression).  
- Random Forest (RandomForestRegressor).  
- XGBoost (XGBRegressor).  
- Support Vector Regression (SVR).  
- Évaluation avec RMSE, MAE, R².  

### Feature Story 3 : Optimisation des Hyperparamètres
- GridSearchCV / RandomizedSearchCV pour trouver les meilleurs paramètres.  
- Réentraîner les modèles avec les hyperparamètres optimisés.  

### Feature Story 4 : Évaluation Finale
- Comparaison des performances des modèles (tableau récapitulatif).  
- Visualisation : prédictions vs réelles, graphiques de résidus.  
- Sélection du meilleur modèle.  

### Feature Story 5 : Sauvegarde & Prédiction
- Export du modèle (`joblib.dump`).  
- Chargement du modèle pour tester de nouvelles données.  

---

## ⚙️ Installation

1. **Cloner le dépôt**
```bash
git clone https://github.com/<ton_repo>/predicteur_charges_assurance.git
cd predicteur_charges_assurance


# Exemple de jeu de  données
exemple = pd.DataFrame([{
    "age": 35,
    "sex": "female",
    "bmi": 27.3,
    "children": 1,
    "smoker": "no",
    "region": "southwest"
}])

# Prédiction
prediction = model.predict(exemple)
print("Charges estimées :", prediction[0])


# Résultats attendus
Un modèle capable de prédire les charges médicales avec une bonne précision.

Un pipeline complet et reproductible (EDA → Modélisation → Optimisation → Export).

Un notebook bien structuré et documenté.

👤 Auteur de ce projet
Hamid OUFAKIR – Développeur IA Junior

Projet réalisé dans le cadre de la formation DEV IA

biblio et documenatation : 
   - les veilles , 
   - Statistique_descriptive : https://www.imo.universite-paris-saclay.fr/~pierre.pansu/web_ifips/Statistique_descriptive_ch1.pdf
   - data to model : https://youtu.be/rysdr4khB5k?si=V-LqwreYyMDJqotX
   - geeksforgeeks 
   - chatgpt
   - openClass
