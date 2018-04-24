Pour "simuler" un match à partir de la force de deux équipes,
on peut faire un tirage aléatoire. Ce tirage aléatoire, selon la force de chacune des deux équipes, sera pris en  compte différemment.

Si l'équipe 1 est plus forte que l'équipe 2, sa probabilité de victoire sera supérieure à 50%, à l'inverse, si elle est plus faible, sa probabilité de victoire sera inférieure à 50%. Les probabilités étant toujours entre 0% et 100% on choisira une fonction mathématique qui a une forme EN '## s' par exemple, une fonction sigmoïde (1/(1+exp(-x)) ou tanh:

![Sigmoïde](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f1/Sigmoid-function.svg/500px-Sigmoid-function.svg.png)

Pour le paramètre (x) de la fonction, il faudra le définir par rapport à la force des deux équipes, la fatigue, ...

