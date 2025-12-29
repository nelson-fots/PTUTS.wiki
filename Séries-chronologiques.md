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
#1.Création de la série temporelle, on utilise 1:120 pour créer une evolution temporelle
x <- ts(rnorm(120) + sin(2*pi*(1/120)), frequency = 12)
#2.Appelle de la fonction moyenne_mobile du package pour k=5
       mm <- moyenne_mobile(x, k = 5)
#3.Visualitation
       plot(x, main = "Lissage par moyenne mobile")
       lines(mm,col = "red", lwd = 2) #Ajout de la série lissée
```
La moyenne mobile permettra de lisser les fluctuations et de mieux visualiser la tendance générale de la série.

