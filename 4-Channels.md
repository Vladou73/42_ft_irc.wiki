### Documentation officielle
- channel protocol : https://datatracker.ietf.org/doc/html/rfc2811
- channel part of the server protocol : https://www.rfc-editor.org/rfc/rfc2813#section-4.2

-  It is also REQUIRED that servers keep a nickname
   history to ensure that wherever a <nick> parameter is given, the
   server check its history in case it has recently been changed.

## Command: JOIN
- Parameters: <channel>[ %x7 <modes> ]
               *( "," <channel>[ %x7 <modes> ] )
- The JOIN command is used by client to start listening a specific
   channel. Whether or not a client is allowed to join a channel is
   checked only by the local server the client is connected to

- Numeric Replies:
```
           ERR_NEEDMOREPARAMS              ERR_BANNEDFROMCHAN
           ERR_INVITEONLYCHAN              ERR_BADCHANNELKEY
           ERR_CHANNELISFULL               ERR_BADCHANMASK
           ERR_NOSUCHCHANNEL               ERR_TOOMANYCHANNELS
           ERR_TOOMANYTARGETS              ERR_UNAVAILRESOURCE
           RPL_TOPIC
```
- Examples: JOIN message from WiZ: `:WiZ JOIN #Twilight_zone`