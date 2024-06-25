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

### Recuperation des donnees de la base de donnees
Pour récupérer et afficher nos données sur notre page nous utilisont le code suivant : 

```javascript
// Sélectionne l'élément HTML avec l'ID 'appareilsContainer' où les informations seront affichées
const appareilsContainer = document.getElementById('appareilsContainer');

// Récupère la collection 'appareils' de la base de données Firebase Firestore
const appareilsCollection = collection(db, "appareils");

// Effectue une requête pour obtenir tous les documents de la collection 'appareils'
getDocs(appareilsCollection).then((snapshot) => {
    // Initialise un tableau pour stocker les informations des appareils
    let appareils = [];

    // Parcourt chaque document dans le snapshot retourné par la requête
    snapshot.docs.forEach((doc) => {
        // Ajoute les données du document au tableau 'appareils', en incluant l'ID du document
        appareils.push({ ...doc.data(), id: doc.id });
    });

    // Affiche les données des appareils dans la console pour vérification
    console.log(appareils);

    // Parcourt chaque appareil dans le tableau 'appareils'
    appareils.forEach((appareil) => {
        // Crée un nouvel élément 'div' pour chaque appareil
        const appareilDiv = document.createElement('div');
        // Attribue la classe CSS 'appareil' à cette 'div'
        appareilDiv.className = 'appareil';
        
        // Définit le contenu HTML de cette 'div', incluant le nom, l'ID, la consommation, le temps d'utilisation et l'image de l'appareil
        appareilDiv.innerHTML = `
            <h2>${appareil.nom}</h2>
            <p>ID: ${appareil.id}</p>
            <p>Consommation en kWh: ${appareil.consomation}</p>
            <p>Temps d'utilisation: ${appareil.temps}</p>
            <img src="${appareil.image}" alt="${appareil.nom}" style="width: 100px;"/>
        `;
        
        // Ajoute cette 'div' au conteneur 'appareilsContainer' dans le document HTML
        appareilsContainer.appendChild(appareilDiv);
    });
}).catch((error) => {
    // Affiche un message d'erreur dans la console en cas d'échec de la requête
    console.log("Erreur:", error);
});

En executant ce code voilà ce que notre page affiche.
### Affichage de la page
![page qui affiche les donnees](https://github.com/miel-uqac/cycle/blob/main/assets/page_affichage_base_de_donnees_appareils.png)

