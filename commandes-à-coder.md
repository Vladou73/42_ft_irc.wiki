

Command | Usage | Description
-- | -- | -- |
Invite | channels | The INVITE command is used to invite a user to a channel.
Join | channels | The JOIN command indicates that the client wants to join the given channel(s), each channel using the given key for it.
Kick | channels | The KICK command can be used to request the forced removal of a user from a channel.
Mode | channels | The MODE command is used to set or remove  options (or modes) from a given target. Our user modes : i, o. Our  channels modes: b,k,m,o,p,s,t,v
Names | channels | The NAMES command is used to view the nicknames joined to a channel and their channel membership prefixes.
Part | channels |  The PART command removes the client from the given channel(s).
Topic | channels | The TOPIC command is used to change or view the topic of the given channel.
Privmsg | client - channels | The PRIVMSG command is used to send private messages between users, as well as to send messages to channels.
Notice | client - channels | The NOTICE command is used to send notices between users, as well as to send notices to channels. The difference between NOTICE and PRIVMSG is that automatic replies must never be sent in response to a NOTICE message.
List | client | The LIST command is used to get a list of channels along with some information about each channel.
Oper | client |The OPER command is used by a normal user to obtain IRC operator privileges.
Ping | client | The PING command is sent by either clients  or servers to check the other side of the connection is still connected  and/or to check for connection latency, at the application layer.
Quit | client | The QUIT command is used to terminate a client’s connection to the server. The server acknowledges this by replying with an ERROR message and closing the connection to the client.
**_User_** | client | The USER command is used at the beginning of a connection to specify the username and realname of a new user.
**_Pass_** | client | The PASS command is used to set a  ‘connection password’. If set, the password must be set before any  attempt to register the connection is made.
**_Nick_** | client | The NICK command is used to give the client a nickname or change the previous one.
Kill | operator | The KILL command is used to close the connection between a given client and the server they are connected to. KILL is a privileged command and is available only to IRC Operators.


<h2 dir="auto"><a id="user-content-gift-some-tips-graphs-and-other-ressources" class="anchor" aria-hidden="true" href="https://github.com/marineks/Ft_irc/blob/main/README.md#gift-some-tips-graphs-and-other-ressources"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2>