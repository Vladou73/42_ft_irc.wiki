- [https://modern.ircdocs.horse/#command](https://modern.ircdocs.horse/#command)
- https://datatracker.ietf.org/doc/html/rfc2812

# REPLIES
Upon successful completion of the registration process, the server MUST send, in this order, the [RPL_WELCOME](https://modern.ircdocs.horse/#rplwelcome-001) (001), [RPL_YOURHOST](https://modern.ircdocs.horse/#rplyourhost-002) (002), [RPL_CREATED](https://modern.ircdocs.horse/#rplcreated-003) (003), [RPL_MYINFO](https://modern.ircdocs.horse/#rplmyinfo-004) (004), and at least one [RPL_ISUPPORT](https://modern.ircdocs.horse/#rplisupport-005) (005) numeric to the client. The server SHOULD then respond as though the client sent the [LUSERS](https://modern.ircdocs.horse/#lusers-message) command and return the appropriate numerics. If the user has client modes set on them automatically upon joining the network, the server SHOULD send the client the [RPL_UMODEIS](https://modern.ircdocs.horse/#rplumodeis-221) (221) reply or a [MODE](https://modern.ircdocs.horse/#mode-message) message with the client as target, preferably the former. The server MAY send other numerics and messages. The server MUST then respond as though the client sent it the [MOTD](https://modern.ircdocs.horse/#motd-message) command, i.e. it must send either the successful [Message of the Day](https://modern.ircdocs.horse/#motd-message) numerics or the [ERR_NOMOTD](https://modern.ircdocs.horse/#errnomotd-422) (422) numeric.

## [RPL_WELCOME (001)](https://modern.ircdocs.horse/#rplwelcome-001)
```   
"<client> :Welcome to the <networkname> Network, <nick>[!<user>@<host>]"
 ```
The first message sent after client registration, this message introduces the client to the network. The text used in the last param of this message varies wildly.

# COMMANDS
## PING command
```
     Command: PING
  Parameters: <token>
```
The PING command is sent by either clients or servers to check the other side of the connection is still connected and/or to check for connection latency, at the application layer.
The <token> may be any non-empty string.

When receiving a PING message, clients or servers must reply to it with a [PONG](https://modern.ircdocs.horse/#pong-message) message with the same <token> value. This allows either to match PONG with the PING they reply to, for example to compute latency.

Clients should not send PING during connection registration, though servers may accept it. Servers may send PING during connection registration and clients must reply to them.

Older versions of the protocol gave specific semantics to the <token> and allowed an extra parameter; but these features are not consistently implemented and should not be relied on. Instead, the <token> should be treated as an opaque value by the receiver.

Numeric Replies:

- [ERR_NEEDMOREPARAMS](https://modern.ircdocs.horse/#errneedmoreparams-461) (461)
```
  "<client> <command> :Not enough parameters"
```

- [ERR_NOORIGIN](https://modern.ircdocs.horse/#errnoorigin-409) (409)
```
"<client> :No origin specified"
```

## PONG command
```
     Command: PONG
  Parameters: [<server>] <token>
```
The PONG command is used as a reply to [PING](https://modern.ircdocs.horse/#ping-message) commands, by both clients and servers. The <token> should be the same as the one in the PING message that triggered this PONG.

Servers MUST send a <server> parameter, and clients SHOULD ignore it. It exists for historical reasons, and indicates the name of the server sending the PONG. Clients MUST NOT send a <server> parameter.

## OPER command
```
     Command: OPER
  Parameters: <name> <password>
```
The OPER command is used by a normal user to obtain IRC operator privileges. Both parameters are required for the command to be successful.

If the client does not send the correct password for the given name, the server replies with an ERR_PASSWDMISMATCH message and the request is not successful.

If the client is not connecting from a valid host for the given name, the server replies with an ERR_NOOPERHOST message and the request is not successful.

If the supplied name and password are both correct, and the user is connecting from a valid host, the RPL_YOUREOPER message is sent to the user. The user will also receive a [MODE](https://modern.ircdocs.horse/#mode-message) message indicating their new user modes, and other messages may be sent.

The <name> specified by this command is separate to the accounts specified by SASL authentication, and is generally stored in the IRCd configuration.

Numeric Replies:
- [ERR_NEEDMOREPARAMS](https://modern.ircdocs.horse/#errneedmoreparams-461) (461)
- [ERR_PASSWDMISMATCH](https://modern.ircdocs.horse/#errpasswdmismatch-464) (464)
```
  "<client> :Password incorrect"
```
- [ERR_NOOPERHOST](https://modern.ircdocs.horse/#errnooperhost-491) (491)
```
  "<client> :No O-lines for your host"
```
Indicates that an [OPER](https://modern.ircdocs.horse/#oper-message) command failed because the server has not been configured to allow connections from this client’s host to become an operator. The text used in the last param of this message may vary.
- [RPL_YOUREOPER](https://modern.ircdocs.horse/#rplyoureoper-381) (381)
```
  "<client> :You are now an IRC operator"
```
Sent to a client which has just successfully issued an [OPER](https://modern.ircdocs.horse/#oper-message) command and gained [operator](https://modern.ircdocs.horse/#operators) status. The text used in the last param of this message varies wildly.


## QUIT command
```
    Command: QUIT
 Parameters: [<reason>]
```
The QUIT command is used to terminate a client’s connection to the server. The server acknowledges this by replying with an [ERROR](https://modern.ircdocs.horse/#error-message) message and closing the connection to the client.

This message may also be sent from the server to a client to show that a client has exited from the network. This is typically only dispatched to clients that share a channel with the exiting user. When the QUIT message is sent to clients, <source> represents the client that has exited the network.

When connections are terminated by a client-sent QUIT command, servers SHOULD prepend <reason> with the ASCII string "Quit: " when sending QUIT messages to other clients, to represent that this user terminated the connection themselves. This applies even if <reason> is empty, in which case the reason sent to other clients SHOULD be just this "Quit: " string. However, clients SHOULD NOT change behaviour based on the prefix of QUIT message reasons, as this is not required behaviour from servers.

When a netsplit (the disconnecting of two servers) occurs, a QUIT message is generated for each client that has exited the network, distributed in the same way as ordinary QUIT messages. The <reason> on these QUIT messages SHOULD be composed of the names of the two servers involved, separated by a SPACE (' ', 0x20). The first name is that of the server which is still connected and the second name is that of the server which has become disconnected. If servers wish to hide or obscure the names of the servers involved, the <reason> on these messages MAY also be the literal ASCII string "*.net *.split" (i.e. the two server names are replaced with "*.net" and "*.split"). Software that implements the IRCv3 [batch Extension](http://ircv3.net/specs/extensions/batch-3.2.html) should also look at the [netsplit and netjoin](http://ircv3.net/specs/extensions/batch/netsplit-3.2.html) batch types.

If a client connection is closed without the client issuing a QUIT command to the server, the server MUST distribute a QUIT message to other clients informing them of this, distributed in the same was an ordinary QUIT message. Servers MUST fill <reason> with a message reflecting the nature of the event which caused it to happen. For instance, "Ping timeout: 120 seconds", "Excess Flood", and "Too many connections from this IP" are examples of relevant reasons for closing or for a connection with a client to have been closed.

Command Example:
```
  QUIT :Gone to have lunch         ; Client exiting from the network
```
Message Example:
```
  :dan-!d@localhost QUIT :Quit: Bye for now!
                                   ; dan- is exiting the network with
                                   the message: "Quit: Bye for now!"
```


## MODE command
Parameters: `<target> [<modestring> [<mode arguments>...]]`
The MODE command is used to set or remove options (or modes) from a given target.

### User mode
https://modern.ircdocs.horse/#user-mode


- If `<target>` is a nickname that does not exist on the network, the [ERR_NOSUCHNICK](https://modern.ircdocs.horse/#errnosuchnick-401) (401) numeric is returned. If <target> is a different nick than the user who sent the command, the [ERR_USERSDONTMATCH](https://modern.ircdocs.horse/#errusersdontmatch-502) (502) numeric is returned.
- If `<modestring>` is not given, the [RPL_UMODEIS](https://modern.ircdocs.horse/#rplumodeis-221) (221) numeric is sent back containing the current modes of the target user.
- If `<modestring>` is given, the supplied modes will be applied, and a MODE message will be sent to the user containing the changed modes.
- If one or more modes sent are not implemented on the server, the server MUST apply the modes that are implemented, and then send the [ERR_UMODEUNKNOWNFLAG](https://modern.ircdocs.horse/#errumodeunknownflag-501) (501) in reply along with the MODE message.

Numeric replies
- ERR_NEEDMOREPARAMS              
- ERR_UMODEUNKNOWNFLAG
- RPL_UMODEIS
- ERR_USERSDONTMATCH

### Channel mode
https://modern.ircdocs.horse/#channel-mode


ERRORS
- If `<target>` is a channel that does not exist, the [ERR_NOSUCHCHANNEL](https://modern.ircdocs.horse/#errnosuchchannel-403) (403) numeric is returned.
- If <modestring> is given, the user sending the command MUST have appropriate channel privileges on the target channel to change the modes given. If a user does not have appropriate privileges to change modes on the target channel, the server MUST NOT process the message, and [ERR_CHANOPRIVSNEEDED](https://modern.ircdocs.horse/#errchanoprivsneeded-482) (482) numeric is returned.

NO ERRORS
- If `<modestring>` is not given, the [RPL_CHANNELMODEIS](https://modern.ircdocs.horse/#rplchannelmodeis-324) (324) numeric is returned. Servers MAY choose to hide sensitive information such as channel keys when sending the current modes. Servers MAY also return the [RPL_CREATIONTIME](https://modern.ircdocs.horse/#rplcreationtime-329) (329) numeric following RPL_CHANNELMODEIS.
- If `<modestring>` is given and If the user has permission to change modes on the target, the supplied modes will be applied based on the type of the mode (see below). For type A, B, and C modes, arguments will be sequentially obtained from <mode arguments>. If a type B or C mode does not have a parameter when being set, the server MUST ignore that mode. If a type A mode has been sent without an argument, the contents of the list MUST be sent to the user, unless it contains sensitive information the user is not allowed to access. When the server is done processing the modes, a MODE command is sent to all members of the channel containing the mode changes. Servers MAY choose to hide sensitive information when sending the mode changes.

### modestring
`<modestring>` starts with a plus (`+`, 0x2B) or minus (`-`, 0x2D) character, and is made up of the following characters:
- `+`: Adds the following mode(s).
- `-`: Removes the following mode(s).
- `a-zA-Z`: Mode letters, indicating which modes are to be added/removed.

### mode types
There are four categories of channel modes, defined as follows:

- Type A: Modes that add or remove an address to or from a list. These modes MUST always have a parameter when sent from the server to a client. A client MAY issue this type of mode without an argument to obtain the current contents of the list. The numerics used to retrieve contents of Type A modes depends on the specific mode. Also see the [EXTBAN](https://modern.ircdocs.horse/#extban-parameter) parameter.
- Type B: Modes that change a setting on a channel. These modes MUST always have a parameter.
- Type C: Modes that change a setting on a channel. These modes MUST have a parameter when being set, and MUST NOT have a parameter when being unset.
- Type D: Modes that change a setting on a channel. These modes MUST NOT have a parameter.

https://modern.ircdocs.horse/#channel-modes

## OPER
Parameters: `<name>` `<password>`

The OPER command is used by a normal user to obtain IRC operator privileges. 


ERRORS
- Both parameters are required for the command to be successful
- If the client does not send the correct password for the given name, the server replies with an ERR_PASSWDMISMATCH message and the request is not successful
- If the client is not connecting from a valid host for the given name, the server replies with an ERR_NOOPERHOST message and the request is not successful.

If the supplied name and password are both correct, and the user is connecting from a valid host, the RPL_YOUREOPER message is sent to the user. The user will also receive a [MODE](https://modern.ircdocs.horse/#mode-message) message indicating their new user modes, and other messages may be sent.

The `<name>` specified by this command is separate to the accounts specified by SASL authentication, and is generally stored in the IRCd configuration.

Exemple : `OPER foo bar` ; Attempt to register as an operator using a name of "foo" and the password "bar".

Numeric Replies:
- [ERR_NEEDMOREPARAMS](https://modern.ircdocs.horse/#errneedmoreparams-461) (461)
- [ERR_PASSWDMISMATCH](https://modern.ircdocs.horse/#errpasswdmismatch-464) (464)
- [ERR_NOOPERHOST](https://modern.ircdocs.horse/#errnooperhost-491) (491)
- [RPL_YOUREOPER](https://modern.ircdocs.horse/#rplyoureoper-381) (381)

### config file
https://www.unrealircd.org/docs/Configuration#Oper_block


## KILL
Parameters: `<nickname>` `<comment>`

The KILL command is used to close the connection between a given client and the server they are connected to. KILL is a privileged command and is available only to IRC Operators. `<nickname>` represents the user to be ‘killed’, and `<comment>` is shown to all users and to the user themselves upon being killed.

When a KILL command is used
- the client being killed receives the KILL message, and the `<source>` of the message SHOULD be the operator who performed the command.
- The user being killed and every user sharing a channel with them receives a [QUIT](https://modern.ircdocs.horse/#quit-message) message representing that they are leaving the network. The `<reason>` on this QUIT message typically has the form: `Killed (<killer> (<reason>))` where `<killer>` is the nickname of the user who performed the KILL.
- The user being killed then receives the [ERROR](https://modern.ircdocs.horse/#error-message) message, typically containing a `<reason>` of `Closing Link: <servername> (Killed (<killer> (<reason>)))`. After this, their connection is closed.


Autre documentation, ce n'est pas la même chose qui est demandée https://datatracker.ietf.org/doc/html/rfc2812#section-3.7.1
When a client is removed as the result of a KILL message, the server
   SHOULD add the nickname to the list of unavailable nicknames in an
   attempt to avoid clients to reuse this name immediately which is
   usually the pattern of abusive behaviour often leading to useless
   "KILL loops".  See the "IRC Server Protocol" document [[IRC-SERVER](https://datatracker.ietf.org/doc/html/rfc2812#ref-IRC-SERVER)]
   for more information on this procedure.

   The comment given MUST reflect the actual reason for the KILL.For users it is left
   up to them to provide an adequate reason to satisfy others who see
   it.  To prevent/discourage fake KILLs from being generated to hide
   the identify of the KILLer, the comment also shows a 'kill-path'
   which is updated by each server it passes through, each prepending
   its name to the path.

Clients can rejoin instantly after this command is performed on them.


### Numeric Replies:
- `ERR_NOPRIVILEGES`
- `ERR_NEEDMOREPARAMS`
- `ERR_NOSUCHNICK`
- `ERR_CANTKILLSERVER`

