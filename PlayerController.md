**en cours de construction**

# Prérequis

Attention, l'utilisation du PlayerController est associé à une préparation de votre Player et de des paramètres de votre projets avant qu'il puisse fonctionner correctement.

## Animator Controller

Utilisez une copie de l'Animator Controller fourni dans mon exemple. Il a déjà tous les paramètres, états et transitions de préparés.
Pour l'utiliser:
* Sélectionnez le playerController dans \Runner\TestContent\Animation\player\
* utilisez le raccourcis CTRL+D pour en faire une copie
* glisser-déposer cette copie dans le champs Controller de l'Animator de votre player.

![](https://i.imgur.com/mRKLoZ1.png)    ![](https://i.imgur.com/DBdNMmb.png)

=> Vous pouvez maintenant modifier l'Animator Controller. La seul modification que vous avez à effectuer est de remplacer les clips indiqués dans les différents états.

![](https://i.imgur.com/Lc08p7P.png)

Ne vous inquiétez pas si il y a des états pour lesquels vous n'avez pas d'animations. Si la fonctionnalité n'est pas accessible:
* le clip d'animation correspondant ne sera jamais utilisée.
* l'input correspondant ne sera jamais utilisé.

ex. si allowSliding est desactivé:
* l'animation de l'état Sliding ne sera jamais joué.
* l'id de l'input dans SlidingInputName ne sera jamais recherché dans l'Input Manager.

![](https://i.imgur.com/Rxryqmo.png)

## Définir le sol

Tout ce qui est un sol, doit se trouver dans un Layer (physique, et pas Sorting) appelé Ground.<br>

![](https://i.imgur.com/uZdLQZa.png)

Vous pouvez créer ce Layer en haut à droite de votre gameObject, en Appuyant sur `Add Layer ...`
Écrire Ground dans un Layer disponible, puis revenir sur votre objet et l'appliquer.
Pour les prochains objets, vous le trouverez directement dans la liste déroulante (cf. image ci-dessus).
Après, sur votre PlayerController, sous GROUND choisir le même layer dans la liste déroulante **Ground Mask**

## Les Input

Les champs _____InputName, sont des noms d'input que vous pouvez retrouver dans l'Input Manager.
Il faut donc créer les input nécessaire dans le Input Manager (Edit > Project Settings > Input Manager)<br>
Les nom d'input d'action non activé (ex. allowDashing) ne seront pas recharhcé dans l'input Manager.<br>
Si vous n'utilisez pas de Dash, inutile donc de prévoir un input correspondant dans l'Input Manager.

![](https://i.imgur.com/lpSEdpf.png)

Vous pouvez modifier un axe existant ou créer un nouvel axe en sélectionnant un existant, puis clic-droit **Dupliquer**<br>
- Il faudra modifier le nom pour qu'il soit unique<br>
- modifier les touches à utiliser<br>
- et puis renseigner cet axe sur votre player dans le bon champs _____InputName

Attention, si il existe des axe `Submit` et `Cancel`, veillez à ne pas les supprimer/modifier.
