# 1. Configuration de vos ressources sur viageo.ch

1.  Connectez-vous à votre compte viageo.ch
2.  Allez sur la page **“Diffuser” -&gt; “Mes ressources”** pour chaque géodonnée que vous souhaitez
    diffuser via EXTRACT
3.  Sous “Commande en ligne”, passez le paramètre **“Traitement” à
    “Automatique”**

De cette manière, toute nouvelle commande sur cette géodonnée sera
visible par EXTRACT via le webservice.

⚠️ <u>Attention</u> : **seuls les “Périmètres libres” sont supportés par EXTRACT**, veuillez désactiver les autres modes de sélection (commune, canton, …) |


# 2. Configuration des connecteurssous EXTRACT

1.  Rejoindre l’interface d’EXTRACT (en tant qu’administrateur)
2.  Créer un nouveau connecteur (cf. Manuel d’utilisation, chapitre 4.2.2.1)
3.  Tous les paramètre se trouvent dans le compte principal sur viageo à l'adresse : https://viageo.ch/diffuser/extract/


# 3. Création de traitements et tâches associées

EXTRACT vous permet la création de traitement et de tâches associées,
comme par exemple : archivage de fichiers, extraction FME, ajout de
remarques, …  

Celles-ci pourront ainsi être utilisée avec les règles des connecteurs

La configuration se fait par glisser-déposer, via l’interface de
l’application.

[[/images/viageo.ch/Traitement.png|Traitement]]

# 4. Configuration des règles du connecteur

Les règles permettent d’assigner un traitement à une demande en fonction
des paramètres de celle-ci.  
Elles sont exécutées de haut en bas dans l’ordre indiqué sur la page.

## 4.1 Comment configurer les règles ?

Chaque règle doit correspondre à des paramètres spécifiques (produit,
client, périmètre, …).  

Elle doit également être affectée à un traitement

Vous trouverez une aide en ligne pour l'utilisation de la syntaxe, en cliquant sur le bouton "aide".

[[/images/viageo.ch/Regles1.png|Regles1.png]]

Si vous souhaitez par exemple, attribuer une condition à l'une de vos produit, vous pourrez utiliser l'instruction suivante :

`productguid == "ID DE VOTRE RESSOURCE" `

## 4.2 Comment obtenir les informations techniques de vos ressources ?

Veuillez vous connecter à votre compte fournisseur sur viageo.ch, puis rendez-vous dans la page "Mes ressources" -> "Exporter (Excel)".

[[/images/asitvd.ch/Regles2.png|Regles2.png]]

