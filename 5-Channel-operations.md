List of channel operations : https://modern.ircdocs.horse/#channel-operations

### Command: JOIN
- Parameters: <channel>[ %x7 <modes> ]
               *( "," <channel>[ %x7 <modes> ] )
- The JOIN command is used by client to start listening a specific
   channel. Whether or not a client is allowed to join a channel is
   checked only by the local server the client is connected to

- To create a new channel or become part of an existing channel, a user is required to join the channel using the [JOIN](https://modern.ircdocs.horse/#join-message) command. If the channel doesn’t exist prior to joining, the channel is created and the creating user becomes a channel operator. If the channel already exists, whether or not the client successfully joins that channel depends on the modes currently set on the channel. For example, if the channel is set to invite-only mode (+i), the client only joins the channel if they have been invited by another user or they have been exempted from requiring an invite by the channel operators.
- A user may be joined to several channels at once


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