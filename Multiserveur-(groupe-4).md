# Multiserveur (groupe 4)

## Cahier des charges 

3 serveurs 
    <br/>->serveur d'authentification : lien cryptage, BDD, Firewall
    <br/>->serveur communication : envoie de message, BDD, buddy list
    <br/>->serveur fichier : stockage, fichier envoyé, BDD, buddy list

**L'application utilisera trois serveurs différents pour des raisons de simplicités ainsi que de sécurités.**

Le serveur d'identification est le serveur qui permet à un utilisateur de se connecter. L'identification se fera de manière sécurisé.
Une option "d'oublie du mot de passe" sera disponible afin qu'un utilisateur puisse récupérer son mot de passe en cas d'oublie.<br/><br/>

Le serveur de communication s'occupe de tout les échanges entre les utilisateurs.
Les communications pourront être éventuellement sauvegarder pendant une période définit au préalable par l'utilisateur.
Les communications pourront être censuré si le texte contient des injures. Cela sera une option qui pourra être activé ou désactivé par l'utilisateur.<br/><br/>

Le serveur de fichier sera utilisé lorsque deux utilisateurs voudront s'échanger un fichier.
Il ne sera possible d'envoyer qu'un fichier à la fois et la taille de se fichier sera limité.
Il ne sera pas possible d'envoyer de fichier exécutable afin d'éviter de propager des fichiers malveillants.
Une vérification style "Captcha" sera utilisé avant l'envoie de chaque fichier afin d'empécher qu'un utilisateur malveillant puisse utiliser un BOT et saturer les serveurs.


