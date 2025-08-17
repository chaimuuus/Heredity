
![Description de l'image](image.png)

---

Type de modèle

C’est un réseau bayésien (Bayesian Network) :

Nœuds (variaon bles aléatoires) :

Gene (0, 1 ou 2 copies d’un gène)

Trait (oui ou non, selon si le gène s’exprime)

Arcs (flèches) :

De Gene → Trait : les gènes influencent la probabilité d’avoir le trait.

Des parents (Gene_mother, Gene_father) → Gene_child : les gènes d’un enfant dépendent de ceux de ses parents.


--------------------------------------------------

# 🧬 Heredity - Probabilistic Inference Project

## 📌 Description
Ce projet est une **simulation probabiliste en IA** permettant de calculer la probabilité que chaque personne d’une famille :
- possède **0, 1 ou 2 copies d’un gène**,
- manifeste ou non un **trait particulier** (ex. surdité génétique).

Il utilise les **lois de probabilité conditionnelle** et de **Bayes** pour déduire la transmission des gènes de parents à enfants.

---

## ⚙️ Comment ça marche ?
1. **Entrée des données (`.csv`)**  
   Exemple `family0.csv` :
   ```csv
   name,mother,father,trait
   Harry,Lily,James,
   James,,,1
   Lily,,,0


trait = 1 → la personne manifeste le trait

trait = 0 → la personne ne manifeste pas le trait

trait vide → inconnu (le programme l’inférera)

Probabilités de base (simplifiées dans heredity.py):
PROBS = {
    "gene": {
        2: 0.01,   # probabilité a priori d’avoir 2 copies
        1: 0.03,   # probabilité a priori d’avoir 1 copie
        0: 0.96    # probabilité a priori d’avoir 0 copie
    },
    "trait": {
        2: { True: 0.65, False: 0.35 },
        1: { True: 0.56, False: 0.44 },
        0: { True: 0.01, False: 0.99 }
    },
    "mutation": 0.01  # probabilité de mutation spontanée
}