# La Page activité

Cette page fournit des informations sur la consommation d'électricité des appareils. Les données sont enregistrées dans une base de données Firebase Firestore. Les images associées aux objets sont stockées dans le stockage de Firebase, et les liens vers ces images sont conservés dans la base de données pour permettre leur affichage sur la page lors des requêtes à la base de données.


### La base de données firebase firestore
Pour ce projet, j'ai choisi d'utiliser firebase pour stocker les données. Dans le cdre de cette page, nous avons besoin d'afficher le nom de l'appareil électronique, sa consomation d'énergie en kWh, la durée d'utilisation de l'objet que ça représente et son image. Cependant l'image n'est pas stocké dans la base de données firestore firebase mais seulement sont lien.

![base de donnees firebase firestore](https://github.com/miel-uqac/cycle/blob/main/assets/Base_de_donn%C3%A9es_appareils.png)

### Le stockage des images
Les images représentant les appareils électronique qui sont dans la base de données firebase firestore sont stockées dans le storage de firebase. 

![stockage des image dans firebase](https://github.com/miel-uqac/cycle/blob/main/assets/stockage_images_appareils.png)

Chaque image stocké dans le storage de firebase contient un nom, une taille, un type, une date de création, une date de mise à jour, un emplacement du stockage et un jeton d'accès. Pour accéder à notre image dans notre page via notre base de données firebase firestore, nous avons besoin du lien de stockage. C'est lui que nous allons stocker dans notre base de données.

![une image dans le storage](https://github.com/miel-uqac/cycle/blob/main/assets/image_dans_le_storage.png)

![page qui affiche les donnees](https://github.com/miel-uqac/cycle/blob/main/assets/page_affichage_base_de_donnees_appareils.png)

