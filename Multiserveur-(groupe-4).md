# Multiserveur (groupe 4)

## Cahier des charges 

### Liste des serveurs :
    ->  Serveur d'authentification 
    ->  Serveur de communication
    ->  Serveur de fichier

**L'application utilisera trois serveurs différents pour des raisons de simplicités ainsi que de sécurités.**<br/><br/>

Le **serveur d'identification** est le serveur qui permet à un utilisateur de se connecter. L'identification se fera de manière sécurisée.
<br/>Une option "d'oublie du mot de passe" sera disponible afin qu'un utilisateur puisse récupérer son mot de passe en cas d'oublie.<br/><br/>

Le **serveur de communication** s'occupe de tous les échanges entre les utilisateurs.
<br/>Les communications pourront être éventuellement sauvegardées pendant une période définie au préalable par l'utilisateur.
<br/>Les communications pourront être censurées si le texte contient des injures. Cela sera une option qui pourra être activée ou désactivée par l'utilisateur.<br/><br/>

Le **serveur de fichier** sera utilisé lorsque deux utilisateurs voudront s'échanger un fichier.
<br/>Il ne sera possible d'envoyer qu'un fichier à la fois et la taille de ce fichier sera limité.
<br/>Il ne sera pas possible d'envoyer de fichier exécutable afin d'éviter de propager des fichiers malveillants.
<br/>Une vérification style "Captcha" sera utilisé avant l'envoi de chaque fichier afin d’empêcher qu'un utilisateur malveillant puisse utiliser un BOT et saturer les serveurs.


![](https://image.noelshack.com/fichiers/2017/09/1488211250-capture.png)*

