# Descriptif
DetectPlayer permet de détecter quand le player passe dans une zone de détection. Dès que le player est détecté, l'évènement OnPlayerEnter est lancé.

# Setup
## Le détecteur
La zone de détection est composé:
* d'un Empty Object, 
* sur lequel vous mettez un composant de type Collider2D (BoxCollider2D, CircleCollider2D,...)<br>Il faut y préciser qu'il s'agit d'une Trigger (=déclencheur) en cochant le paramètre `IsTrigger`. A defaut, le collider fonctionnera comme une boite de collision et empêchera notre player de passer à travers.
* et ajouter le script DetectPlayer

![](https://i.imgur.com/e2IjXjR.png)

## Le Player
Il faut que sur le player, le Tag soit mis à `Player`.

![](https://i.imgur.com/buG6Tep.png)

# Paramétrage
## On Player Enter
Ici vous pouvez ajouter toutes les tâches à éxécuter lors de la détection du player.

## Only Work Once
Vous pouvez faire en sorte que la détection ne fonctionnera que 1 seul fois en cochant `Only Work Once`

### `void LoadScene(string sceneName)`
**Nom:** LoadScene

**Paramètres d'entrée:**<br>
_sceneName :_ le nom de la scène à charger, exemple `level01`

**Paramètre de sortie:**<br>
_aucun_<br>

**Exemple static (paramètre prévu "en dur"):**<br>
![](https://i.imgur.com/BknfYw7.png)

**Exemple dynamique (paramètre reçu de l'évènement):**<br>
Si l'évènement transmet un paramètre du même type que le paramètre d'entrée (ici donc un string/texte), il est possible de faire un appel avec paramètre dynamique (=celui transmis par l'évenement). On peut choisir un paramètre dynamic plutot que static en choisissant une méthode

![](https://i.imgur.com/x89uECd.png)

Ce qui apparait après le choix du paramètre en dynamique comme:<br>
![](https://i.imgur.com/MzCtJFb.png)<br>
**Remarquez l'absence d'un champ de saisie, contrairement à sa version static !**

### `void LoadScene(int sceneIndex)`
**Nom:** LoadScene

**Paramètres d'entrée:**<br>
_sceneIndex :_ l'index de la scène à charger, exemple `0`

**Paramètre de sortie:**<br>
_aucun_<br>

**Exemple static (paramètre prévu "en dur"):**<br>
![](https://i.imgur.com/mTdiij0.png)
