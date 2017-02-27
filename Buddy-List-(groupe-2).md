# Buddy-List

Coté serveur:
`class Channel {`
`String name;`
`private List<ConnectionToClient> clients;`

`public Channel(String name) {`
`this.name = name;`
`}`

`public String getName() {`
`return name;`
`}`

`public void addClient(ConnectionToClient client) {`
`if (!clients.contains(client) {`
`clients.add(client);`
`}`
`}`

`public void removeClient(ConnectionToClient client) {`
`if (clients.contains(client) {`
`clients.remove(client);`
`}`
`}`

`public void sendAll(Object msg) {`
`for_each(client : clients) {`
`client.send(msg);`
`}`
`}`

Ajouter dans AbstractClient:
`List<Channel> channels = new ArrayList<Channel>();`

`public Channel createChannel(String name) {`
`for_each (channel : channels) {`
`if (channel.getName() == name) {`
`return chnnel;`
`}`

`Channel ch = new Channel(name)`
`channels.add(ch);`
`return ch;`
`}`

`public Channel getChannel(String name, boolean create = false) {`
`for_each (channel : channels) {`
`if (channel.getName() == name) {`
`return channel;`
`}`

`if (create == true) {`
`return createChannel(name);`
`}`

`return null;`
`}`