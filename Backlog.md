# Matériel nécessaire
- Micro pc (wifi)
- Capteur de mouvement
- Capteur de température
- Relais pour prise électrique (transistor)
  
## US1: Support web
En tant qu'utilisateur, je souhaite pouvoir accéder aux informations de mes appareils connectés afin de pouvoir vérifier leurs bon fonctionnement.

### Technical Task 1: Mise en place d'une page HTML
### Technical Task 2: Mise en place d'une base de données
### Technical Task 3: Mise en place du backend

## US1.1: Connexion utilisateur

- En tant qu'utilisateur non connecté, je souhaite pouvoir me connecter avec mon identifiant et mon mot de passe associé à mon compte utilisateur afin d'accéder à mon espace personnel.

## US1.2: Page de données

- En tant qu'utilisateur authentifié, je souhaite pouvoir accéder à une page dédiée aux informations d'état de mes appareils sous forme de tableaux afin d'avoir une vue d'ensemble de mes appareils.

## US1.3: Page Configuration (US personnelle Sébastien Volont)

- En tant qu’utilisateur authentifié
- Je souhaite pouvoir (via une page) ajouter un widget qui me permettra de modifier la configuration (nom, consommation,..) de l'appareil sélectionné
- Afin de pouvoir adapter l'utilisation de l'appareil selon mes besoins.

### 1. Technical Tasks

- Création de l'API REST pour permettre l'utilisation des appels HTTP avec la méthode "PUT".

- Liaison entre le frontend et la base de données.

- Communication entre la box domotique et le site internet pour permettre de transmettre les changements effectués sur l'appareil.



### 2. Critère d'acceptation

- [ ] Pouvoir renommer le nom de l'appareil sélectionné

- [ ] Plusieurs champs de saisie sont disposés sur la page de configuration pour permettre de modifier un paramètre donné si cela est possible.

- [ ] Les paramètres impossibles à modifier sont grisés et est également indiqué par un texte affiché lors du survol de la souris sur ce paramètre.

- [ ] Un bouton "sauvegarder" permet de sauver la configuration active des champs modifiés sur la page de configuration d'un appareil spécifique.

### 3. Explication textuelle

Cette fonctionnalité permet à l'utilisateur de pouvoir configurer un appareil spécifique et de définir son fonctionnement selon ses besoins. Il peut donc par exemple définir une limite de puissance énergétique, modifier le nom de l'appareil, lui attribuer une couleur pour le distinguer des autres appareils disponibles,...

### 4. Prérequis

- L'utilisateur doit être authentifié.

- La liaison entre le frontend et backend doit être effectuée.

- Création de l'API REST permettant de modifier les informations dans la base de données à l'aide des appels HTTP avec la méthode PUT.

- Communication entre la box domotique et le site internet pour permettre de transférer les changements effectués sur l'appareil.

### 5. Emplacement

Le widget est présent et "attaché" au bloc représentant l'appareil dans la liste des appareils reconnus. Celui-ci est représenté par un bouton sous forme d'engrenage pour représenter les paramètres afin d'accéder à la page de configuration.

### 6. Maquette

(à venir)

### 7. Formulaire à remplir

Des champs de saisies sont disposés les un après les autres afin de permettre de modifier un paramètre donné. Ces formulaires peuvent seulement accepter certains types de données (chaines de caractères, nombres, booléen,...)

### 8. API utilisé pour mettre en place la US

L'API REST nous fournira la possibilité d'effectuer des requêtes HTTP avec la méthode « PUT » ce qui permettra de modifier les données existantes relatives à l'appareil sur la base de données.

### 9. Particularités techniques

### 10. Cas de réussite
En cas de réussite, un message de couleur verte s'affiche pour indiquer que les changements ont bien été effectués pour l'appareil X.

### 11. Cas d'échec
En cas d'échec, un message de couleur rouge s'affiche pour indiquer quel paramètre n'a pas pu être modifié et la raison (par exemple si un formulaire ne peut seulement accepter des chaines de caractères, le message indiquera que la saisie du champ X est invalide car il n'accepte seulement les valeurs textuelles.) 

## US1.4: Dashboard de contrôle

- En tant qu'utilisateur authentifié, je souhaite pouvoir voir la consommation énergétique de tous mes appareils sur un graphe, voir le nombre d'appareils allumés et éteints.

## US1.5: on/off appareil (US personnelle Séverin Robert)

- En tant qu’utilisateur authentifié
- Je souhaite pouvoir éteindre ou allumer un appareil à l’aide d’un bouton réversible sur un panneau de controle.
- Afin de pouvoir changer l’état de l’appareil à distance.

### 1. Technical Tasks

- Mise en place de la page html.

- Création de l'API REST pour permettre d'envoyer (requête PUT) une commande à la box.

- Liaison du frontend avec la base de données.



### 2. Critère d'acceptation

- [ ] L'état du bouton est automatiquement synchroniser avec l'état de l'appareil.

- [ ] Lorsqu'on clique sur le bouton qui permet de changer d'état de l'appareil, l'icône de couleur prend la couleur adéquate selon l'état (Rouge si l'état est passé à éteint et vert si il est passé à allumé.).

- [ ] Le bouton est facilement visible pour un appareil donné.

### 3. Explication textuelle

Cette fonctionnalité permet à l'utilisateur de pouvoir voir les états des appareils qu'il possède et de pouvoir les changer d'état.

### 4. Prérequis

- L'utilisateur doit être authentifié.

- La liaison entre le frontend et backend doit être effectuée.

- Création de l'API REST permettant de modifier les informations dans la base de données à l'aide des appels HTTP avec la méthode PUT.

- Communication entre la box domotique et le site internet pour permettre de transférer les changements effectués sur l'appareil.

### 5. Emplacement

La page est accéssible par le menu du site et se nomme "Gestion des états".

### 6. Maquette

(à venir)

### 7. Boutons

Chaque changement d'état se fait par un bouton spécifique qui est situé sur une "dalle" propre à l'appareil auquel il appartient. La page se présente donc comme un damier de dalles correspondent à chaque appareil.

### 8. API utilisé pour mettre en place la US

L'API REST nous fournira la possibilité d'effectuer des requêtes HTTP avec la méthode « PUT » ce qui permettra de modifier les données existantes relatives à l'appareil sur la base de données.

### 9. Particularités techniques

### 10. Cas de réussite
En cas de réussite, une notification de couleur verte s'affiche en bas à droite de l'écran pour indiquer que le changement d'état a bien été effectué pour l'appareil X.

### 11. Cas d'échec
En cas d'échec, un notification de couleur verte s'affiche en bas à droite de l'écran pour indiquer que le changement d'état n'a pas pu se faire et la raison (connexion perdue avec la box/problème au niveau du module).

## US1.6: Détails des appareils

-En tant qu’utilisateur authentifié, je souhaite pouvoir accéder à une page reprenant les informations détaillées d’un appareil donné (consommation, caractéristiques,...) en cliquant sur celui-ci sur la page d’observation.

## US1.7: La sécurité des appareils
En tant qu'utilisateur, je souhaite que les données de mes appareils soient sécurisés afin que celles-ci restent personnelles.

## [US1.7: Graphique consommation energétique](https://github.com/mwath/Integration/wiki/US-Graphique-consommation-%C3%A9nerg%C3%A9tique)
## US2: e-thermometer

En tant qu'utilisateur, je souhaite avoir accès en temps réel à le température d'un endroit dans ma maison.

### 1. Critères d'acceptation
La User Story est terminée lorsque l'utilisateur, une fois loggé sur le support web, peut accéder à la température d'une pièce possédant un capteur
Cas de réussite: Si l'utilisateur parvient à consulter la température
Cas d'échec: La température est erroné ou n'apparit pas.

### 2. Explication textuelle
L'objectif de cette fonctionnalité est de pouvoir informer l'utilisateur via le support web de la temperature d'un lieu ou se situe un capteur de température

### 3. Prérequis
Avant de pouvoir réaliser cette User Story, il faut avoir préalablement fait une interface de connexion.

### 4. Emplacement
Un widget une fois que l'utilisateur est connecté sur son dashboard.

### 5. Capture d'écran
![US2 maquette](https://i.imgur.com/zWFQglI.png)

### Technical Task 1: Configuration du capteur de température
### Technical Task 2: Récupération des données du capteur sur la domobox
### Technical Task 3: Affichage des données sur le support


## US3: Mode d'économie d'énergie
En tant qu'utilisateur, je souhaite pouvoir utiliser un mode d'économie d'énergie sur mes appareils afin de pouvoir diminuer ma consommation de manière minimale tout en permettant une utilisation fonctionnelle.

## US4: Appareils dynamiques
En tant qu'utilisateur, je souhaite automatiser le comportement des mes appareils connectés selon des paramètres donnés (tels que par exemple l'heure, la température,...).

## US5: Sauvegarde de rapports
En tant qu'utilisateur, je souhaite garder des sauvegarde de rapports quotidiens contenant les diverses informations de mes appareils à une date donnée afin de pouvoir constater d'éventuels changement.




