Il existe 3 versions:
* InputKeyEvent
* InputButtonEvent
* InputAxisEvent

# InputKeyEvent
![](https://i.imgur.com/6CYMHp5.png)

Le premier se base sur l'indication directe d'une touche du clavier, avec 2 évènements:

**- OnKeyDown :**<br>
Appelé lors de l'image où on enfonce la touche

**- OnKeyUp   :**<br>
Appelé lors de l'image où on relâche la touche

# InputButtonEvent
![](https://i.imgur.com/UhAQoue.png)

Le deuxième se base sur les axis déclaré dans l'InputManager, interprété comme des boutons, avec 2 évènements:<br>
_Attention: Ne pas prévoir de bouton négatif pour l'axe dans le cas d'une interprétation comme bouton_

**- OnButtonDown :**<br>
Appelé lors de l'image où on enfonce la touche

**- OnButtonUp   :**<br>
Appelé lors de l'image où on relâche la touche

# InputAxisEvent
![](https://i.imgur.com/N7lry1x.png)

Le troisième base sur les axis déclaré dans l'InputManager (comme pour le précédent), mais interprété comme un joystick, avec 2 évènements:
_Attention: Prévoir un bouton négatif et positif pour l'axe dans le cas d'une interprétation comme axe_

**- OnValueChanged :**<br>
Appelé lorsque la valeur de l'axe change, la nouvelle valeur est transmise en tant que paramètre
