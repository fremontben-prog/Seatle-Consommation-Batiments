# 🏙️ Prédiction des Émissions CO₂ et de la Consommation Énergétique
## Bâtiments non-résidentiels de Seattle — Données 2016

---

## Contexte

La ville de Seattle réalise des **relevés de performance énergétique coûteux** pour ses bâtiments. L'objectif de ce projet est de **prédire**, à partir de caractéristiques structurelles uniquement (sans mesures sur site), deux indicateurs clés :

| Cible | Description | Unité |
|-------|-------------|-------|
| `TotalGHGEmissions` | Émissions de gaz à effet de serre | tonnes CO₂ éq. |
| `SiteEnergyUse(kBtu)` | Consommation totale d'énergie sur site | kBtu |

> **Contrainte clé :** Les colonnes `SiteEUI`, `SourceEUI` et `GHGEmissionsIntensity` sont exclues car elles sont des dérivés directs des cibles → data leakage.

---

## Structure du notebook

```
1. Imports et configuration
2. Chargement et nettoyage des données
3. Analyse exploratoire (EDA)
   ├── Distribution des cibles (brute + log)
   ├── Taux de valeurs manquantes
   └── Émissions par type d'usage
4. Feature Engineering
5. Pipeline de modélisation
6. Entraînement et évaluation (Cross-Validation 5-fold)
7. Analyse du meilleur modèle
   ├── Graphiques de diagnostic (résidus, prédit vs réel)
   ├── Importances des features
   └── Erreur par type d'usage
8. Conclusion
```

---

## Données

- **Source :** Dataset de benchmarking énergétique de la ville de Seattle (2016)
- **Filtre appliqué :** Bâtiments non-résidentiels, non démolis
- **Taille après nettoyage :** ~1 400 bâtiments

Le chemin vers le fichier de données est configuré via un fichier `.env` :

```
DATA_REP=chemin/vers/repertoire
DATA_FILE=nom_du_fichier.csv
```

---

## Features utilisées

### Numériques
| Feature | Description |
|---------|-------------|
| `LogGFATotal` | log(surface totale + 1) |
| `PropertyGFATotal` | Surface totale brute |
| `GFAPerFloor` | Surface moyenne par étage |
| `BuildingAge` | Âge du bâtiment (2016 - YearBuilt) |
| `NumberofFloors` | Nombre d'étages |
| `NumberofBuildings` | Nombre de bâtiments sur la parcelle |
| `PropertyGFAParking` | Surface parking |
| `LargestPropertyUseTypeGFA` | Surface du principal usage |
| `ParkingRatio` | Part du parking dans la surface totale |
| `MainUseRatio` | Concentration sur l'usage principal |
| `ENERGYSTARScore` | Score ENERGY STAR (si disponible) |
| `HasEnergyScore` | Indicateur binaire : score ENERGY STAR disponible |
| `IsOldBuilding` | Bâtiment construit avant 1980 |
| `IsSingleBuilding` | Bâtiment unique sur la parcelle |

### Catégorielles
- `BuildingType` — Type de bâtiment
- `LargestPropertyUseType` — Usage principal
- `Neighborhood` — Quartier

---

## Modèles testés

| Modèle | Notes |
|--------|-------|
| **Ridge** | Régression linéaire régularisée (α=10) |
| **Random Forest** | 300 arbres, profondeur max 12 |
| **Gradient Boosting** | 300 arbres, learning rate 0.05 |
| **XGBoost** | 400 arbres, regularisation L1 |

Tous les modèles sont entraînés sur **log(cible + 1)** pour corriger l'asymétrie des distributions. Les outliers extrêmes (>99.5e percentile) sont retirés avant l'entraînement.

---

## Résultats

| Cible | Meilleur modèle | R² (test, log) | MdAPE |
|-------|----------------|:--------------:|:-----:|
| `TotalGHGEmissions` | Ridge / XGBoost | ~0.45–0.47 | ~55% |
| `SiteEnergyUse(kBtu)` | GBT / XGBoost | ~0.74 | ~28% |

### Principaux drivers
1. **Surface totale** (`LogGFATotal`) — variable dominante (~50–60% d'importance)
2. **Type d'usage** — hôtels, supermarchés et entrepôts consomment davantage que les bureaux
3. **Quartier** — effets locaux (âge du bâti, réseau de vapeur…)
4. **Âge du bâtiment** — bâtiments anciens (< 1980) globalement moins performants

### Pourquoi une telle différence entre les deux cibles ?

La consommation d'énergie est bien prédite par les caractéristiques structurelles (R² ~0.74). Les émissions CO₂ dépendent en plus du **mix énergétique** (gaz, électricité, vapeur) — une information non observable sans mesures, ce qui explique le plafond à R² ~0.47.

---

## Installation

```bash
# Cloner le dépôt
git clone <url-du-repo>
cd <nom-du-repo>

# Installer les dépendances
pip install pandas numpy matplotlib seaborn scikit-learn xgboost python-dotenv

# Configurer les variables d'environnement
cp .env.example .env
# Éditer .env avec le chemin vers les données

# Lancer le notebook
jupyter notebook
```

---

## Limites et pistes d'amélioration

**Limites actuelles :**
- Mix énergétique (électricité / gaz / vapeur) non observable → plafond naturel pour CO₂
- `ENERGYSTARScore` absent pour ~34% des bâtiments (imputation par médiane)
- Faible effectif (~1 400 bâtiments après nettoyage)

**Pistes d'amélioration :**
1. Intégrer des **données météo** (degrés-jours)
2. Récupérer le **type de chauffage** depuis d'autres sources
3. Optimiser les hyperparamètres via **Optuna / GridSearchCV** (+3–5 pts R² estimés)
4. Entraîner des **modèles spécialisés par famille d'usage**
5. Généraliser à **plusieurs années** (2015–2019)
6. Ajouter des **SHAP values** pour l'explicabilité au niveau du bâtiment
