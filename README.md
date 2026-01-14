# Checkpoint – Data Structures and Procedural Programming

---

## Problème 1 : Somme des éléments distincts

### Description
Étant donné deux ensembles d’éléments représentés par des tableaux,
calculer la somme de tous les éléments distincts.
Un élément est dit distinct s’il est présent dans un seul des deux ensembles.

### Exemple
Ensemble 1 : [3, 1, 7, 9]  
Ensemble 2 : [2, 4, 1, 9, 3]  

Éléments distincts : 7, 2, 4  
Résultat : 13

---

### Algorithme : SommeDistincte

Variables :
- A, B : tableaux d’entiers
- n1, n2 : entiers (tailles des tableaux)
- somme, i, j : entiers
- trouve : booléen

Début
- somme ← 0

- Pour i de 0 à n1 − 1 faire
    - trouve ← faux
    - Pour j de 0 à n2 − 1 faire
        - Si A[i] = B[j] alors
            - trouve ← vrai
        - FinSi
      FinPour
    - Si trouve = faux alors
        - somme ← somme + A[i]
      FinSi
  FinPour

- Pour i de 0 à n2 − 1 faire
    - trouve ← faux
    - Pour j de 0 à n1 − 1 faire
        - Si B[i] = A[j] alors
            - trouve ← vrai
        - FinSi
      FinPour
    - Si trouve = faux alors
        - somme ← somme + B[i]
      FinSi
  FinPour

- Afficher somme
Fin

---

## Problème 2 : Produit scalaire et orthogonalité

### Description
Écrire une procédure qui calcule le produit scalaire de deux vecteurs.
Ensuite, déterminer si deux vecteurs sont orthogonaux.
Deux vecteurs sont orthogonaux si leur produit scalaire est nul.

---

### Procédure : dot_product (passage par adresse)

Procédure dot_product(v1, v2 : tableaux d’entiers, n : entier, ps : entier)

Début
- ps ← 0
- Pour i de 0 à n − 1 faire
    - ps ← ps + (v1[i] × v2[i])
  FinPour
Fin

---

### Algorithme : TestOrthogonalité (avec procédure)

Variables :
- v1, v2 : tableaux d’entiers
- n, ps : entiers

Début
- Appeler dot_product(v1, v2, n, ps)

- Si ps = 0 alors
    - Afficher "Les vecteurs sont orthogonaux"
  Sinon
    - Afficher "Les vecteurs ne sont pas orthogonaux"
  FinSi
Fin

---

### Fonction : dot_product (retour de valeur)

Fonction dot_product(v1, v2 : tableaux d’entiers, n : entier) : entier

Variables :
- ps, i : entiers

Début
- ps ← 0
- Pour i de 0 à n − 1 faire
    - ps ← ps + (v1[i] × v2[i])
  FinPour
- Retourner ps
Fin

---

### Algorithme : TestOrthogonalité (avec fonction)

Variables :
- v1, v2 : tableaux d’entiers
- n, ps : entiers

Début
- ps ← dot_product(v1, v2, n)

- Si ps = 0 alors
    - Afficher "Les vecteurs sont orthogonaux"
  Sinon
    - Afficher "Les vecteurs ne sont pas orthogonaux"
  FinSi
Fin
