# Séries chronologiques

Une série chronologique représente l'évolution d'un phénomène dans le temps.
Cette partie propose des outils pour analyser ce type de données.
## Fonctionnalités disponibles
- Moyenne mobile
- Lissage exponentiel simple et double
- Etude de la tendance
- Décomposition additive et multiplicative
- Modèle auto-régressif
- Résumé d'une série temporelle 
- Seuillage par quantile(anomalies)
-  Test de chow (cassure)

Ces fonctions permettent de mettre en évidence la tendance, la saisonnalité et les variations irrégulières.
## Exemple simple
```{r}
x <- ts(rnorm(120) + sin(2*pi*(1/120), frequency = 12)
mm <- moyenne_mobile(x, k = 5)
plot(x)
lines(mm, lwd = 2)
```
La moyenne mobile permettra de lisser les fluctuations et de mieux visualiser la tendance générale de la série.

