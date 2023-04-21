Doc
- la meilleure doc est ici : https://modern.ircdocs.horse/#message-parsing-and-assembly
- http://chi.cs.uchicago.edu/chirc/irc.html#message-format
- https://datatracker.ietf.org/doc/html/rfc2812#section-2.3

Un message comporte jusqu'a 3 parties. The prefix, command, and all parameters are separated
   by one ASCII space character (0x20) each
- the prefix (OPTIONAL)
- the command
- the command parameters (max 15 params)

https://datatracker.ietf.org/doc/html/rfc2812#section-2.3.1

   The protocol messages must be extracted from the contiguous stream of
   octets.  The current solution is to designate two characters, CR and
   LF, as message separators.  Empty messages are silently ignored,
   which permits use of the sequence CR-LF between messages without
   extra problems.

   The extracted message is parsed into the components <prefix>,
   <command> and list of parameters (<params>).

    The Augmented BNF representation for this is:

    message    =  [ ":" prefix SPACE ] command [ params ] crlf
    prefix     =  servername / ( nickname [ [ "!" user ] "@" host ] )
    command    =  1*letter / 3digit
    params     =  *14( SPACE middle ) [ SPACE ":" trailing ]
               =/ 14( SPACE middle ) [ SPACE [ ":" ] trailing ]

    nospcrlfcl =  %x01-09 / %x0B-0C / %x0E-1F / %x21-39 / %x3B-FF
                    ; any octet except NUL, CR, LF, " " and ":"
    middle     =  nospcrlfcl *( ":" / nospcrlfcl )
    trailing   =  *( ":" / " " / nospcrlfcl )

    SPACE      =  %x20        ; space character
    crlf       =  %x0D %x0A   ; "carriage return" "linefeed"

## Prefix
- The presence of a prefix is indicated with a single leading ASCII colon character (':', 0x3b), which MUST be the first character of the    message itself. There MUST be NO gap (whitespace) between the colon and the prefix. 
- The prefix is used by servers to indicate the true origin of the message.  If the prefix is missing from the message, it is assumed to have originated from the connection from which it was received from.  **Clients SHOULD NOT use a prefix when sending a message; if they use one, the only valid prefix is the registered nickname associated with the client.

## Command
The command MUST either be a valid IRC command or a 3 digit number represented in ASCII text.

## Taille et fin de message
- Fin : IRC messages are always lines of characters terminated with a CR-LF (Carriage Return - Line Feed) pair `/r/n`
- Taille : messages SHALL NOT exceed 512 characters including the trailing CR-LF. Thus, there are 510 characters maximum allowed for the command and its parameters. There is no provision for continuation of message lines.  See [section 6](https://datatracker.ietf.org/doc/html/rfc2812#section-6) for more details about current implementations.
- any message with more than 510 characters (not counting the delimiter) will be truncated, with the last two characters replaced with `\r\n`
## caracteres interdits

The NUL (%x00) character is not special in message framing, and
         basically could end up inside a parameter, but it would cause
         extra complexities in normal C string handling. Therefore, NUL
         is not allowed within messages.

## Registration et connexion au serveur

 The commands described here are used to register a connection with an
   IRC server as a user as well as to correctly disconnect.

   If implemented, a "PASS" command MUST precede the latter of the NICK/USER
   combination (for a user connection) or the SERVICE command (for a
   service connection). The RECOMMENDED order for a client to register
   is as follows:

                           1. Pass message
           2. Nick message                 2. Service message
           3. User message

   Upon success, the client will receive an RPL_WELCOME (for users) or
   RPL_YOURESERVICE (for services) message indicating that the
   connection is now registered and known the to the entire IRC network.
   The reply message MUST contain the full client identifier upon which
   it was registered.


## Replies
https://datatracker.ietf.org/doc/html/rfc2812#section-5


Most of the messages sent to the server generate a reply of some
   sort.  The most common reply is the numeric reply, used for both
   errors and normal replies.  The numeric reply MUST be sent as one
   message consisting of the sender prefix, the three-digit numeric, and
   the target of the reply.  A numeric reply is not allowed to originate
   from a client. a numeric reply is just like a 
   normal message, except that the keyword is made up of 3 numeric
   digits rather than a string of letters.



## Message Format
https://modern.ircdocs.horse/#message-format


An IRC message is a single line, delimited by a pair of CR ('\r', 0x0D) and LF ('\n', 0x0A) characters.

    When reading messages from a stream, read the incoming data into a buffer. Only parse and process a message once you encounter the \r\n at the end of it. If you encounter an empty message, silently ignore it.
    When sending messages, ensure that a pair of \r\n characters follows every single message your software sends out.

Messages have this format, as rough ABNF:

  message         ::= ['@' <tags> SPACE] [':' <source> SPACE] <command> <parameters> <crlf>
  SPACE           ::=  %x20 *( %x20 )   ; space character(s)
  crlf            ::=  %x0D %x0A        ; "carriage return" "linefeed"

The specific parts of an IRC message are:

    tags: Optional metadata on a message, starting with ('@', 0x40).
    source: Optional note of where the message came from, starting with (':', 0x3A).
    command: The specific command this message represents.
    parameters: If it exists, data relevant to this specific command.

These message parts, and parameters themselves, are separated by one or more ASCII SPACE characters (' ', 0x20).

Most IRC servers limit messages to 512 bytes in length, including the trailing CR-LF characters. Implementations which include [message tags](https://ircv3.net/specs/extensions/message-tags.html) need to allow additional bytes for the tags section of a message; clients must allow 8191 additional bytes and servers must allow 4096 additional bytes.

## Numeric replies
Most messages sent from a client to a server generates a reply of some sort. The most common form of reply is the numeric reply, used for both errors and normal replies. Distinct from a normal message, a numeric reply MUST contain a <source> and use a three-digit numeric as the command. A numeric reply SHOULD contain the target of the reply as the first parameter of the message. A numeric reply is not allowed to originate from a client.

In all other respects, a numeric reply is just like a normal message.