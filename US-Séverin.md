## US1.8: Liste des appareils (US personnelle Séverin Robert)

- En tant qu'utilisateur authentifié, 
- Je souhaite avoir un visuel général de tous les appareils que je possède
- Afin de pouvoir surveiller facilement leurs états générals.

### 1. Technical Tasks

- Mise en place de la page html.

- Création de l'API REST pour permettre d'envoyer (requête PUT) une commande à la box.

- Création de l'API REST pour permettre de recevoir (requête GET) les données de la box.

- Liaison du frontend avec la base de données.



### 2. Critère d'acceptation

- [ ] Tous les appareils sont présents sur la page.

- [ ] Les appareils peuvent être allumé/éteint par la partie haut à droite.

- [ ] Une notification apparait pour informer tous problème.

### 3. Explication textuelle

Cette fonctionnalité permet à l'utilisateur de pouvoir voir les états des appareils qu'il possède et de pouvoir les changer d'état. Il peut également accéder aux détails de chaque appareil en cliquant sur la dalle concernée.

### 4. Prérequis

- L'utilisateur doit être authentifié.

- La liaison entre le frontend et backend doit être effectuée.

- Création de l'API REST permettant de modifier les informations dans la base de données à l'aide des appels HTTP avec la méthode PUT.

- Communication entre la box domotique et le site internet pour permettre de transférer les changements effectués sur l'appareil.

### 5. Emplacement

La page est la page d'accueil du site et est accéssible par le menu du site et se nomme "Liste des appareils".

### 6. Maquette

(à venir)

### 7. La page

La page se présente comme un damier de dalles correspondant à chaque appareil. Chaque dalle possède un bouton ON/OFF en haut à droite, une image représentant le type de l'appareil (ex:prise/thermomètre), le nom que l'utilisateur à donné à l'appareil.

### 8. API utilisé pour mettre en place la US

L'API REST nous fournira la possibilité d'effectuer des requêtes HTTP avec la méthode « PUT » ce qui permettra de modifier les données existantes relatives à l'appareil sur la base de données et recevoir des données sur l'appareil (nom, type, état).

### 9. Particularités techniques

### 10. Cas de réussite
En cas de réussite du changement d'état, une notification de couleur verte s'affiche en bas à droite de l'écran pour indiquer que le changement d'état a bien été effectué pour l'appareil X.

### 11. Cas d'échec
En cas d'échec, un notification de couleur rouge s'affiche en bas à droite de l'écran pour indiquer que le changement d'état n'a pas pu se faire et la raison (connexion perdue avec la box/problème au niveau du module).