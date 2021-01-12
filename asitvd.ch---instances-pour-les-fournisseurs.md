# asitvd.ch - Fonctionnement des instances PROD & VALID

Réservé aux membres ASIT

![SchemaReplication](/images/asitvd.ch/SchemaReplication.png)

## 1. Principes de base

Le portail asitvd.ch est composé de deux environnements distincts :

-   **Une instance de production** (PROD) -&gt; https://www.asitvd.ch  
    Sauf en cas de maintenance exceptionnelle, elle est accessible par
    tout utilisateur H24 / J7.
-   **Une instance de validation** (VALID) -&gt;
    https://valid.asitvd.ch.  
    Son fonctionnement n’est pas garanti en tout temps. Elle est mise
    uniquement à disposition des fournisseurs pour réaliser des tests.
    L’envoi des emails de notification est désactivé.

![][1]

------------------------------------------------------------------------

## 2. Demande d’accès à la VALID

**L’accès à l’instance de VALID est restreint par adresses IP.**

Veuillez adresser toute demande d’accès support@asitvd.ch en précisant
l’IP publique (unique ou range) des machines qui devront y accéder
(votre poste, serveur où sera installé EXTRACT, …).

![][1]

------------------------------------------------------------------------

## 3. Gestion des comptes d’extractions

Ces comptes connectent votre application d’extraction sur le portail
asitvd.ch pour récupérer les commandes en attente.  
Pour des raisons de sécurité, les identifiants / mot de passe sont
différents entre l’instance de PROD et de VALID. Seul l’équipe de l’ASIT
VD peut modifier ces accès.

![][1]

------------------------------------------------------------------------

## 4. Réplication des données

**Tous les 3 mois**, les données de la PROD sont répliquées sur la
VALID, selon un calendrier visible ici :  
https://www.asitvd.ch/rcalendar.php  
Toutes vos ressources seront alors mises à jour et remplacées par les
données de production.

![][2]

![][1]

------------------------------------------------------------------------

  [1]: https://projets.asitvd.ch/themes/asitvd/images/blank_small.png
  [2]: SchemaReplication.png