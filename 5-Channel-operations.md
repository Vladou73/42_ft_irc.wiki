List of channel operations : https://modern.ircdocs.horse/#channel-operations

### Command: JOIN
- Parameters: `<channel>{,<channel>} [<key>{,<key>}]`

- The JOIN command indicates that the client wants to join the given channel(s), each channel using the given key for it. The server receiving the command checks whether or not the client can join the given channel, and processes the request. Servers MUST process the parameters of this command as lists on incoming commands from clients, with the first <key> being used for the first <channel>, the second <key> being used for the second <channel>, etc.


- To create a new channel or become part of an existing channel, a user is required to join the channel using the [JOIN](https://modern.ircdocs.horse/#join-message) command. If the channel doesn’t exist prior to joining, the channel is created and the creating user becomes a channel operator. If the channel already exists, whether or not the client successfully joins that channel depends on the modes currently set on the channel. For example, if the channel is set to invite-only mode (+i), the client only joins the channel if they have been invited by another user or they have been exempted from requiring an invite by the channel operators.
- A user may be joined to several channels at once

- the first client who joins a #normal or a &local channel is made a [channel operator](https://modern.ircdocs.horse/#channel-operators), along with the appropriate channel membership prefix.

- While a client is joined to a channel, they receive all relevant information about that channel including the JOIN, PART, KICK, and MODE messages affecting the channel. They receive all PRIVMSG and NOTICE messages sent to the channel, and they also receive QUIT messages from other clients joined to the same channel (to let them know those users have left the channel and the network). This allows them to keep track of other channel members and channel modes.

If a client’s JOIN command to the server is successful, the server MUST send, in this order:
- A JOIN message with the client as the message <source> and the channel they have joined as the first parameter of the message.
- The channel’s topic (with [RPL_TOPIC](https://modern.ircdocs.horse/#rpltopic-332) (332) and optionally [RPL_TOPICWHOTIME](https://modern.ircdocs.horse/#rpltopicwhotime-333) (333)), and no message if the channel does not have a topic.
- A list of users currently joined to the channel (with one or more [RPL_NAMREPLY](https://modern.ircdocs.horse/#rplnamreply-353) (353) numerics followed by a single [RPL_ENDOFNAMES](https://modern.ircdocs.horse/#rplendofnames-366) (366) numeric). These RPL_NAMREPLY messages sent by the server MUST include the requesting client that has just joined the channel.

- Note that this command also accepts the special argument of ("0", 0x30) instead of any of the usual parameters, which requests that the sending client leave all channels they are currently connected to. The server will process this command as though the client had sent a [PART](https://modern.ircdocs.horse/#part-message) command for each channel they are a member of.

- This message may be sent from a server to a client to notify the client that someone has joined a channel. In this case, the message <source> will be the client who is joining, and <channel> will be the channel which that client has joined. Servers SHOULD NOT send multiple channels in this message to clients, and SHOULD distribute these multiple-channel JOIN messages as a series of messages with a single channel name on each.

- Numeric Replies:
```
           ERR_NEEDMOREPARAMS              ERR_BANNEDFROMCHAN
           ERR_INVITEONLYCHAN              ERR_BADCHANNELKEY
           ERR_CHANNELISFULL               ERR_BADCHANMASK
           ERR_NOSUCHCHANNEL               ERR_TOOMANYCHANNELS
           ERR_TOOMANYTARGETS              ERR_UNAVAILRESOURCE
           RPL_TOPIC
```
Command Examples:
```
  JOIN #foobar                    ; join channel #foobar.
  JOIN &foo fubar                 ; join channel &foo using key "fubar".
  JOIN #foo,&bar fubar            ; join channel #foo using key "fubar"
                                  and &bar using no key.
  JOIN #foo,#bar fubar,foobar     ; join channel #foo using key "fubar".
                                  and channel #bar using key "foobar".
  JOIN #foo,#bar                  ; join channels #foo and #bar.
```
Message Examples:
```
  :WiZ JOIN #Twilight_zone        ; WiZ is joining the channel
                                  #Twilight_zone
  :dan-!d@localhost JOIN #test    ; dan- is joining the channel #test
```

### Command: PART
Parameters: `<channel>{,<channel>} [<reason>]`

The PART command removes the client from the given channel(s). On sending a successful PART command, the user will receive a PART message from the server for each channel they have been removed from. `<reason>` is the reason that the client has left the channel(s).


Errors - For each channel in the parameter of this command
- if the channel exists and the client is not joined to it, they will receive an [ERR_NOTONCHANNEL](https://modern.ircdocs.horse/#errnotonchannel-442) (442) reply and that channel will be ignored.
- If the channel does not exist, the client will receive an [ERR_NOSUCHCHANNEL](https://modern.ircdocs.horse/#errnosuchchannel-403) (403) reply and that channel will be ignored.


This message may be sent from a server to a client to notify the client that someone has been removed from a channel. In this case, the message `<source>` will be the client who is being removed, and `<channel>` will be the channel which that client has been removed from. Servers SHOULD NOT send multiple channels in this message to clients, and SHOULD distribute these multiple-channel PART messages as a series of messages with a single channel name on each. If a PART message is distributed in this way, `<reason>` (if it exists) should be on each of these messages.

Numeric Replies:
- [ERR_NEEDMOREPARAMS](https://modern.ircdocs.horse/#errneedmoreparams-461) (461)
- [ERR_NOSUCHCHANNEL](https://modern.ircdocs.horse/#errnosuchchannel-403) (403)
- [ERR_NOTONCHANNEL](https://modern.ircdocs.horse/#errnotonchannel-442) (442)