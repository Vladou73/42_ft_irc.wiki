- `int` socket descriptor : descripteur référençant la socket
- `socket()` crée un point de communication, et renvoie un descripteur.  `#include <sys/socket.h> ; int socket(int domain, int type, int protocol);`
- `Stream sockets` (`SOCK_STREAM`) : c'est un type de socket. Support de dialogue garantissant l'intégrité des données, fournissant un flux de données binaires. They use the “The Transmission Control Protocol” (“TCP”). TCP makes sure your data arrives sequentially and error-free

- struct `addrinfo`. This structure is used to prep the socket address structures for subsequent use. It’s also used in host name lookups, and service name lookups. it’s one of the first things you’ll call when making a connection.
- The `sockaddr` family of structures are designed to represent network addresses for different networking protocols.  The structure struct sockaddr is a generic structure that is used across calls to various socket library routines



### Poll

poll() est une variation de [select](http://manpagesfr.free.fr/man/man2/select.2.html)(2) : il attend que l'un des descripteurs de fichier parmi un ensemble soit prêt pour effectuer des entrées-sorties.

L'ensemble des descripteurs de fichier à surveiller est indiqué dans l'argument `fds` qui est un tableau de structures nfds du type : `struct pollfd`


- `struct pollfd { int fd; _// the socket descriptor;_ short events; `// bitmap of events we're interested in;` short revents; `// when poll() returns, bitmap of events that occurred` };`