# Introduction
Dans le cadre de l'optimisation et du développement continu de notre projet, il est essentiel d'identifier et d'analyser les axes d'amélioration potentiels. Cette démarche permet non seulement de renforcer l'efficacité et la qualité de notre travail. Dans cette section, nous explorerons les différents domaines susceptibles de bénéficier d'améliorations. 
# Axes d'amélioration
## Sécurité : 

La sécurité des applications Web est essentielle pour protéger les données des utilisateurs et assurer la fiabilité du service. Voici quelques axes d'amélioration pour renforcer la sécurité du projet VELUQAC, notamment en ce qui concerne la vérification des identifiants.

### Vérification Côté serveur

Problème actuel : la vérification des identifiants (email et mot de passe) est effectuée uniquement avec du code JavaScript côté client.

* Risque :

Le code JavaScript côté client est visible par tous et peut être manipulé.
Les validations de sécurité peuvent être contournées par des attaquants.

* Amélioration :

Vérifier les identifiants côté serveur. Utiliser des API sécurisées pour valider les identifiants sur le serveur, ce qui empêche les attaquants de contourner les validations en manipulant le code côté client.

# Conclusion