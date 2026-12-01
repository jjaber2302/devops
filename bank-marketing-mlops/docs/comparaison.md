# Comparaison des modèles

## PR AUC en validation croisée (train, 3 plis)

| Modèle | standard | robust | minmax |
|---|---|---|---|
| logreg | 0.390 | 0.390 | 0.390 |
| hgb | 0.430 | 0.430 | 0.430 |
| rf | 0.417 | 0.417 | 0.417 |
| knn | 0.337 | 0.317 | 0.351 |

## Meilleur réglage

| Modèle | standard | robust | minmax |
|---|---|---|---|
| logreg | C=1 | C=1 | C=1 |
| hgb | learning_rate=0.05, max_depth=None | idem | idem |
| rf | max_depth=None, min_samples_leaf=5 | idem | idem |
| knn | n_neighbors=100 | n_neighbors=50 | n_neighbors=100 |

## Questions

**1. Quel modèle la normalisation ne change-t-elle pas ? Lequel change-t-elle le plus ?**

Elle ne change pas hgb ni rf : un arbre coupe une colonne à un seuil, et changer l'échelle ne change pas l'ordre des valeurs, donc les mêmes coupes sont trouvées. logreg ne bouge pas non plus car ses poids s'adaptent à l'échelle de chaque colonne. knn change le plus (0.317 à 0.351) : il compare des distances, et une colonne à grande échelle pèse plus que les autres.

**2. Pourquoi knn est-il le moins bon avec RobustScaler ?**

Plus de 75 % des clients ont `pdays = -1`, donc le 1er et le 3e quartile valent -1 et l'écart interquartile est nul. RobustScaler ne divise alors pas la colonne : `pdays` va de 0 à 872 (et `previous` de 0 à 58), alors que les autres colonnes restent autour de quelques unités. Ces deux colonnes écrasent les autres dans le calcul des distances.

**3. En standard, le meilleur k de knn est 100, le bord de la grille. Que faire ?**

Le vrai meilleur k est peut-être plus grand. Il faut élargir la grille (150, 200, 300…) et relancer, jusqu'à ce que le meilleur k ne soit plus au bord.

**4. Pourquoi chercher sur le train seulement ?**

La validation sert à choisir le modèle et le seuil, le test à annoncer le résultat final. Régler les hyperparamètres sur l'un des deux ferait fuir de l'information : le score deviendrait trop optimiste et on ne pourrait plus mesurer honnêtement le modèle. La validation croisée sur le train suffit pour régler.
