## socket()
`#include <sys/socket.h> ; int socket(int domain, int type, int protocol);`


`socket()` crée un point de communication, et renvoie un descripteur/Allocate a socket descriptor.


Returns a new socket descriptor that you can use to do sockety things with. This is generally the first call
in the whopping process of writing a socket program, and you can use the result for subsequent calls to
`listen()`, `bind()`, `accept()`, or a variety of other functions.
In usual usage, you get the values for these parameters from a call to getaddrinfo(), as shown in the
example below. But you can fill them in by hand if you really want to.

- `Stream sockets` (`SOCK_STREAM`) : c'est un type de socket. Support de dialogue garantissant l'intégrité des données, fournissant un flux de données binaires. They use the “The Transmission Control Protocol” (“TCP”). TCP makes sure your data arrives sequentially and error-free

- struct `addrinfo`. This structure is used to prep the socket address structures for subsequent use. It’s also used in host name lookups, and service name lookups. it’s one of the first things you’ll call when making a connection.

- The `sockaddr` family of structures are designed to represent network addresses for different networking protocols.  The structure `struct sockaddr` is a generic structure that is used across calls to various socket library routines

## getaddrinfo

`int getaddrinfo(const char *nodename, const char *servname, const struct addrinfo *hints, struct addrinfo **res);`

`getaddrinfo()` is an excellent function that will return information on a particular host name (such as its
IP address) and load up a `struct sockaddr` for you, taking care of the gritty details (like if it’s IPv4 or
IPv6). It replaces the old functions gethostbyname() and getservbyname().

**Parameters**
- `nodename` = hostname or address. The address can be either a host name, like “www.example.com”, or an IPv4 or IPv6 address (passed as a string). This parameter can also be NULL if you’re using the AI_PASSIVE flag.
- The `servname` parameter is basically the port number (passed as a string, like “80”), or it can be a service name, like “http” or “tftp” or “smtp” or “pop”, etc.
- for input parameters, we have `hints.` This is really where you get to define what the getaddrinfo() function is going to do.
- after call of `getaddrinfo` The `res` will now point to a linked list of struct addrinfos, and you can go through this list to get all the addresses that match what you passed in with the `hints`.

### To do before using getaddrinfo
the input parameter `struct addrinfo *hints` has to be prepared before using `getaddrinfo`

```
struct addrinfo {
int ai_flags; // AI_PASSIVE, AI_CANONNAME, ...
int ai_family; // AF_xxx
int ai_socktype; // SOCK_xxx
int ai_protocol; // 0 (auto) or IPPROTO_TCP, IPPROTO_UDP
socklen_t ai_addrlen; // length of ai_addr
char *ai_canonname; // canonical name for nodename
struct sockaddr *ai_addr; // binary address
struct addrinfo *ai_next; // next structure in linked list
};
```
- Zero the whole structure `hints` : `memset(&hints, 0, sizeof hints);`
- chose the flags you want + ai (address infos) you want

### how to use addrinfo linked list

Now, it’s possible to get some addresses that don’t work for one reason or another, so what the Linux man
page does is loops through the list doing a call to `socket()` and `connect()` (or `bind()` if you’re setting
up a server with the `AI_PASSIVE` flag) until it succeeds.


A host can have more that one IP address. For example an IPv4 and an IPv6 address, or multiple IPv4 addresses. Therefore `getaddrinfo()` gives you a pointer to a linked list of one or more `addrinfo` structures, and `ai_next` is the pointer to the next element, or `NULL` for the last element in the list.


[Purpose of Linked list in struct addrinfo{} in socket programming](https://stackoverflow.com/questions/21797913/purpose-of-linked-list-in-struct-addrinfo-in-socket-programming)



C'est pour ça qu'on a besoin d'une boucle pour parcourir la linked list et pour chopper toutes les IP address du host concerné

### Others

- see errors : Returns zero on success, or nonzero on error. If it returns nonzero, you can use the function
gai_strerror() to get a printable version of the error code in the return value

- free memory : `void freeaddrinfo(struct addrinfo *ai)` to avoid leaks
Finally, when you’re done with the linked list, you need to call freeaddrinfo() to free up the memory
(or it will be leaked, and Some People will get upset).

## Poll
`int poll(struct pollfd *ufds, unsigned int nfds, int timeout);`


`poll()` est une variation de [select](http://manpagesfr.free.fr/man/man2/select.2.html)(2) : il attend que l'un des descripteurs de fichier parmi un ensemble soit prêt pour effectuer des entrées-sorties.


In a nutshell, we’re going to ask the operating system to let us
know when some data is ready to read on which sockets. In the meantime, our process can go to sleep,
saving system resources.
The general gameplan is to keep an array of `struct pollfds` with information about which socket
descriptors we want to monitor, and what kind of events we want to monitor for. The OS will block on
the `poll()` call until one of those events occurs (e.g. “socket ready to read!”) or until a user-specified
timeout occurs.


This function is very similar to `select()` in that they both watch sets of file descriptors for events, such
as incoming data ready to `recv()`, socket ready to `send()` data to, out-of-band data ready to `recv()`,
errors, etc.
The basic idea is that you pass an array of `nfds struct pollfds` in `ufds`, along with a timeout in
milliseconds (1000 milliseconds in a second). The timeout can be negative if you want to wait forever.
If no event happens on any of the socket descriptors by the timeout, `poll()` will return.

### pollfds
L'ensemble des descripteurs de fichier à surveiller est indiqué dans l'argument `fds` qui est un tableau de structures `nfds` du type : `struct pollfd`

```
struct pollfd {
 int fd; // the socket descriptor
 short events; // bitmap of events we're interested in
 short revents; // when poll() returns, bitmap of events that occurred 
}
```
Each element in the array of `struct pollfds` represents one socket descriptor

If you have only one server, you will typically have only one listener socket that is bound to a specific port and is waiting for incoming connections from clients. The file descriptor associated with this listener socket is what you're setting up in the code you provided using `pfds[0].fd = listener.`

However, as clients connect to the server, the server will create new file descriptors to handle communication with each client. These file descriptors represent the client sockets and are used to send and receive data between the server and the client.

In a typical server implementation, you might use an event-driven model, where the server listens on the listener socket for incoming connections using `poll()` or a similar system call. When a new client connects, the server creates a new file descriptor to represent the client socket, and adds this file descriptor to the list of file descriptors that the server is monitoring using `poll()`.

Each file descriptor has an associated integer value that is used to identify the socket or file that the descriptor represents. These integers are called file descriptor numbers, or "fd" for short, and are used to perform I/O operations on the corresponding socket or file. The file descriptor numbers start from 0 and are assigned sequentially by the operating system as new file descriptors are created.

In the code you provided, pfds is an array of `pollfd` structures, which represent the file descriptors that the program is monitoring with `poll()`. `pfds[0]` corresponds to the listener socket file descriptor, and pfds[0].fd is set to the file descriptor number of the listener socket. Additional elements in the pfds array can be used to monitor other file descriptors, such as client sockets, if your server supports multiple clients.

Test for events on multiple sockets simultaneously