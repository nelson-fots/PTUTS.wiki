# Tests d'hypothéses

Cette partie du package regroupe les principaux test statistiques vus dans le cadre du BUT 2 Sciences des données.

## Tests disponibles

### - test_moyenne():
Teste si la moyenne d’un échantillon est égale à une valeur de référence.

### - test_comparaison_moyenne():
Compare les moyennes de deux échantillons indépendants ou appariés.

### - test_variance():
Compare les variances de deux échantillons.

### - test_normalite():
Teste si un échantillon suit une loi normale.

### - test_khi_deux():
Réalise un test du Khi-deux pour étudier une indépendance ou une adéquation à une loi théorique.

### - test_probabilite():
Effectue un test binomial exact sur une probabilité.

### - interpretation_automatique():
Propose une interprétation automatique des résultats d’un test statistique à partir de la p-value.
Elle indique clairement si l’hypothèse nulle est rejetée ou non, dans un langage accessible aux étudiants.

### - ic_mean():
- Principe:
La fonction ic_mean() calcule un intervalle de confiance pour la moyenne d’un échantillon en utilisant la loi de Student. Elle permet d’estimer une plage de valeurs dans laquelle la moyenne réelle de la population a de fortes chances de se situer, compte tenu des données observées.

- Interprétation:
Plus la taille de l’échantillon est grande, plus l’intervalle de confiance est étroit. Si une valeur de référence appartient à cet intervalle, elle est compatible avec les données observées. Cette fonction complète naturellement les tests de moyenne en apportant une information sur l’incertitude de l’estimation.

### - ic_variance(): 
- Principe:
La fonction ic_variance() calcule un intervalle de confiance pour la variance d’un échantillon à partir de la loi du Khi-deux. Elle repose sur l’hypothèse que les données suivent une loi normale, condition classique dans l’estimation de la variance.

- Interprétation:
L’intervalle obtenu donne une estimation de la dispersion réelle des données. Un intervalle large indique une forte incertitude, souvent liée à un faible nombre d’observations. Cette fonction est particulièrement utile pour compléter les tests portant sur la variance.

Les fonctions proposées ont été sélectionnées afin de couvrir les notions essentielles du programme de BUT Science des Données, tout en restant simples, cohérentes et pédagogiques.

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



