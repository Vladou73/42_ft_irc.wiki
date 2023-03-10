A suggestion of project roadmap

# 1) Begin by establishing a working client/server socket connection

## Notions à comprendre
- un IRC : http://chi.cs.uchicago.edu/chirc/intro.html
- un socket : https://beej.us/guide/bgnet/pdf/bgnet_a4_c_1.pdf#chapter.2

## Les system calls
- exemples de system calls à la suite : https://beej.us/guide/bgnet/pdf/bgnet_a4_c_1.pdf#chapter.5 
- utilisation de la fonction poll() : https://beej.us/guide/bgnet/pdf/bgnet_a4_c_1.pdf


# 2) Then build on that : add the signals handling (CTRL+C, CTRL+D, CTRL+Z)

# 3) Only then begin the client registration system (NICK, USER, PASS)

# 4) The server commands (PING, OPER, KILL...)

# 5) The channel operations commands (JOIN, PART, INVITE, KICK, PRIVMSG, NOTICE...).