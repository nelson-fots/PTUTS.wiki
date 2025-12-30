# Séries chronologiques

Une série chronologique représente l'évolution d'un phénomène dans le temps.
Cette partie propose des outils pour analyser ce type de données.
## Fonctionnalités disponibles
### - moyenne_mobile():
Calcule une moyenne mobile afin de lisser une série temporelle et réduire les fluctuations de court terme.
Elle permet de mieux visualiser la tendance globale de la série.

### - lissage_exp_simple():
Applique un lissage exponentiel simple en donnant plus de poids aux observations récentes.
Cette méthode est adaptée aux séries sans tendance ni saisonnalité marquées.

### - lissage_exp_double():
Met en œuvre le lissage exponentiel double, qui prend en compte le niveau et la tendance.
Elle est utilisée lorsque la série présente une évolution croissante ou décroissante.

### - tendance_lineaire():
Estime une tendance linéaire par régression afin de résumer l’évolution globale de la série dans le temps.

### - tendance_non_lineaire():
Ajuste une tendance non linéaire, adaptée lorsque l’évolution de la série n’est pas correctement décrite par une droite.

### - modele_additif() / modele_multiplicatif():
Décomposent une série temporelle en tendance, saisonnalité et résidu.
Le modèle additif est utilisé lorsque l’amplitude de la saisonnalité est constante, tandis que le modèle multiplicatif est adapté aux variations proportionnelles au niveau de la série.

### - modele_auto_regressif():
Ajuste un modèle auto-régressif afin de modéliser la dépendance de la série à ses valeurs passées.
 
### - seuillage_quantile():
Permet de détecter ou de limiter l’influence des valeurs extrêmes à l’aide de seuils basés sur des quantiles(détection d'anomalies).

### -  test_chow_cassure():
Réalise un test de Chow afin de détecter une rupture structurelle dans l’évolution d’une série temporelle(cassure).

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

