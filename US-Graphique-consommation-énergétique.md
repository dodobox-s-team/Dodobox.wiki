En tant qu'utilisateur authentifié je souhaite pourvoir voir un graphique de la consommation énergétique de l appareil afin de surveiller ma consommation.

# Description:
Un graphique qui affiche la consommation en temps réel de l appareils et sur les semaine passée.


# Condition de complétion:
* Via la page détail d'un appareil, l'utilisateur authentifié doit être capable de :
* Pouvoir voir la consommation en temps réel de l'appareil
* Pouvoir voir la consommation de l'appareil de manière hebdomadaire

# Technical Task
* Crée la route pour obtenir les donnée
* Construire le graphique sur base des données
* le graphique peut afficher les données de la semaine du mois.

# Objectif:
L'objectif de cette US est de mettre en place des graphique pour surveiller sa consommation énergétique

# Prérequis:
L'utilisateur doit être identifier.
La page détail des appareils doit être accessible.

# Maquette
![](https://github.com/mwath/Integration/blob/main/image/consommation.jpg)
Récupérer les information de la consommation énergétique de l appareil en question.
Liaison avec la base de donnée pour pouvoir les stocker dedans.

# Erreurs possibles:
* L'appareil n'est pas accessible pour récolter les donnée
Marqué que les information ne sont pas connue ou pas accessible
* Les données récoltées sont erronées
Marqué que les donnée reçu ne sont pas sous la bonne forme 
* Erreur lors de requête a la base de donnée