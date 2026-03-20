# PBC Survival Classification

> Prédiction du statut de survie de patients atteints de cirrhose biliaire primitive (PBC)  

---

## Contexte médical

La cirrhose biliaire primitive (PBC) est une maladie chronique du foie qui se détériore progressivement. À partir de données cliniques et biologiques, on cherche à prédire le statut final du patient :

| Statut | Signification | Proportion |
|---|---|---|
| `C` | Toujours en vie (Censored) | 67% |
| `D` | Décédé (Deceased) | 30% |
| `CL` | Transplanté (Censored after liver transplant) | 3% |


---

## 🔍 Démarche

### 1. EDA
- Dataset : 15 000 patients, 19 variables cliniques et biologiques
- Valeurs manquantes importantes : Cholesterol et Tryglicerides (~56%), variables cliniques (~43%)
- Classes déséquilibrées : CL très minoritaire (3%)
- Outliers sévères détectés sur Bilirubin, Copper, Alk_Phos, SGOT

### 2. Preprocessing
- Encodage des variables catégorielles (Y/N → 1/0, Edema → 0/0.5/1)
- Imputation par la médiane — robuste aux outliers
- Scaling pour la Logistic Regression uniquement

### 3. Feature Engineering
- Transformation log sur les variables avec outliers sévères
- Création du ratio `Bilirubin / Albumin` — capture la dégradation globale du foie
- Conversion de l'âge en années

### 4. Modèles
Cross-validation 5 folds, métrique : Log-Loss

| Modèle | Log-Loss |
|---|---|
| **XGBoost** | **0.3925**  |
| LightGBM | 0.4028 |
| Random Forest | 0.4434 |
| Logistic Regression | 0.4727 |

---

## Features les plus importantes

| Variable | Importance | Rôle médical |
|---|---|---|
| Bilirubin | 20.6% | Capacité du foie à éliminer ses déchets |
| Prothrombin | 20.1% | Temps de coagulation du sang |
| Stage | 10.2% | Stade de progression de la maladie |
| Ascites | 4.8% | Accumulation de liquide dans l'abdomen |
| Edema | 4.4% | Rétention d'eau |

---

## Résultats

XGBoost prédit correctement la grande majorité des patients C et D. La classe CL reste difficile à prédire en raison de son faible effectif — les transplantations sont des cas rares et atypiques, ce qui reflète la réalité médicale.

L'erreur la plus critique concerne 745 patients décédés classés comme censurés — une piste d'amélioration serait d'utiliser SMOTE ou `class_weight` pour mieux gérer le déséquilibre des classes.


