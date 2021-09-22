# Description textuelle du projet

## Description du projet (Les objectifs et la valeur ajoutée du projet)

L'objectif de ce projet d'intégration est de créer un dispositif permettant de pouvoir centraliser et contrôler différents appareils d'une maison ou autre type de bâtiment. Ce type de dispositif porte le nom de box domotique et il existe déjà actuellement certaines applications 
telle que par exemple le logiciel « Home Assistant ». Ici l'idée serait donc d'y apporter des fonctionnalités innovantes et différentes en ayant un impact plus écologique sur l'environnement et de pouvoir contrôler ces appareils via une application web.

## Le client et les utilisateurs cibles

## Les fonctionnalités recherchées

1. Pouvoir contrôler à distance les appareils connectés à la box via une application web.

2. Récupérer les informations relatives aux appareils allumés à l'aide de différents types de capteurs (thermique, luminosité,..)

3. Afficher ces informations sous forme d'un « Dashboard » sur l'application web pour pouvoir surveiller la consommation.

4. Effectuer des sauvegardes de ces rapports pour constater d'éventuels changements par rapport à une date donnée.

5. Sécurisation de des données de consommation personnelles.

6. Pouvoir automatiser le comportement des appareils selon des paramètre données. (température, luminosité,..)

7. Possibilité d'utiliser un Mode d'économie d'énergie pour minimiser la consommation.


## Les technologies intégrées possibles

- Wi-Fi

Le Wi-Fi permet un échange rapide de grandes quantités de données mais malheureusement celui-ci consomment énormément d'énergie, c'est pourquoi il n'est pas préférable de l'utiliser dans le cadre de notre projet.
 
- Bluetooth

Le bluetooth est reconnu pour être facilement configurable et compatible avec un grand nombre d'appareils mais celui-ci ne peut maintenir un système complet de domotique car celui-ci est limité en portée et surtout car il ne permet pas les communications et interactions entre appareils.

- Z-WAVE

Protocole de communication radio de faible puissance qui permet aux appareils de communiquer entre eux s'ils sont compatibles. Cette solution permet un échange d'information sécurisée.

- Zigbee

Similaire à Z-wave, zigbee est également un protocole radio de faible puissance qui permet un plus grand nombre d'échange de données mais qui est plus limité en terme de portée. 

- L’ENOCEAN 

Enocean consomme peu d'énergie et fournit un module qui ne nécessite pas de piles et n'est donc pas énergivore

Zigbee, Z-WAVE et ENOCEAN sont intéressants dans notre projet car ils sont dédiés à la domotiques et consomment peu d'énergie. Ils présentent tous des avantages et des inconvénients.

## Les contraintes possibles

- Nécessité de posséder un microcontrôleur comme par exemple le « Raspberry pi » qui est un ordinateur de taille réduite contenant des composants tels qu'un port USB, des sorties audio et vidéo, une sortie HDMI, des emplacements de stockage et bien plus encore. C'est donc un outil puissant permettant de pouvoir réaliser la plupart des fonctionnalités de ce projet.

- Pouvoir utiliser un réseau local existant.

- Nécessité de posséder un ordinateur.

## Les solutions existantes sur le marché et nos différences

- « Home Assistant », openHAB, Domoticz et Jeedom.


## Source : 

- https://www.frandroid.com/produits-android/maison-connectee/821399_domotique-tout-comprendre-aux-protocoles-pour-la-maison-connectee

- https://projetsdiy.fr/bien-debuter-domotique-materiels-serveur-protocoles-choisir/