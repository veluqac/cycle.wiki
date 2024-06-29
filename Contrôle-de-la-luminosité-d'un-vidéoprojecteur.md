# Préambule



Cette page porte sur l'utilisation du VELUQAC dans le cadre du contrôle d'un vidéoprojecteur. 

Dans le but de lutter contre la sédentarité, nous souhaitons lier le suivi des cours (où nous sommes contraints de rester assis) et l'activité physique.
L'idée ici serait de relier la production d'électricité du VELUQAC aux vidéoprojecteurs dans les salles de classes de l'UQAC, pour y contrôler leurs intensités lumineuses.
Ainsi, pour que les élèves puissent suivre les différents slides d'un cours projeté, ils devront produire suffisamment d'énergie avec le VELUQAC afin que la luminosité soit adaptée.

# Exploration et Recherche


## Vidéoprojecteur

Dans le cadre de notre recherche, nous nous sommes d'abord intéressé au contrôle de la luminosité d'écran (étant connectable par HDMI comme le vidéoprojecteur). 

Il s'agit ici de manipuler la luminosité de différents écrans par le code.

Nous utilisons comme langage de programmation **Python** et comme système d'exploitation **Windows 11**.
Il est requis de disposer du gestionnaire de paquets Python PIP et d'installer la librairie screen_brightness_control à l'aide de la commande suivante : 

```python

pip install screen_brightness_control

```