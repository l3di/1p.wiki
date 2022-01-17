Pour l'utilisation des ScriptableObject sur un composant, il y a plusieurs possibilités:
* soit il écrit dedans
* soit il s'abonne aux modifications, afin d'être prévenu quand le contenu à changer.

# Basic
## ______ObjectSubscriber
_variantes: BoolObjectSubscriber, FloatObjectSubscriber, IntObjectSubscriber, StringObjectSubscriber, StringListObjectSubscriber_

Les composants basiques ne font que s'abonner au ScriptableObject et déclencher un évènement quand cette valeur change, avec cette nouvelle valeur comme paramètre.

Si le scriptableObject contient un booléen, un entier ou une valeur à virgule, 2 évènements sont déclenchés au changement de la valeur.
* **OnValueUpdate** qui transmets la valeur en question
* **OnValueUpdateAsString** qui transmis la valeur mais sous forme de texte (nécessaire pour pouvoir mettre cette valeur dans un champs texte par exemple)

![](https://i.imgur.com/SzTpKNh.png)

# Generique
## _____ValueReached
_variantes: FloatValueReached, IntValueReached_

Permet de détecter quand la valeur du ScriptableObject renseigné atteint une valeur cible.
Dès que la valeur est atteinte, l'évènement est déclenché.

![](https://i.imgur.com/jt5PiDB.png)

### Paramétrage

**So Object:** <br>
Le scriptable object du type correspondant au composant(Float ou Int, selon le composant)<br>

**Target Value:** <br>
Valeur cible à atteindre<br>

**is Counting Up Value:**<br>
Est-ce que qu'on incremente la valeur jusqu'à la valeur cible? (en somme est-ce qu'on doit détecter si on passe au dessus ou en dessous de cette valeur)

## Use_____Resource
_variantes: UseFloatResource, UseIntResource, UseBoolResource, UseStringResource_

Permet de vérifier si on a certaines ressources (peut être des éléments collectés) stockés dans un ScriptableObject, et de les utiliser le cas échéant. Si plusieurs types de ressources sont nécessaires, enchainez les vérifications de disponibilité `Has(___)` avant d'enchainer les utilisation/consommation `Use(___)`.

![](https://i.imgur.com/hnF3dkg.png)

### Paramétrage

**Resource To Use:** <br>
Le scriptable object de ce que l'on souhaite utiliser ou vérifier la disponibilité<br>

**OnAvailable:** <br>
Évènement déclenché quand la vérification de disponibilité constat que la ressource est bien disponible<br>

**OnUsageSucceeded:**<br>
Évènement déclenché quand la vérification de disponibilité et l'utilisation des ressources demandées ont pu d'effectuer avec succès.

### Actions disponibles
`Has(___)`: permet de vérifier la disponibilité de la ressources (en quantité suffisante, si nécessaire). En cas de réussite l'évènement `onAvailable` est déclenchée.<br>
`Use(___)`: Vérifie la disponibilité et utilise (soustrait la quantité demandée) de la ressource. En cas de réussite l'évènement `onUsageSucceeded` est déclenchée<br>


# Specifique
## Scoring
![](https://i.imgur.com/twMrTtZ.png)
### Description
Permet de calculer le score à partir de 1 ou plusieurs ScriptableObject (`IntObject`, `FloatObject` ou `BoolObject`).

### Paramétrage
**Base Score (float)** : le score à définir au départ de votre jeu

**Score Items (IScore)** : La liste des scriptableObject de type `IntObject`, `FloatObject` ou `BoolObject` devant être pris en compte pour le calcul du score.

### Actions disponibles
_aucune_

## Timer
![](https://i.imgur.com/2SO6Ugi.png)
### Description
Permet de compter ou décompter du temps, en combinaison avec le composant FloatOnValueReached, il est possible de détecter quand on arrive à 0 (en cas de décompte) ou à une valeur cible (dans le cas d'un fonctionnement de chronomètre)

### Paramétrage
**Time** : Le scriptableObject de type FloatObject qui contient la valeur actuelle du compteur (obligatoire)

**Is Count Down Timer (bool)** :  Est-ce un minuteur qui décompte?

**Base Value In Seconds (float)**  :  Valeur de départ

**Launch On Start (bool)**  :  Démarrer dès le lancement (automatique), si faux il faut lancer le timer manuellement (avec la méthode `StartTimer`).

### Actions disponibles
`StartTimer`
`Resume`
`Stop`
`ResetTime`

## CheckPoint
![](https://i.imgur.com/loqyXZK.png)
### Description
* Sauvegarde la position du checkpoint dans un Vector3Object quand le player passe dans le Trigger.<br>
* Permet d'appliquer cette position sur l'objet de votre choix avec la méthode `ResetPosition`

### Prérequis
* Un collider paramétré comme trigger (`isTrigger` coché)

### Paramétrage
**checkpoint Object** : Le scriptableObject de type Vector3Object qui contient la valeur de position du dernier checkpoint (obligatoire)<br>
**OnPlayerEnter/OnPlayerExit** : Évènements vous permettent de déclencher d'autres actions que la sauvegarde automatique de la position du checkpoint

### Actions disponibles
`SavePosition` : Sauvegarde la position du checkpoint actuel (automatique quand le player rentre dans le trigger).<br>
`ResetPosition` : Applique la dernière position sauvegardée à l'objet renseigné.

### Recharger la position après un rechargement de la scène
Si vous souhaitez recharger la position du dernier checkpoint au chargement de la scène, vous pouvez placer le composant `CheckPointCheckOnLoad` sur votre player et y renseigner le `Vector3Object` (ScriptableObject) qui contient cette position.