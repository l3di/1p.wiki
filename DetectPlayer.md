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

![](https://i.imgur.com/rEq1p2R.png)

## On Player Enter
Ici vous pouvez ajouter toutes les tâches à exécuter quand votre player rentre dans la zone.
L'évenement ne fourni pas de paramètre, il n'y a donc pas d'appels dynamiques de disponibles. (voir intro)

## On Player Exit
Ici vous pouvez ajouter toutes les tâches à exécuter quand votre player sort de la zone.
L'évenement ne fourni pas de paramètre, il n'y a donc pas d'appels dynamiques de disponibles. (voir intro)

## Only Work Once
Vous pouvez faire en sorte que la détection ne fonctionnera que 1 seul fois en cochant `Only Work Once`

# Variantes
## DetectPlayerAndWaitForInput
## DetectPlayerInWater
_(anciennement `Water`)_

Version spécifique du [Detect Player](https://github.com/l3di/1p/wiki/DetectPlayer) qui appelles les bonnes méthodes sur le Player pour lui dire qu'il est dans l'eau.<br>En somme, les deux ci-dessous sont équivalent:

![](https://i.imgur.com/Q6bNPWy.png) >> ![](https://i.imgur.com/FtugrtX.png)

Les évènements vous permettent d'effectuer d'autres actions lors de la détection.

## DetectPlayerOnLadder
_(anciennement `Ladder`)_

Version spécifique du [Detect Player](https://github.com/l3di/1p/wiki/DetectPlayer) qui appelles les bonnes méthodes sur le Player pour lui dire qu'il est sur une échelle.<br>En somme, les deux ci-dessous sont équivalent:

![](https://i.imgur.com/OCLo2Tk.png) >> ![](https://i.imgur.com/aNRzoIQ.png)

Les évènements vous permettent d'effectuer d'autres actions lors de la détection.

## DetectPlayerPickup