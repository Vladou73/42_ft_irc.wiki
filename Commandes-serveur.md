Doc a creer

[https://modern.ircdocs.horse/#command](https://modern.ircdocs.horse/#command)

Additionally, some servers also send a [PING] and require a matching [PONG] from the client before continuing. This exchange may happen immediately on connection and at any time during connection registration, so clients MUST respond correctly to it.

Upon successful completion of the registration process, the server MUST send, in this order, the [RPL_WELCOME](https://modern.ircdocs.horse/#rplwelcome-001) (001), [RPL_YOURHOST](https://modern.ircdocs.horse/#rplyourhost-002) (002), [RPL_CREATED](https://modern.ircdocs.horse/#rplcreated-003) (003), [RPL_MYINFO](https://modern.ircdocs.horse/#rplmyinfo-004) (004), and at least one [RPL_ISUPPORT](https://modern.ircdocs.horse/#rplisupport-005) (005) numeric to the client. The server SHOULD then respond as though the client sent the [LUSERS](https://modern.ircdocs.horse/#lusers-message) command and return the appropriate numerics. If the user has client modes set on them automatically upon joining the network, the server SHOULD send the client the [RPL_UMODEIS](https://modern.ircdocs.horse/#rplumodeis-221) (221) reply or a [MODE](https://modern.ircdocs.horse/#mode-message) message with the client as target, preferably the former. The server MAY send other numerics and messages. The server MUST then respond as though the client sent it the [MOTD](https://modern.ircdocs.horse/#motd-message) command, i.e. it must send either the successful [Message of the Day](https://modern.ircdocs.horse/#motd-message) numerics or the [ERR_NOMOTD](https://modern.ircdocs.horse/#errnomotd-422) (422) numeric.

# REPLIES

Upon successful completion of the registration process, the server MUST send, in this order, the [[RPL_WELCOME]]((https://modern.ircdocs.horse/#rplwelcome-001) (001)), [RPL_YOURHOST](https://modern.ircdocs.horse/#rplyourhost-002) (002), [RPL_CREATED](https://modern.ircdocs.horse/#rplcreated-003) (003), [RPL_MYINFO](https://modern.ircdocs.horse/#rplmyinfo-004) (004), and at least one [RPL_ISUPPORT](https://modern.ircdocs.horse/#rplisupport-005) (005) numeric to the client. The server SHOULD then respond as though the client sent the [LUSERS](https://modern.ircdocs.horse/#lusers-message) command and return the appropriate numerics. If the user has client modes set on them automatically upon joining the network, the server SHOULD send the client the [RPL_UMODEIS](https://modern.ircdocs.horse/#rplumodeis-221) (221) reply or a [MODE](https://modern.ircdocs.horse/#mode-message) message with the client as target, preferably the former. The server MAY send other numerics and messages. The server MUST then respond as though the client sent it the [MOTD](https://modern.ircdocs.horse/#motd-message) command, i.e. it must send either the successful [Message of the Day](https://modern.ircdocs.horse/#motd-message) numerics or the [ERR_NOMOTD](https://modern.ircdocs.horse/#errnomotd-422) (422) numeric.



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



