# Introduction
Dans le cadre de l'optimisation et du développement continu de notre projet, il est essentiel d'identifier et d'analyser les axes d'amélioration potentiels. Cette démarche permet de renforcer l'efficacité et la qualité de notre travail. Dans cette section, nous explorerons les différents domaines susceptibles de bénéficier d'améliorations.
 
# Axes d'amélioration
## Sécurité : 

La sécurité des applications Web est essentielle pour protéger les données des utilisateurs et assurer la fiabilité du service. Voici quelques axes d'amélioration pour renforcer la sécurité de notre projet VELUQAC, notamment en ce qui concerne la vérification des identifiants.

### Vérification côté serveur

Problème actuel : la vérification des identifiants (courriel et mot de passe) est effectuée uniquement avec du code JavaScript côté client.

* Risque :

Le code JavaScript côté client est visible par tous et peut être manipulé.
Les validations de sécurité peuvent être contournées par des attaquants.

* Amélioration :

Vérifier les identifiants côté serveur. Utiliser des API sécurisées pour valider les identifiants sur le serveur, ce qui empêche les attaquants de contourner les validations en manipulant le code côté client.

### Utilisation de HTTPS

Problème actuel : Les communications entre le client et le serveur peuvent ne pas être chiffrées.

* Risque :

Les données sensibles, telles que les identifiants, peuvent être interceptées par des attaquants.

* Amélioration :

Utiliser HTTPS. Assurer que toutes les communications entre le client et le serveur sont chiffrées pour protéger les données en transit.

### Mécanismes de Sécurité Avancés

Problème actuel : la gestion des sessions et des accès peut ne pas être suffisamment sécurisée.

* Risque :

Les sessions utilisateur peuvent être vulnérables à des attaques telles que le vol de session.

* Amélioration :

Utiliser des tokens JWT. Implémenter des tokens JWT (JSON Web Tokens) pour la gestion des sessions et des accès afin d'assurer une meilleure sécurité et une gestion efficace des permissions.

### Validation des données entrantes

Problème actuel : Les données peuvent ne pas être correctement validées avant d'être traitées par le serveur.

* Risque :

Le site peut être vulnérable à des attaques telles que l'injection SQL, où des requêtes malveillantes sont envoyées au serveur. On ne vérifie pas que l’utilisateur entre bien dans son code permanent et pas autre chose.

* Amélioration :

Valider toutes les données côté serveur. Toujours valider et assainir les données avant de les traiter pour prévenir les attaques par injection et autres vulnérabilités liées aux données.
La maintenabilité est une qualité essentielle pour un projet de développement logiciel. Elle permet de faciliter la gestion, l'évolution et la correction de l'application au fil du temps. Voici quelques axes d'amélioration pour renforcer la maintenabilité de votre projet.

## Maintenabilité : 
### Documentation
Problème actuel : Manque de documentation détaillée pour le projet et le code.

* Risque :

Difficulté pour les nouveaux développeurs à comprendre le fonctionnement du projet.
Risque accru de mauvaises implémentations et de bugs.

* Amélioration :

Créer une documentation complète. Inclure des explications sur la structure du projet, les dépendances, les instructions d'installation et de déploiement, ainsi que des commentaires dans le code pour expliquer les fonctions et les logiques complexes.

### Gestion des dépendances
Problème actuel : Les dépendances peuvent ne pas être bien gérées ou mises à jour régulièrement.

* Risque :

Risque de conflits de versions et de bugs introduits par des dépendances obsolètes ou incompatibles.
Problèmes de sécurité liés à des dépendances vulnérables.
* Amélioration :

Utiliser un gestionnaire de paquets comme npm. Assurer que toutes les dépendances sont listées dans un fichier de configuration (comme package.json).
Mettre à jour régulièrement les dépendances.

### Tests automatisés
Problème actuel : absence de tests automatisés pour vérifier le bon fonctionnement du code.

* Risque :

Difficulté à identifier les régressions et les bugs introduits lors des modifications du code.
Temps accru pour les tests manuels.
* Amélioration :

Implémenter des tests automatisés. 

### Contrôle de version
Problème actuel : Utilisation limitée ou non optimale d'un système de contrôle de version.

* Risque :

Risque de perte de code ou de modifications non documentées.
Difficulté à collaborer efficacement avec d'autres développeurs.

* Amélioration :

Utiliser un système de contrôle de version comme Git. Assurer des pratiques de branchement claires (comme Git Flow) et des commits fréquents avec des messages descriptifs.

### Élimination de l'utilisation de la clé Firebase pour l'ajout de données
Problème actuel : Utilisation de la clé Firebase pour ajouter des données dans la base de données.

* Risque : 
L'utilisation directe de la clé Firebase dans le code expose le projet à des risques de sécurité élevés, tels que l'accès non autorisé à la base de données. Si la clé est compromise, des attaquants pourraient potentiellement accéder, modifier ou supprimer des données sensibles.

* Amélioration : 
Remplacer l'utilisation de la clé Firebase par des mécanismes d'authentification plus sécurisés, comme l'utilisation de Firebase Authentication avec des règles de sécurité Firestore bien définies. Cela garantit que seules les requêtes authentifiées et autorisées peuvent ajouter ou modifier des données dans la base de données.

# Conclusion
En mettant en œuvre ces bonnes pratiques, permettra d’améliorer significativement la sécurité et la maintenabilité du projet VELUQAC, assurant ainsi sa robustesse, sa facilité d’évolution et sa fiabilité sur le long terme. 