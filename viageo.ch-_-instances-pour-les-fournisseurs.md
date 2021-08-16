# viageo.ch - Fonctionnement des instances PROD & VALID

🔒 **Réservé aux membres ASIT**

## 1. Principes de base

Le portail viageo.ch est composé de deux environnements distincts :

-   **Une instance de production** (PROD) -&gt; https://viageo.ch  
    Sauf en cas de maintenance exceptionnelle, elle est accessible par
    tout utilisateur H24 / J7.
-   **Une instance de validation** (VAL) -&gt;
    https://val.viageo.ch.  
    Son fonctionnement n’est pas garanti en tout temps. Elle est mise
    uniquement à disposition des fournisseurs pour réaliser des tests.
    L’envoi des emails de notification est désactivé.

------------------------------------------------------------------------

## 2. Demande d’accès à la VAL

**L’accès à l’instance de VAL est restreint par adresses IP.**

Veuillez adresser toute demande d’accès support@viageo.ch en précisant
l’IP publique (unique ou range) des machines qui devront y accéder
(votre poste, serveur où sera installé EXTRACT, …).

------------------------------------------------------------------------

## 3. Réplication des données

Occasionnellement, les données de la PROD sont répliquées sur la
VALID.

Toutes vos ressources seront alors mises à jour et remplacées par les
données de production.

[[/images/viageo.ch/SchemaReplication.png|SchemaReplication]]

## 4. Gestion des comptes d’extractions

Ces comptes connectent votre application d’extraction sur le portail
viageo.ch pour récupérer les commandes en attente.  
Ils sont répliqués depuis la production en même temps que vos données et comptes utilisateurs.
Si vous désirer changer le mot de passe du compte d'extraction, le compte principal peut le faire sur : https://val.viageo.ch/diffuser/extract/

------------------------------------------------------------------------
