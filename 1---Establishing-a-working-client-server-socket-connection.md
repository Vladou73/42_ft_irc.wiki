Les étapes pour créer une connexion serveur/ client via socket

## A) Créer et bind un socket sur une adresse de notre serveur
Il s'agit de créer un point de communication sur une adresse IP valide de notre serveur
1. Préparation des inputs pour utiliser `getaddrinfo`


Créer une structure `struct addrinfo hints` et y renseigner le type d'adresse qu'on va chercher avec `getaddrinfo` ==> `memset` + Renseigner les différentes infos de la structure

2. Utiliser `getaddrinfo`
- préciser si besoin le `hostname/nodename` (si il s'agit de notre serveur local / local address, on peut laisser à `NULL` la valeur sera remplie par la suite automatiquement avec `bind()`).
- préciser le port sur lequel on veut écouter
- envoyer notre structure `hints` qu'on a préparé pour préciser qu'est-ce qu'on cherche comme type d'addr info
- puis il n'y aura plus qu'à parcourir toutes les adresses infos que getaddrinfo nous donne sous forme de liste chaînée (on doit aussi déclarer et fournir à `getaddrinfo` le 1er maillon de la chaîne)
- ne pas oublier de catch les erreurs possibles de getaddrinfo avec `gai_strerror()`

3. créer un socket sur une adresse valide de notre serveur


A host can have more that one IP address. For example an IPv4 and an IPv6 address, or multiple IPv4 addresses. Therefore getaddrinfo() gives you a pointer to a linked list of one or more addrinfo structures
- on doit parcourir la liste chaînée donnée par `getaddrinfo` et se connecter au premier auquel ça fonctionne
- A chaque tour on va tenter de créer un `socket()`

3. bis utiliser setsockopt() avec le flag SO_REUSEADDR en cas de crash

is a system call in C that allows you to set various options for a socket. One common option that is often set using setsockopt() is SO_REUSEADDR.

When you bind a socket to a local address using bind(), that address becomes unavailable for reuse by other sockets until the bound socket is closed. However, there are cases where you might want to bind a new socket to the same local address while the old socket is still active. For example, if you are implementing a server that needs to restart after a crash, you might want to bind a new socket to the same address as the old socket, even if the old socket hasn't yet been closed.


4. puis bind ce socket à notre port



bind it to the port we passed in to `getaddrinfo()` : call `bind()` to attach itself to a specific port number.
- `bind()` associates/assigns the socket with its local address (the address given in argument to `bind()`)
- `bind()` acts locally, which is to say it binds the end of the connection on the machine on which it is called, to the requested address and assigns the requested port to you.
- `bind()` is used for defining the communication end point.

5. Sortir de la boucle
Dès qu'on a réussi à créer un socket et à le bind avec notre serveur sur le port indiqué, on sort de la boucle ==> on a notre socket

### Example
```
#include <iostream>
#include <sys/types.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netdb.h>
#include <arpa/inet.h>
#include <string.h>
#include <string>
 
using namespace std;
 
int main()
{
    **// Create a socket**
    int listening = socket(AF_INET, SOCK_STREAM, 0);
    if (listening == -1)
    {
        cerr << "Can't create a socket! Quitting" << endl;
        return -1;
    }
 
    **// Bind the ip address and port to a socket**
    sockaddr_in hint;
    hint.sin_family = AF_INET;
    hint.sin_port = htons(54000);
    inet_pton(AF_INET, "0.0.0.0", &hint.sin_addr);
 
    bind(listening, (sockaddr*)&hint, sizeof(hint));
 
    **// Tell Winsock the socket is for listening**
    listen(listening, SOMAXCONN);
 
   ** // Wait for a connection**
    sockaddr_in client;
    socklen_t clientSize = sizeof(client);
 
    int clientSocket = accept(listening, (sockaddr*)&client, &clientSize);
 
    char host[NI_MAXHOST];      // Client's remote name
    char service[NI_MAXSERV];   // Service (i.e. port) the client is connect on
 
    memset(host, 0, NI_MAXHOST); // same as memset(host, 0, NI_MAXHOST);
    memset(service, 0, NI_MAXSERV);
 
    if (getnameinfo((sockaddr*)&client, sizeof(client), host, NI_MAXHOST, service, NI_MAXSERV, 0) == 0)
    {
        cout << host << " connected on port " << service << endl;
    }
    else
    {
        inet_ntop(AF_INET, &client.sin_addr, host, NI_MAXHOST);
        cout << host << " connected on port " << ntohs(client.sin_port) << endl;
    }
 
   ** // Close listening socket**
    close(listening);
 
   ** // While loop: accept and echo message back to client**
    char buf[4096];
 
    while (true)
    {
        memset(buf, 0, 4096);
 
        **// Wait for client to send data**
        int bytesReceived = recv(clientSocket, buf, 4096, 0);
        if (bytesReceived == -1)
        {
            cerr << "Error in recv(). Quitting" << endl;
            break;
        }
 
        if (bytesReceived == 0)
        {
            cout << "Client disconnected " << endl;
            break;
        }
 
        cout << string(buf, 0, bytesReceived) << endl;
 
        **// Echo message back to client**
        send(clientSocket, buf, bytesReceived + 1, 0);
    }
 
    **// Close the socket**
    close(clientSocket);
 
    return 0;
}
```

## B) Ecouter les événements arrivant sur ce socket avec poll()
`poll()` watches sets of file descriptors for events, such as incoming data ready to recv(), socket ready to send() data to
1. préparer le set de fds (correspondants à nos sockets) à observer
- allouer de la mémoire pour l'array des structures pollfd à observer `struct pollfd *pfds = malloc(sizeof *pfds * nombre_de_fd_voulus);` ==> Est-ce qu'on a besoin de plusieurs fds ou bien un seul (puisqu'on a qu'un seul port de notre serveur sur lequel on a mis un socket à écouter ?)
- renseigner le fd de notre socket précédemment créé dans un des `poll_fd` de notre array ainsi que le type d'event qu'on veut observer (bitwise ou avec les macros `POLLIN` `POLLOUT`)
- Lancer notre boucle principale infinie
- Dans cette boucle, lancer `poll()` sur notre array de fds et avec un timeout (on fait un timout négatif pour écouter à l'infini ?). Et voilà, on pause le systeme (un peu comme un sleep) en attendant qu'un event arrive et que poll réagisse
- After `poll()` returns, you can check the `revents` field to see if `POLLIN` or `POLLOUT` is set, indicating that
event occurred.

## C) next steps : listen et accept
- https://linux.die.net/man/2/listen
- https://linux.die.net/man/2/accept