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

## Suivi MLflow (normalisation standard)

| Modèle | seuil | PR AUC (CV) | cout_val | cout_test |
|---|---|---|---|---|
| hgb | 0.10 | 0.430 | 28 800 € | 28 955 € |
| rf | 0.15 | 0.417 | 29 655 € | 29 890 € |
| logreg | 0.10 | 0.390 | 32 165 € | 31 605 € |
| knn | 0.10 | 0.337 | 32 290 € | 33 275 € |

**1. Quel modèle choisissez-vous, et pourquoi ?**

hgb : c'est le coût de validation le plus bas (28 800 €, soit 855 € de moins que rf), et il a aussi la meilleure PR AUC. Le coût annoncé sur le test est de 28 955 €.

**2. Pourquoi choisir sur cout_val et pas sur cout_test ?**

Le test ne sert qu'à annoncer le résultat final. Si on choisit le modèle avec, le coût annoncé devient trop optimiste, car le choix a été fait en regardant ces données. On choisit sur la validation, puis on mesure une seule fois sur le test.

## Registre de modèles

`@champion` : version 2, hgb (28 800 €) · `@challenger` : version 3, rf (29 655 €)

**1. Pourquoi l'API de la séance 5 chargera-t-elle @champion, et non version 2 ?**

Une version ne change jamais : si un meilleur modèle devient la version 5, une API qui charge « version 2 » devrait être modifiée et redéployée. L'alias, lui, se déplace dans le registre : l'API charge toujours `models:/bank-marketing@champion`, sans toucher à son code. Pour revenir en arrière, il suffit de remettre l'alias sur l'ancienne version.

**2. Pourquoi le challenger doit-il être un autre type de modèle ?**

Un autre réglage du même modèle aurait les mêmes faiblesses et se tromperait sur les mêmes clients : ce ne serait pas une vraie solution de secours. Un autre type (rf au lieu de hgb) fait des erreurs différentes et reste utilisable si le champion pose problème.
