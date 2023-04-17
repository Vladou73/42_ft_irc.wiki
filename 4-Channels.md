### Documentation officielle
- modern ircdocs : https://modern.ircdocs.horse/#channels
- channel protocol : https://datatracker.ietf.org/doc/html/rfc2811
- channel part of the server protocol : https://www.rfc-editor.org/rfc/rfc2813#section-4.2


### Channel rules
- A channel is a named group of one or more clients.
- All clients in the channel will receive all messages addressed to that channel.
- The channel is created implicitly when the first client joins it, and the channel ceases to exist when the last client leaves it.
- While the channel exists, any client can reference the channel using the name of the channel. Networks that support the concept of ‘channel ownership’ may persist specific channels in some way while no clients are connected to them.

### Channel names
- Channel names are strings (beginning with specified prefix characters). A
- part from the requirement of the first character being a valid [channel type](https://modern.ircdocs.horse/#channel-types) prefix character;
- restriction in channel names : it may not contain any spaces (` `, 0x20), a control G / BELL (`^G`, 0x07), or a comma (`,`, 0x2C) (which is used as a list item separator by the protocol).

### Channel types
https://modern.ircdocs.horse/#channel-types : There are several types of channels used in the IRC protocol.
- [regular channel](https://modern.ircdocs.horse/#regular-channels-), which is known to all servers that are connected to the network. The prefix character for this type of channel is (`#`, 0x23).
- server-specific or [local channels](https://modern.ircdocs.horse/#local-channels-), where the clients connected can only see and talk to other clients on the same server. The prefix character for this type of channel is (`&`, 0x26).
- Other types of channels are described in the [Channel Types](https://modern.ircdocs.horse/#channel-types) section.

### Modes -> est ce qu'on doit le faire ?
channel modes can alter the characteristics and behaviour of individual channels. See the [Channel Modes](https://modern.ircdocs.horse/#channel-modes) section for more information on these.

- ON NE TRAITE PAS LES USER MODE, SEULEMENT LES CHANNEL MODES https://modern.ircdocs.horse/#user-modes

### Topic
Channels also contain a [topic](https://modern.ircdocs.horse/#topic-message). The topic is a line shown to all users when they join the channel, and all users in the channel are notified when the topic of a channel is changed. Channel topics commonly state channel rules, links, quotes from channel members, a general description of the channel, or whatever the [channel operators](https://modern.ircdocs.horse/#channel-operators) want to share with the clients in their channel.

### Channel Operators
Channel operators (or “chanops”) on a given channel are considered to ‘run’ or ‘own’ that channel. In recognition of this status, channel operators are endowed with certain powers which let them moderate and keep control of their channel.
- Channel moderators are identified by the channel member prefix ('@' for standard channel operators, '%' for halfops) next to their nickname whenever it is associated with a channel (e.g. replies to the [NAMES](https://modern.ircdocs.horse/#names-message), [WHO](https://modern.ircdocs.horse/#who-message), and [WHOIS](https://modern.ircdocs.horse/#whois-message) commands). See https://modern.ircdocs.horse/#channel-membership-prefixes
The commands which may only be used by channel moderators include:
- [KICK](https://modern.ircdocs.horse/#kick-message): Eject a client from the channel
- [MODE](https://modern.ircdocs.horse/#mode-message): Change the channel’s modes
- [INVITE](https://modern.ircdocs.horse/#invite-message): Invite a client to an invite-only channel (mode +i)
- [TOPIC](https://modern.ircdocs.horse/#topic-message): Change the channel topic in a mode +t channel


-  It is also REQUIRED that servers keep a nickname
   history to ensure that wherever a <nick> parameter is given, the
   server check its history in case it has recently been changed.

## A VERIFIER
- Doit on s'occuper des prefixes ? https://modern.ircdocs.horse/#channel-membership-prefixes
- Doit-on inclure des modes dans les channels ?