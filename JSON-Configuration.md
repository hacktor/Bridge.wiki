# Signal IRC Telegram gateway wiki

## configuration options
### common

       => notify
Script to call when errors occur; can be any executable script
### signal

       => phone
Phone number of the signal bot as registered by signal-cli

       => gid
Group id of the signal group; add the phone number to the group and look add the output of signalpoller
script to find the groupId.

{"envelope":{"source":"+316xxxxxxxx","sourceDevice":1,"relay":null,"timestamp":1574322846934,"isReceipt":false,"dataMessage":
{"timestamp":1574322846934,"message":"good morning","expiresInSeconds":0,"attachments":[],"groupInfo":
{"groupId":"XXXXXXXXXXXXXXXX==","members":null,"name":null,"type":"DELIVER"}},"syncMessage":null,"callMessage
":null}}

       => cli
Full path to the signal-cli program

       => infile
Full path to the signal-cli program, installed from [AsamK's repository](https://github.com/AsamK/signal-cli)

       => db
Full path to the sqlite database containing phone -> nickname mappings of signal users

       => debug
Full path to the debug logfile

       => anon
String used to anonymize telephone numbers of signal users. Replaces all but the last 4 numbers of the telephone number when relaying messages

       => attachments
Directory where attachments are downloaded by the signal-cli program. By default this is the directory
~/.local/share/signal-cli/attachments in the user's home directory, but it should be served by a webserver

       => url
The url from which the attachments can be downloaded

### telegram
```
       => token
       => chat_id
       => forward
       => debug
       => attachments
       => url
```
### irc
```
       => node
       => channel
       => nick
       => password
       => ident
       => ircname
       => port
       => UseSSL
       => maxmsg
       => infile
       => debug
```
### twitter
```
       => consumer_key
       => consumer_secret
       => token
       => token_secret
       => screen_names
       => tick
```