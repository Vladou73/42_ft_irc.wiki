List of channel operations : https://modern.ircdocs.horse/#channel-operations

### Command: JOIN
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