🎒 Knapsack Problem – Java (Backtracking & Dynamic Programming)
📌 Description

Ce projet implémente deux approches classiques pour résoudre le problème du sac à dos (Knapsack Problem) en Java :

🔍 Backtracking (énumération exhaustive optimisée)

⚡ Programmation dynamique (approche pseudo-polynomiale)

Ce travail a été réalisé dans le cadre d’un TP d’algorithmique.

🧠 Problème

Étant donné :

un ensemble de n objets avec :

un poids p₁, p₂, ..., pₙ

une valeur v₁, v₂, ..., vₙ

un sac à dos de capacité maximale c

🎯 Objectif :

Trouver un sous-ensemble d’objets maximisant la valeur totale, sans dépasser la capacité du sac.

Ce problème est NP-complet, ce qui signifie qu’il n’existe pas d’algorithme polynomial connu pour le résoudre dans tous les cas.

🔁 Approche 1 : Backtracking
💡 Principe

Explorer tous les sous-ensembles possibles d’objets tout en respectant la contrainte de capacité.

🚀 Optimisations

Élagage des branches inutiles (pruning)

Arrêt anticipé si une solution ne peut pas dépasser la meilleure actuelle

Tri des objets selon le ratio valeur / poids pour améliorer l’efficacité

✅ Avantages

Donne toujours la solution optimale

❌ Inconvénients

Très coûteux (exponentiel)

⚙️ Approche 2 : Programmation Dynamique
💡 Principe

Construire une table A(i, p) où :

i = nombre d’objets considérés

p = capacité du sac

👉 A(i, p) représente la valeur maximale atteignable avec les i premiers objets et une capacité p.

🔢 Formule de récurrence

Si le poids de l’objet i+1 est inférieur ou égal à p :

A(i+1, p) = max(A(i, p), A(i, p - pᵢ₊₁) + vᵢ₊₁)

Sinon :

A(i+1, p) = A(i, p)

📏 Dimensions de la table

Lignes : n + 1

Colonnes : c + 1

🔍 Reconstruction de la solution

On remonte dans la table :

Si A(i, p) == A(i-1, p) → objet non pris

Sinon → objet pris