## Exemple de jeu de données
Jeu de données utilisé : ts_visiteurs

Le jeu de données ts_visiteurs représente le nombre mensuel de visiteurs d’un site web sur plusieurs années.

Il a été construit dans un objectif pédagogique afin de :

- illustrer les méthodes d’analyse de séries chronologiques ;
- permettre l’application cohérente de l’ensemble des fonctions du package ;
- faciliter la compréhension des résultats par les étudiants.

## Caractéristiques du jeu de données

- fréquence : mensuelle (12 observations par an) ;
- présence d’une tendance croissante ;
- présence d’une saisonnalité annuelle ;
- ajout d’un bruit aléatoire modéré.

Ce jeu de données est utilisé comme support commun dans la documentation, les exemples et les démonstrations.


## Chargement du jeu de données
Aprés avoir charger le package avec library(fonctions2A), vous pouvez charger notre jeu de données et essayer de regarder la visualisation proposée.

```{r}
data(ts_visiteurs)
plot(ts_visiteurs)
```

## Application des fonctions
- Visualisation de la série : 
<img width="557" height="322" alt="Image" src="https://github.com/user-attachments/assets/5429369d-eed4-4939-bd2c-984309b13e66" />

- La fonction moyenne_mobile() : 
<img width="529" height="327" alt="Image" src="https://github.com/user-attachments/assets/11af7be3-18f2-440f-8548-bb1b0391629a" />

- La fonction lissage_exp_simple() : 
<img width="557" height="331" alt="Image" src="https://github.com/user-attachments/assets/2a64d54d-ea97-4cb1-a492-d32ead720d90" />


- La Fonction lissage_exp_double
<img width="556" height="337" alt="Image" src="https://github.com/user-attachments/assets/120b24dc-ea6a-47c0-a669-7296ce1a50c5" />

- La fonction modele_additif() : 
<img width="523" height="332" alt="Image" src="https://github.com/user-attachments/assets/87b0188c-ef70-4823-b594-bbf2d4e8fa02" />


## Intérêt pédagogique

L’utilisation d’un jeu de données unique permet aux étudiants de se concentrer sur les méthodes statistiques plutôt que sur la compréhension de plusieurs contextes différents.