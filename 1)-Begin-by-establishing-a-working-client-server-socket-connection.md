Les étapes pour créer une connexion serveur/ client via socket

## 1) Créer un socket sur une adresse de notre serveur
Il s'agit de créer un point de communication sur une adresse IP valide de notre serveur
1. Préparation des inputs pour utiliser `getaddrinfo`


Créer une structure `struct addrinfo hints` et y renseigner le type d'adresse qu'on va chercher avec `getaddrinfo` ==> `memset` + Renseigner les différentes infos de la structure

2. Utiliser `getaddrinfo`


- préciser si besoin le `hostname/nodename` (si il s'agit de notre serveur local, on peut laisser à `NULL` la valeur sera remplie par la suite automatiquement avec `bind()`)
- préciser le port sur lequel on veut écouter
- envoyer notre structure `hints` qu'on a préparé pour préciser qu'est-ce qu'on cherche comme type d'addr info
- puis il n'y aura plus qu'à parcourir toutes les adresses infos que getaddrinfo nous donne sous forme de liste chaînée (on doit aussi déclarer et fournir à getaddrinfo le 1er maillon de la chaîne)
- ne pas oublier de catch les erreurs possibles de getaddrinfo avec `gai_strerror()`

3. créer un socket sur une adresse valide de notre serveur donnée par `getaddrinfo`
- on doit parcourir la liste chaînée 