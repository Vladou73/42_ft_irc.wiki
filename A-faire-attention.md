## utilisation de send

if you try to read/recv or write/send in any file descriptor without using poll() (or equivalent), your grade will be 0.' 


Est-ce que ça veut dire qu’il faut systématiquement vérifier qu’un socket client est prêt pour écriture avec EPOLLOUT avant de lui send des données ?


Pour l’instant j’utilise juste epoll pour recv les données reçues avec les events EPOLLIN. Merci beaucoup ! 
-->
Ouep, quel que soit le file descriptor il faut vérifier l'écriture avant de faire un write

Ok merci, et donc pour verifier ca ca implique de checker qu'un event EPOLLOUT a ete retourne par epoll_wait pour le fd en question ?


J'utilisais pas epoll pour ma part, mais oui c'est ça l'idée. C'est vraiment comme pour la lecture en fait