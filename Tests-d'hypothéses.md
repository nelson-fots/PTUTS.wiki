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
x <- rnorm(30, mean = 10)
res <- test_moyenne(x, mu_zero = 10)
res$p.value
interpretation_test(res$p.value)
```

L'interprétation automatique permet de conclure simplement:
- rejet ou non de l'hypothèse nulle H0 en fonction de la p-value obtenue.



