# Tests d'hypothéses

Cette partie du package regroupe les principaux test statistiques vus dans le cadre du BUT 2 Sciences des données.

## Tests disponibles

- Test de moyenne(1 échantillon)
- Test de comparaison de moyennes(2 échantillons)
- test de variance
- Test de normalité
- Test du khi-deux
- Test de probabilité 
- Interprétation automatique des résultats

## Exemple
```{r}
#1.Générer 30 valeur à l'aide de rnorm , mu0 = 10
x <- rnorm(30, mean = 10)
#2.Utilisation de la fonction test_moyenne du package(pour savoir si mu = mu0(10), H0)
res <- test_moyenne(x, mu0 = 10)
#3.Extraction de la p-value
res$p.value
#4.Savoir quelle décision prendre, rejet ou non de H0
interpretation_test(res$p.value)
```

L'interprétation automatique permet de conclure simplement:
- rejet ou non de l'hypothèse nulle H0 en fonction de la p-value obtenue.



