# Extension du langage
## Syntaxe d'une commande
Une commande commence par un '#' suivi du nom.

ex: #who_block_me

Le passage d'arguments à une fonction se fait entre '[' et ']', chaque paramètres est séparé par un ';'.

ex: #draw[line;10,10;30,40] - dessine une ligne avec pour coordonnées de début 10,10 et de fin 30,40.

## API
![](http://img15.hostingpics.net/pics/382864Capture.png)


**MessagHandlerManager** : Gère la liaison entre une commande est la fonction associée.

`MessageHandlerManager()`

Constructeur

`void registerHandler(MessageHandler handler)`

Enregistre un gestionnaire.

`void handle(String str, ConnectionToClient client)`
Dispatch le message au gestionnaire traitant la commande.



**MessageHandler** :  Représente un gestionnaire de commande(s)

`MessageHandler`

Constructeur

`Vector<String> getCommandIds()`

Retourne la liste des commandes géré par le gestionnaire.

`void handle(String cmdId, String[] args, ConnectionToClient client)`

Fonction à implémenter faisant la relation entre la commande est la fonction associée.


### Exemple

	public class MyHandler extends MessageHandler {
		public MyHandler() {
			super();
			commandIds.add("test") // Indique que ce gestionnaire gère la commande #test
			commandIds.add("other_cmd");
			commandIds.add("other_cmd2");
		}
		
		public void handle(String cmdId, String[] args, ConnectionToClient client) {
			switch (cmdId) {
				case "test":
					handleTestMessage();
					break;
					
				case "other_cmd":
				case "other_cmd2":
					break;
			}
		}
		
		private void handleTestMessage() {
			System.out.println("Command test.");
		}
	}


	public static void main(String[] args) {
		MessageHandlerManager mhManager = new MessageHandlerManager();
		mhManager.registerHandler(new MyHandler());
		
		mhManager.handle("#test");
	}


***


# Buddy-List