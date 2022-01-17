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

![](https://i.imgur.com/wxo9gt8.png)

Finalement, par default, je ne considère une surface comme un sol que si elle est plate, afin de pouvoir différentier un sol d'un mur.
Un sol plat a une normale (direction perpendiculaire à la surface) à 90°.
Afin de permettre l'utilisation de pente, et que cette pente soit considéré comme un sol vous pouvez indiquer l'orientation de la normale de la surface pouvant être considéré comme un sol.

![](https://i.imgur.com/sKfPf3e.png)

Un sol plat a une normale (direction perpendiculaire à la surface) à 90°.
Afin détecter un sol malgré une pente, il faut donc prévoir une tolérance. En mettant de 45 à 135, je permets l'utilisation de pentes jusqu'à +/- 45° qui seront détectées comme des sols.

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

# Paramètres
## GLOBAL
![](https://i.imgur.com/9LcKAY0.png)

**Default Collider:** Le collider à utiliser en temps normal (idle/run). _Veillez bien à ce que le **isTrigger** soit décoché !_

**Default Gravity Scale:** Multiplicateur de la gravité en temps normal (hors eau)

## MOVE
![](https://i.imgur.com/nowK3hx.png)

**Horizontal Inpur Name:** Nom de l'axe (dans l'input manager) permettant de bouger horizontalement

**AutoMove:** si coché, le player avancera automatiquement (indépendant de l'input déclaré avant)

**Run Speed:** Vitesse de déplacement de votre player 

## DASH
![](https://i.imgur.com/F1wTtCN.png)

**Allow Dashing:** à cocher si vous souhaitez permettre au player de dasher

**Dash Input Name:** Nom de l'axe (dans l'input manager) permettant de dasher

**Dash Speed:** Vitesse du player quand on dash

**Dash Max Duration:** Durée maximale de dash

**Dash Cool Down Time:** Temps d'attente (en secondes) avant de pouvoir refaire un dash

## JUMP
![](https://i.imgur.com/kZ3INJJ.png)

**Jump Input Name:** Nom de l'axe (dans l'input manager) permettant de sauter

**Jump Speed:** Vitesse de saut (à quelle vitesse est-ce qu'on bouge verticalement quand on saute?)

**Max Jump Count:** Nombre de saut successifs autorisés. Le premier doit se faire à partir d'un sol et le nombre de sauts effectués se remet à 0 dès qu'on touche le sol.

LONG JUMP

**Allow Long Jump:** Permettre de contrôler la puissance de saut en liant celui-ci au temps de pression de la touche

**Long Jump Max Duration:** Durée maximale (en secondes) d'un long jump

## SLIDING
![](https://i.imgur.com/Rxryqmo.png)

**Allow Sliding:** à cocher si vous souhaitez permettre au player de glisser

**Sliding Input Name:** Nom de l'axe (dans l'input manager) permettant de glisser

**Sliding Collider:** Collider à utiliser quand le player glisse. _Veillez bien à ce que le **isTrigger** soit décoché !_

**Sliding Deceleration:** Facteur de ralentissement quand vous glisser _(pas de ralentissement 0 ... 5 ralentissement maximale)_

## CROUCHING
![](https://i.imgur.com/IeTSyiT.png)

**Allow Crouching:** à cocher si vous souhaitez permettre au player de se mettre accroupi (le player s'arrête quand il se met accroupi).

**Crouch Input Name:** Nom de l'axe (dans l'input manager) permettant de se mettre accroupi.

**Crouching Collider:** Collider à utiliser quand le player est accroupi. _Veillez bien à ce que le **isTrigger** soit décoché !_

## WATER & LADDER
![](https://i.imgur.com/re5mR8R.png)

**Vertical Input Name:** Nom de l'axe (dans l'input manager) permettant de monter/descendre

**Gravity scale in water:** le multiplicateur de gravité à utiliser dans l'eau

**Max Water Speed:** Vitesse dans l'eau.<br>
x : horizontal
y : vertical

**Ladder Speed:** Vitesse de déplacement sur une échelle

## GROUND
![](https://i.imgur.com/wxo9gt8.png)

**Ground Mask:** La liste des layers devant être pris en compte pour la détection des sol (votre sol doit avoir ce Layer de défini sur le GameObject).

![](https://i.imgur.com/uZdLQZa.png)

**Ground Normal Angles:** Intevalle d'angles de la normal de la surface étant interprété comme un sol.

![](https://i.imgur.com/sKfPf3e.png)<br>

45° = sol en pente descendante (vu de gauche à droite)<br>
90° = sol plat<br>
135°= sol en pente ascendente  (vu de gauche à droite)<br>

## INVENTORY
### Descriptif
L'inventaire permet de:
- collecter des objets
- d'utiliser les objets collectés avec un bouton spécifique par type d'objet collecté.

### Paramétrage

![](https://i.imgur.com/HOX1EPO.png)

Pour pouvoir collecter un item, il vous faut

- Sur l'item Collectable : 
  * Un composant [DetectPlayerPickup](https://github.com/l3di/1p/wiki/DetectPlayer#detectplayerpickup), basé sur le DetectPlayer.<br>
    `id`: l'identifiant de l'objet collecté (= le mot clé qui le représente)<br>
    `count`: le nombre de cet item que ça ajoutera à votre inventaire quand vous le collecterez.

- Dans vos ressources:
  * Créer un ScriptableObject `IntObject`, qui contiendra le nombre de ce collectable que vous avez dans vos ressources
  * Créer un ScriptableObject d'inventaire par type d'objet collectable (ex. HandWeaponObject), accéssible par **Create > ScriptableObject > Inventory**<br>

- Sur le ScriptableObject d'inventaire:
  * `id`: l'identifiant de l'object pouvant être collecté (identique à celui sur le DetectPlayerPickup)
  * `Max Count`: le nombre maximal de cet objet pouvant être présent dans l'inventaire (indiquez -1 si il n'y a pas de limite)
  * `Consume On Use`: le nombre d'items devant être consommé/enlevé à chaque utilisation
  * ANIMATION - `Parameter Type`: le type de paramètre devant être géré dans l'animator (Bool ou Trigger)
  * ANIMATION - `Parameter Name`: le nom du paramètre devant être géré dans l'animator
  * INPUT - `Name`: Nom de du bouton dans l'InputManager permettant d'utiliser l'item
  * INPUT - `Type`: A quel moment l'action doit être déclenché (DOWN, UP, HOLD)
  * BOOL PARAMETER - `Duration`: Dans le cas d'un paramètre booléen, pendent combien de temps doit-il rester vrai

![](https://i.imgur.com/sa1EFC5.png)

**- Sur votre PlayerController:**
  * `Size`: Agrandir la valeur Size de l'inventaire de 1 (pour créer un emplacement supplémentaire), **le reste est à faire dans cet élément supplémentaire**
  * `Count`: Y renseigner le IntObject crée dans vos ressources pour ce type d'objet
  * `ItemDetails`: Y renseigner le InventoryObject crée dans vos ressources pour ce type d'objet
  * `Collider2D`: Y renseigner un collider qui doit être utilisé pour détecter la présence de quelque chose qu'on puisse frapper (cela vous permet de définir la zone d'action de l'attaque)
  * `Detect Triggers`: Indiquer si vous souhaitez pouvoir détecter des trigger (sinon ce ne seront que les objets avec le IsTrigger de décoché qui seront détectés).
  * `LayerMask`: Indiquer quels layers doivent être vérifié pour l'interaction
  * `On Using Item`: Evenement appelé lorsque l'item en question est utilisé
  * `On Stop Using Item`: Evenement appelé lorsque l'item en question arrête d'être utilisé (que appelé si une certaine durée d'utilisation > 0 est prédéfinie)








![](https://i.imgur.com/QMPX8oC.png)