# Descriptif
Permet de modifier un paramètre de l'animator qui se trouve sur le même objet que ce script (et donc pouvoir changer d'état).

## Particularité
Pour modifier un paramètre de notre animator, nous avons normalement besoin de transmettre 2 informations:
1/ le nom du paramètre à changer
2/ la nouvelle valeur pour ce paramètre

Les évènements Unity sont dans l'éditeur cependant limité à 1 paramètre.
Pour contourner cette limitation, il faudra définir 2 tâches pour modifier un paramètre de l'animator.
* Le premier pour définir le nom du paramètre : ex. `SetParameterID("isOnGround");`
* Le deuxième pour définir sa valeur : ex. `ApplyValueToSetParameter(false);`

La seul exception à cette règle est le `SetTrigger`, qui lui n'a pas besoin de valeur.

## Méthodes
### `void SetParameterID(string id)`
**Nom:** SetParameterID

**Paramètres d'entrée:**<br>
_id_ : nom du paramètre à modifier<br>

**Action:**<br>
Permet d'indiquer le nom du paramètre dont on pourra changer le contenu avec une autre tâche qui appellera `ApplyValueToSetParameter`

**Paramètre de sortie:**<br>
_aucun_<br>

### `void ApplyValueToSetParameter(_______ value)`

**Nom:** SetParameterID

**Paramètres d'entrée:**<br>
_value_ : valeur à donner au paramètre<br>

Selon le type de paramètre il faudra choisir la bonne version de la méthode:<br>
void ApplyValueToSetParameter(bool value)<br>
void ApplyValueToSetParameter(int value)<br>
void ApplyValueToSetParameter(float value)

**Action:**<br>
Permet d'indiquer la valeur à donner au paramètre dont vous avez précédemment indiqué le nom en appelant `SetParameterID`.
Le nom du paramètre et sa nouvelle valeur sont alors directement transmise à l'animator.

**Paramètre de sortie:**<br>
_aucun_<br>