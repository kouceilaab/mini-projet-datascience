**Mini projet réalisé dans le cadre d'un module d'approfondissement à l'Intelligence Artificielle pour le niveau en Licence.
Ce projet traite des bases de Python pour la data et le Machine Learning avec l'utilsiation des biliothèques Numpy, 
Matplotlib et Pandas.**



# 🌸 Mini-projet Iris

Projet guidé de Python pour la data (pandas, matplotlib) sur le jeu de données Iris.

**Question : quelles mesures permettent de distinguer les trois espèces ?**

## Le jeu de données

Iris est l'un des jeux de données les plus célèbres de la data science. Il a été
collecté par le botaniste Edgar Anderson. Et on l'utilise souvent pour apprendre 
l'analyse de données.

- **150 fleurs**, 50 par espèce : *setosa*, *versicolor*, *virginica*
- **4 mesures** en cm : longueur et largeur des sépales, longueur et largeur des pétales
- Aucune valeur manquante
- Disponible directement dans scikit-learn (`load_iris`)

## Ce que demande le projet

6 étapes :

1. **Découvrir les données** : dimensions, types, valeurs manquantes, répartition des espèces
2. **Tracer la répartition** d'une mesure (histogramme)
3. **Comparer deux mesures** par espèce (nuage de points)
4. **Chiffrer** avec `groupby` (moyennes, min, max par espèce)
5. **Filtrer et compter** les fleurs selon des conditions
6. **Assembler une figure d'ensemble** (grille 2×2)

## Fichiers

- 📓 [mini-projet.ipynb](mini-projet.ipynb) : le notebook (code, résultats et graphiques)
- 📄 [mini-projet.pdf](mini-projet.pdf) : le projet en PDF

## Lancer le notebook

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook mini-projet.ipynb
```

## 👤 Auteur

Kouceila B.

