# Préambule



Cette page porte sur l'utilisation du VELUQAC dans le cadre du contrôle de la luminosité d'ampoule connectée ou d'un vidéoprojecteur. 

Dans le but de lutter contre la sédentarité, nous souhaitons lier le suivi des cours (où nous sommes contraints de rester assis) et l'activité physique.
L'idée ici serait de relier la production d'électricité du VELUQAC au vidéoprojecteur et à des ampoules connectées présentes dans les salles de classes de l'UQAC, pour y contrôler leurs intensités lumineuses.
Ainsi, pour que les élèves puissent suivre les différents slides d'un cours projeté ou pour voir le tableau, ils devront produire suffisamment d'énergie avec le VELUQAC afin que la luminosité soit adaptée.

# Exploration et Recherche



## Ampoules connectées

Dans un premier temps, il nous a fallu chercher et trouver des ampoules connectées adaptées à notre cadre de recherche. Nous voulons pouvoir interagir avec elles en tout liberté et sans la contrainte d'une interface (appareil mobile ou télécommande) fournie avec.
Il fallait alors que nous puissions interagir avec une carte Arduino ou une Raspberry PI.
Au fil de nos recherches, nous avons pu trouver de façon non exhaustive une liste d'ampoules connectées "interfacées" et non "interfacées".

### Ampoules connectées "interfacées"

***

En voici une liste non exhaustive : Ampoule Wiz, Ampoule Ikea TRÅDFRI, TP link Tapo L530E, Xiaomi Yeelight 1S...

![AmpouleInter](https://github.com/miel-uqac/cycle/blob/main/assets/luminosityimages/Ampoules%20inter.png)

Toutes ces ampoules sont plus difficiles à manipuler et exploiter en raison du fait qu'elles soient relier à des interfaces sécurisées, qui ne laissent pas vraiment de possibilité de modulation ou de modification.

### Ampoules connectées "modulables"

***

Pour le moment, l'ampoule qui nous offre le plus de liberté d'action avec une API documentée mise à disposition en ligne est la Philips Hue White and Color.

![AmpouleLib](https://github.com/miel-uqac/cycle/blob/main/assets/luminosityimages/Phillips.png)

Voici quelques conseils pour pouvoir commencer à manipuler cette ampoule : 

* Avec **Arduino** : 

-> On peut s'inscrire en tant que développeur pour accéder à la documentation de l’API. On peut interagir avec l'ampoule avec des requêtes JSON. ( [How to Control Philips Hue Lights from an Arduino (and Add a Motion Sensor) (makeuseof.com)](https://www.makeuseof.com/tag/control-philips-hue-lights-arduino-and-motion-sensor/) )

-> Il faut utiliser la biblio hueDino pour des appareils connectés via WiFi101.

-> Pour avoir un exemple de contrôle : [Philips Hue Control from Arduino | hue-control (tigoe.github.io)](https://tigoe.github.io/hue-control/ArduinoExamples/)

* Avec **RaspberryPi** : 

-> On peut s'inscrire en tant que développeur pour accéder à la documentation de l’API. ( [Raspberry Pi: How to control lights at home? (Philips Hue) – RaspberryTips](https://raspberrytips.com/control-lights-raspberry-pi/) )

-> Pour avoir un exemple ( [Programmer les Ampoules Connectées en Python (Philips Hue) – RaspberryTips](https://raspberrytips.fr/philips-hue-raspberry-pi/) ) 

-> Voici une autre méthode d'utilisation ( [Running DiyHue on the Raspberry Pi - Pi My Life Up](https://pimylifeup.com/raspberry-pi-diyhue/) )


## Vidéoprojecteur

Dans le cadre de notre recherche, nous nous sommes d'abord intéressé au contrôle de la luminosité d'écran (étant connectable par HDMI comme le vidéoprojecteur). 

Il s'agit ici de manipuler la luminosité de différents écrans par le code.

Nous utilisons comme langage de programmation **Python** et comme système d'exploitation **Windows 11**.
Il est requis de disposer du gestionnaire de paquets Python PIP et d'installer la librairie screen_brightness_control à l'aide de la commande suivante : 

```python

pip install screen_brightness_control

```