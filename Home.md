
# EXTRACT : Documentation

L’application EXTRACT permet **d’importer des commandes de données**
déposées sur les portails ASIT viageo.ch et plans-reseaux.ch, d’exécuter des tâches afin d’extraire
la donnée  
demandée et de renvoyer le résultat vers le client, **possiblement sans
intervention humaine** !

EXTRACT s’installe dans l’environnement informatique de chaque
fournisseur de donnée.

[[/images/SchemaBase.png|Schema de base]]

------------------------------------------------------------------------

# Installation

Prérequis logiciels:

-   Serveur Windows ou Linux, 64bit
-   Java 17 (Oracle ou OpenJDK)
-   PostgreSQL 12 ou supérieur
-   Tomcat 9 (Extract n’est actuellement pas compatible avec Tomcat 10 en raison de l’utilisation de Spring Boot 2)

<!--- [[/images/Download.png|Download EXTRACT]] [Téléchargez la dernière version](https://github.com/asit-asso/extract/releases/latest) --->

[[/images/Download.png|Download EXTRACT]] [Téléchargez la dernière version](https://projets.asitvd.ch/projects/extracteur/files)


Vous trouverez ci-dessous les manuels d’installation et d’exploitation
qui vous guideront dans les différentes étapes de déploiement de
l’outil. Destinés aux services IT.

[[/images/PDF.png|PDF]] [Manuel d’installation](https://github.com/asit-asso/extract/releases/latest/download/MAN_ASITVD_Extract_ManuelInstallation.pdf) [[/images/PDF.png|PDF]] [Manuel d’exploitation](https://github.com/asit-asso/extract/releases/latest/download/MAN_ASITVD_Extract_ManuelExploitation.pdf) 

------------------------------------------------------------------------

# Configuration et utilisation

Une fois EXTRACT installé, veuillez :

* vous connecter à l’interface web avec le compte “admin” (URL et mot de passe à demander à votre service IT)
* configurez vos connecteurs et traitement dans EXTRACT
* configurez votre shop pour recevoir des commandes

Pour les membres ASIT, utilisez ce petit guide : [[viageo.ch-_-principales-étapes-de-configuration]]

Vous retrouverez le manuel complet (configuration et utilisation), destiné aux administrateurs et utilisateurs
ci-dessous :

[[/images/PDF.png|PDF]] [Manuel d’utilisation](https://github.com/asit-asso/extract/releases/latest/download/MAN_ASITVD_Extract_ManuelUtilisation.pdf) 

------------------------------------------------------------------------

# Procédure de tests avant mise en diffusion “automatique”

Description des procédures de tests avant et après réplications.
Pour membres fournisseurs ASIT : [[viageo.ch _ procédures de tests]]



------------------------------------------------------------------------
