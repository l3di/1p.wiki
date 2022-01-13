## Descriptif
Le **StringComposer** permet de venir composer un texte basé sur:
* une phrase comportant une inconnue à remplir. Cette inconnue est représentée par `{0}`
* la valeur à utiliser en remplacement de l'inconnue.

exemple:

base: "Il vous reste {0} essais" -> l'objectif ici est donc de remplacer {0} par notre valeur
valeur: 3

Résultat: "Il vous reste 3 essais"

## Méthodes
### `void UpdateString(string content)`

**Nom:** UpdateString

**Paramètres d'entrée:**<br>
_content :_ le contenu à remplir dans le texte de base en remplacement du {0}

**Paramètre de sortie:**<br>
_aucun_<br>
## Paramètrage
`formattedString`: texte contenant un `{0}` pour indiquer l'endroit ou il faut placer le contenu

`onNewString`: Evènement lancé quand un nouveau texte est disponible.