# Création

Il y a actuellement 6 types de valeurs de base que vous pouvez gérer par un scriptable object:
* Bool: un booléen (vrai/faux)
* Float: une valeur numérique à virgule (ex. 1.5)
* Int: un valeur numérique entière (ex. 5)
* String: une lettre/un mot/une phrase (ex. "Niveau1")
* StringList: une liste de string
* Vector3: un vecteur 3 (x,y,z)

Ainsi qu'un certain nombre plus avancés:
* InventoryItem: Un objet qui permet de décrire la gestion d'un item (dans notre inventaire et à l'usage)
* HandWeapon: un item d'inventaire spécifique pour les armes de poing

Vous pouvez créer chacun de ces types de scriptableObject par le menu `Assets > Create > ScriptableObject > `

![](https://i.imgur.com/wVm9gNv.png)

Vous reste ensuite à lui donner un nom afin d'identifier l'information que vous stockez dedans.

![](https://i.imgur.com/AE1OQAn.png)

# Utilisation
## Sur un composant avec un champ compatible
Pour un fichier pouvant contenir un entier (Int Object), vous verrez par défaut sur un composant compatible un champs avec marqué `None (Int Object)`

![](https://i.imgur.com/zCkWjmW.png)

Pour que ce composant ait accès à la vie de notre Player (qui est un IntObject, vu qu'il contient un entier), il faudra le glisser/déposer dans le champ. Cela permettra au composant:
* de venir modifier le contenu
* de s'abonner au fichier afin d'être prévenu d'un changement de la valeur, afin de pouvoir faire quelque chose quand cela arrive.

_Le composant illustré ne modifie pas le contenu, mais s'abonne au IntObject afin de pouvoir lancer un évènement avec la nouvelle valeur comme paramètre. Cela vous permet de transmettre cette valeur dans un champs texte par exemple._

## Dans un évenement
Il est également possible de directement référencer un ScriptableObject dans le cadre d'un évènement.
Quand vous créez une tâche à effectuer lors de l'évenement, il suffit renseigner le ScriptableObject dans le champs prévu pour l'objet.
Il vous sera alors possible d'accéder aux fonctionnalités disponible dans le scriptableObject (généralement pour modifier le contenu).

![](https://i.imgur.com/5uGJfFt.png)

