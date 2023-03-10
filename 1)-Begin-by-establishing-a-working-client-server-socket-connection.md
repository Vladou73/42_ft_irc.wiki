Les étapes pour créer une connexion serveur/ client via socket

## 1) Créer un socket sur une adresse de notre serveur
Il s'agit de créer un point de communication sur une adresse IP valide de notre serveur
1. Préparation des inputs pour utiliser `getaddrinfo`


Créer une structure `struct addrinfo` et y renseigner le type d'adresse qu'on va chercher avec `getaddrinfo`. `memset` + Renseigner les différentes 
