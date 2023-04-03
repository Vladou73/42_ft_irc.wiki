Un client IRC est un logiciel client capable de se connecter au protocole de communication de messagerie instantanée IRC.

Dans un réseau informatique, un client est le logiciel qui envoie des demandes à un serveur. Il peut s'agir d'un logiciel manipulé par une personne, ou d'un bot. Est appelé client aussi bien l'ordinateur depuis lequel les demandes sont envoyées que le logiciel qui contient les instructions relatives à la formulation des demandes et la personne qui opère les demandes.

L'ordinateur client est généralement un ordinateur personnel ordinaire, équipés de logiciels relatifs aux différents types de demandes qui vont être envoyées, comme un navigateur web, un logiciel client pour le World wide web.

exemples : 
- Irssi [https://irssi.org/](https://irssi.org/)
- [Netcat](https://www.commandlinux.com/man-page/man1/nc.1.html) (nc) : https://linux.die.net/man/1/nc

Liste des specifications pour les clients IRC se connectant a un server en tant que user : https://datatracker.ietf.org/doc/html/rfc2812

## Connexion

https://datatracker.ietf.org/doc/html/rfc2812#section-3.1




When a server successfully registers a new user connection, it is
   REQUIRED to send to the user unambiguous messages stating: the user
   identifiers upon which it was registered (RPL_WELCOME), the server
   name and version (RPL_YOURHOST), the server birth information
   (RPL_CREATED), available user and channel modes (RPL_MYINFO), and it
   MAY send any introductory messages which may be deemed appropriate.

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

## Securite
*- TO DO* : Voir les points dont on doit se soucier



   The IRC protocol itself enables several possibilities of transferring
   data between clients, and just like with other transfer mechanisms
   like email, the receiver of the data has to be careful about how the
   data is handled. For more information on security issues with the IRC
   protocol, see for example http://www.irchelp.org/irchelp/security/.