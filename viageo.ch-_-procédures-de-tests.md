# Procédure de tests avant mise en diffusion “automatique”

Afin de minimiser le travail de double saisie en VALID et en PROD, il
est vivement recommandé de suivre la procédure suivante :

**<u>Avant réplication</u> des données de PROD vers VALID**

-   A partir de l’instance de **PROD**, vous pouvez ajouter vos
    **nouvelles ressources** sans les rendre visibles à tous (pour cela,
    il faut limiter la portée de la ressource à votre organisme / votre
    compte utilisateur).
-   Si vous disposez d’une ressource existante en diffusion “manuelle”,
    il n’y a rien à changer.

**<u>Après réplication</u> des données de PROD vers VALID**

-   Sur l’instance de VALID, vous devez adapter le paramétrage de vos
    ressources en définissant Traitement = “automatique” (sous
    “Paramétrer la diffusion”).
-   Vous pouvez ensuite réaliser tous les tests de diffusion en mode
    “bac à sable” depuis la VALID.
-   Si les tests sont concluants, vous pouvez modifier sur la PROD les
    paramètres nécessaires, pour mettre en diffusion automatique les
    ressources souhaitées.

**Important** : afin d’éviter toute perte de donnée, vous devrez veiller
à terminer vos différents tests et paramétrages en VALID avant la date
de réplication !
