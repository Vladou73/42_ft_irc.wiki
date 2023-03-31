Un client IRC est un logiciel client capable de se connecter au protocole de communication de messagerie instantanée IRC.

Dans un réseau informatique, un client est le logiciel qui envoie des demandes à un serveur. Il peut s'agir d'un logiciel manipulé par une personne, ou d'un bot. Est appelé client aussi bien l'ordinateur depuis lequel les demandes sont envoyées que le logiciel qui contient les instructions relatives à la formulation des demandes et la personne qui opère les demandes.

L'ordinateur client est généralement un ordinateur personnel ordinaire, équipés de logiciels relatifs aux différents types de demandes qui vont être envoyées, comme un navigateur web, un logiciel client pour le World wide web.

exemple : Irssi [https://irssi.org/](https://irssi.org/)


Liste des specifications pour les clients IRC se connectant a un server en tant que user : https://datatracker.ietf.org/doc/html/rfc2812

## Labels

- a netwide unique identifier (whose format depends on the type of
   client)

### Users
- Each user is distinguished from other users by a unique nickname with max length = 9 characters.  See the protocol
   grammar rules ([section 2.3.1](https://datatracker.ietf.org/doc/html/rfc2812#section-2.3.1)) for what may and may not be used in a
   nickname.


### Operators
** -> TO DO** : eclaircir ce qui est inclus dans le projet


a special class of users (operators) is allowed to perform
   general maintenance functions on the network. Operators SHOULD be able to perform
   basic network tasks such as disconnecting and reconnecting servers as
   needed.  In recognition of this need, the protocol discussed herein
   provides for operators only to be able to perform such functions.

   Exemples
- `KILL` : see [section 3.7.1](https://datatracker.ietf.org/doc/html/rfc2812#section-3.7.1).
- `SQUIT` and `CONNECT` : [3.1.8](https://datatracker.ietf.org/doc/html/rfc2812#section-3.1.8)

## Messages 
Un message comporte jusqu'a 3 parties. The prefix, command, and all parameters are separated
   by one ASCII space character (0x20) each
- the prefix (OPTIONAL)
- the command
- the command parameters (max 15 chars)

### Prefix
- The presence of a prefix is indicated with a single leading ASCII colon character (':', 0x3b), which MUST be the first character of the    message itself. There MUST be NO gap (whitespace) between the colon and the prefix. 
- The prefix is used by servers to indicate the true origin of the message.  If the prefix is missing from the message, it is assumed to have originated from the connection from which it was received from.  **Clients SHOULD NOT use a prefix when sending a message; if they use one, the only valid prefix is the registered nickname associated with the client.

### Command
The command MUST either be a valid IRC command or a 3 digit number represented in ASCII text.

### taille et fin de message
- Fin : IRC messages are always lines of characters terminated with a CR-LF (Carriage Return - Line Feed) pair `/r/n`
- Taille : messages SHALL NOT exceed 512 characters including the trailing CR-LF. Thus, there are 510 characters maximum allowed for the command and its parameters. There is no provision for continuation of message lines.  See [section 6](https://datatracker.ietf.org/doc/html/rfc2812#section-6) for more details about current implementations.


## Securite
** - TO DO** : Voir les points dont on doit se soucier



   The IRC protocol itself enables several possibilities of transferring
   data between clients, and just like with other transfer mechanisms
   like email, the receiver of the data has to be careful about how the
   data is handled. For more information on security issues with the IRC
   protocol, see for example http://www.irchelp.org/irchelp/security/.