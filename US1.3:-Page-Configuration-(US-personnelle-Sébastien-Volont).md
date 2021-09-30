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
