# Descriptif
SceneLoad permet de charger une scène par son nom, ou son index dans la liste des BuildSettings.

## Méthodes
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
