# Vote

## Le problème: 
L'utilisateur doit pouvoir créer un vote ou un sondage à diffuser à sa liste d'amis (BUDY LIST).

### Problème 1: Un utilisateur n'étant pas dans la liste d'amis du créateur du sondage ou du vote peut'il répondre ?
Seul les membres de la liste d'amis peuvent voter ou participer à un sondage.  

### Problème 2: Peut'il avoir des questions à choix multiples ? 
Oui les questions à choix multiples sont possible. 

### Problème 3: Peut'il avoir des questions réponses ouvertes ? 
Non ce n'est pas prévu, car un panels trop large de réponses peuvent être utilisées 
Décision: Utilisé uniquement des questions à choix multiples. 

### Problème 4: L'interface entre un sondage et un vote est-elle différente ?  
Non, elle est identique, juste le traitement des réponses diffère.

### Problème 5: Comment est traité l'affichage des votes et sondages ? 
* option 1 :  Utilisation de pop-up signalant le vote/sondage 
* option 2 :  Utilisation de la ligne de communication textuelle pour répondre
* option 3 :  Utilisation d'éléments nouveaux dans l'ihm, type radiobouton, checkbox. 

Décision: Choix de l'option 3.

### Problème 6: Le système de vote est-il fiable ?
Oui nous utilisons un algorithme mondialement reconnu, basé sur le système de hare.  

![Daigramme de classe](https://drive.google.com/open?id=0B3CFDgBcX2r5Z3NIS3kxV1gxS0E)