# Intro
Le présent wiki a pour objectif de vous aider à comprendre et utiliser les différents composants qui ont été mis à votre disposition.

Les composants se basent majoritairement sur 2 techniques:
1. Les évenements de Unity
2. Les scriptable objects

# Evènements Unity
Les évènements Unity permettent une interconnexion très flexible et modulaire entre les différents scripts. Plutot que de définir les appels entre les différents composants en code, ils sont rendu accessiblé dans l'interface.

## Représentation
Une évenement basic ressemble à ça dans l'interface:

![](https://i.imgur.com/ynYLyUP.png)

Il s'agit ici de l'évènement déclenché quand on click sur un bouton.

## Fonctionnement
### 1. Ajout d'un tache à effectuer
Pour effectuer une tache lorsque l'évènement est déclenché, il faut appuyer sur le bouton + en bas à droite.
![](https://i.imgur.com/yttY2TM.png)

Cela ajoutera les champs nécessaires pour définir la tache que vous souhaitez effectuer.

![](https://i.imgur.com/TZ3fnka.png)

### 2. Indiquer l'Objet

![](https://i.imgur.com/fLVqOTj.png)<br>
Indiquer l'objet (par glissé-déposé ou choix dans popup) sur lequel se trouve le composant dans lequel se trouve l'action que nous souhaitons effectuer<br>

### 3. Définir l'Action (Composant>Méthode)

![](https://i.imgur.com/UdYzpf1.png) 

Dans ce menu déroulant, qui liste l'ensemble des composants présent sur cet objet, on vient choisir le composant, puis l'action recherchée.<br> Cette action est ce qu'on appel `une méthode`.


![](https://i.imgur.com/RNoZoGB.png)

### 4. Préciser l'action avec une donnée complémentaire

![](https://i.imgur.com/tTcq0z4.png)

Selon la méthode choisie, un champ de saisie peut être présent permettant d'acompagner l'action d'une information nécessaire à son exécution, appelé `un paramètre`.
Dans notre exemple, pour charger une scène nous avons besoin de savoir quelle scène il faut charger; ce qui dans le cas présent nécessite le nom d'une scène.

Le nom de cette scène est un **paramètre** de la **méthode** `LoadScene`.

![](https://i.imgur.com/BknfYw7.png)

## Paramètre dynamique

Dans notre exemple de bouton, l'évènement de click sur le bouton n'est accompagné d'aucun paramètre.

![](https://i.imgur.com/ynYLyUP.png)

Dans certain cas, il est cependant possible que l'évènement est accompagné d'un paramètre.

![](https://i.imgur.com/8UPRvOP.png)

Nous avons ici un évènement appelé OnValueUpdateAsString qui fourni en plus un texte (=appelé string en language de développement).<br>

### Static Parameter

Si nous fonctionnons comme dans l'exemple précédent et souhaitons indiquer manuellement le texte, nous allons utiliser l'évènement avec un paramètre static.

![](https://i.imgur.com/BknfYw7.png)

### Dynamic Parameter

Si la méthode que nous appelons prend le même type de paramètre, que celui fourni par notre évènement, nous avons également le choix d'utiliser ce que l'évènement nous fourni. C'est alors ce que l'évènement fourni qui est transmis à la méthode plutôt qu'une valeur fixe/static. Nous parlons alors d'un appel avec paramètre dynamique (car il change en fonction de ce que l'évènement fourni). L'ensemble des méthodes du composant choisi, dont le paramètre correspond au type du paramètre de l'évènement sont regroupé en haut de liste.

![](https://i.imgur.com/x89uECd.png)

Ce qui, après sélection est représenté ainsi:

![](https://i.imgur.com/MzCtJFb.png)<br>

**Remarquez l'absence d'un champ de saisie, contrairement à sa version static !**<br>
Elle n'est plus présente car le contenu vient de l'évènement et n'est plus renseigné manuellement.

# Scriptable Objects
Le concept du scriptable object (SO) est de permettre une interconnexion souple entre différents scripts, en stockant une valeur dans un fichier de nos ressources. Et de renseigner ce fichier sur les scripts qui en ont besoin.

Traditionnellement votre Player transmet directement ses points de vie:
* à la jauge dans notre interface graphique
* au GameManager pour éventuellement détecter une Game Over
* au SoundManager pour adapter le rythme de la musique à vos point de vies;

![](https://i.imgur.com/tdYuIfP.png)

Avec le ScriptableObject, l'idée est d'éviter cette interconnexion codée "en dur", et de plutôt sauvegarder ses points de vie dans une fichier. Ce qui sera représenté comme suit:

![](https://i.imgur.com/5Ou7w1P.png)

Ce fichier est différent en fonction du type d'information que l'on souhaite y stocker (vrai/faux, une valeur numérique, un mot, une liste de mots), mais n'est sinon pas spécifique à un usage. Imaginez-le comme un fichier dont le type de contenu est prédéfini (un chiffre, un mot, un casé à cocher). Et la signification de ce qu'il contient sera uniquement visible par le nom qu'on donne au fichier.<br>
Notre niveau de mana et nos points de vie sont représenté par le même type d'information: un nombre entier. La seule chose qui nous indique la signification du chiffre sera le nom que l'on donne au fichier.

![](https://i.imgur.com/bu7GHaC.png)![](https://i.imgur.com/ZNDUwF9.png)

On viendra donc sauvegarder nos points de vie et notre mana dans ces 2 fichiers.
Disons que pour l'instant nous décidons que notre jauge, le GameOver et le rythme du jeu soient liés aux points de vie restant de notre player.
On viendra donc renseigner le fichier playerHP sur
* notre jauge
* le GameManager pour détecter un GameOver
* le SoundManager pour adapter le rythme du jeu.

![](https://i.imgur.com/2uaDGgw.png)

De cette façon, chacun des composants pourra accéder à l'information nécessaire: la vie de notre player.

Par contre, on pourra facilement à tout moment changer cela et plutôt mettre le fichier correspondant par exemple à notre Mana sur notre jauge pour qu'elle affiche notre Mana, plutôt que notre vie.

![](https://i.imgur.com/XjXYRHU.png)

