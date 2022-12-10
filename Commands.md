# Configuration

`commands.yml`
```yaml
#  __         ______     ______     ______
# /\ \       /\  ___\   /\  __ \   /\  ___\
# \ \ \____  \ \  __\   \ \  __ \  \ \  __\
#  \ \_____\  \ \_____\  \ \_\ \_\  \ \_\
#   \/_____/   \/_____/   \/_/\/_/   \/_/
#
# Author : Smudge

# The permission used to check if a player is able to vanish.
vanish_permission: "leaf.vanishable"

commands:

  alert:
    type: "alert"
    enabled: true
    name: "alert"
    permission: "leaf.alert"
    # %message% : The alert message.
    message: "&8&l[&f&lAlert&8&l]&r &a%message%"

  alertraw:
    type: "alertraw"
    enabled: true
    name: "alertraw"
    permission: "leaf.alertraw"

  staffchat:
    type: "chat"
    enabled: true
    name: "staffchat"
    aliases: [ "sc" ]
    permission: "leaf.staffchat"
    # Should the messages be logged in console?
    log: true
    # %message% : The players message.
    format: "{server_formatted}&r {rank_colour}<player>&r &7: {vanish_colour}%message%"

  find:
    type: "find"
    enabled: true
    name: "find"
    permission: "leaf.find"
    not_found: "{error_colour}Player could not be found."
    # Placeholders will parse in terms of the player.
    found: "{message} Player was found on {server_formatted}"

  info:
    # I'd love if you kept this command on your server <3
    # Shows information about this plugin.
    type: "info"
    enabled: true
    name: "leaf"
    message:
      - "&8&m&l-------&r &a&lLeaf &8&m&l-------"
      - "&7"
      - "&7Velocity Proxy Plugin"
      - "&7Version &f<version>"
      - "&7Author &fSmudge"
      - "&7"
      - "&8&m&l--------------------"

  stafflist:
    type: "list"
    enable: true
    name: "stafflist"
    permission: "leaf.stafflist"
    header: "&8&m&l-----&r &a&lStaff List &8&m&l-----"
    footer: "&8&m&l--------------------"
    list:
      admin:
        permission: "leaf.rank.admin"
        header: '&7[&f%amount%&7] &c&lAdmins'
        # Placeholders will parse in terms of the player.
        section: '&7- &f<player> {server_formatted}'

  reload:
    type: "reload"
    enabled: true
    name: "leafreload"
    permission: "leaf.reload"
    message: "{message} Reloaded all configs! <3"

  report:
    type: "report"
    enable: true
    name: "report"
    permission: "leaf.report.use"
    see_report: "leaf.report.see"
    # %message% : The players message.
    message: "&f<player> {server_formatted} &chas reported &7: &f%message%"

  send:
    type: "send"
    enable: true
    name: "send"
    permission: "leaf.send"
    # %from% : From command argument.
    # %to% : To command argument.
    # %amount% : Amount of players successfully sent.
    message: "{message} Sending %from% to %to% &7[&f%amount% &7players]"
    server_not_found: "{error_colour}Server not found."
    server_offline: "{error_colour}Server requested is offline."

  servers:
    type: "servers"
    enable: true
    name: "servers"
    permission: "leaf.servers"
    order:
      - name_of_a_server
      - testing1
      - testing2
    header: '&8&m&l------&r &a&lServers &8&m&l------'
    # Placeholders registered in context of the server.
    server: '{server_formatted} &f%online% &7Online Players'
    footer: '&8&m&l---------------------'

  message:
    type: "message"
    enable: true
    name: "globalmessage"
    aliases: ["gmsg"]
    not_found: "{error_colour}Player is not online."
    message_self: "{error_colour}You cannot message yourself."
    # Placeholders will parse in terms of the other player.
    to: "&f✉ &7&ome -> &f&o<player> &7&o: &f&o%message%"
    from: "&f✉ &f&o<player> -> &7&ome &7&o: &f&o%message%"

  reply:
    type: "reply"
    enable: true
    name: "globalreply"
    aliases: [ "gr" ]
    not_found: "{error_colour}You have no conversation to reply to."
    # Placeholders will parse in terms of the other player.
    to: "&f✉ &7&ome -> &f&o<player> &7&o<server> &7&o: &f&o%message%"
    from: "&f✉ &f&o<player> &7&o<server> -> &7&ome &7&o: &f&o%message%"

  history:
    type: "history"
    enable: true
    name: "history"
    not_found: "{error_colour}Player could not be found."
    # Amount of sections on a page.
    page_size: 5
    # %page% : The number of the page the player is currently viewing.
    # %page_amount% : The amount of pages they can see.
    header: '&8&m&l------&r &a&l<player>''s History &7[&f%page%&7/&f%page_amount%&7] &8&m&l------'
    # %event% : The history event.
    # %server% : The server involved in the history.
    # %date% : The date and time it occurred.
    section: '&7- %event%&r %server%&r &7%date%'
    # %page% : The number of the page the player is currently viewing.
    # %page_amount% : The amount of pages they can see.Trfor (int i = 0; i< n;i++){
    footer: '&8&m&l---------------------'
```

# Command format

`Example :`
```yml
# Command identifier
# You can remove any command from the configuration to disable it.
command:

    # Every command must have a command type.
    # The command type determines how the command will work and is listed below.
    type: "info"
    
    # Every command can be enabled or disabled
    # If enabled is not set, it will default to true.
    enabled: true

    # Every command must have a name.
    # /[name]
    name: "name"

    # Every command can have unlimited aliases.
    # Aliases are alternative command names that will execute the same command.
    aliases: ["name2", "name3"]

    # Every command can have permission to execute the command.
    # If the permission is not set, it will default so anyone can execute the command.
    permission: "leaf.name"
```

# Command Types

Every command must have a command type: it tells the plugin how the command should work.

## Alert

`Example`
```yaml
alert:
  type: "alert"
  enabled: true
  name: "alert"
  permission: "leaf.alert"

  # %message% returns the command argument
  message: "&8&l[&f&lAlert&8&l]&r &a%message%"
```

> Requires arguments `[message]`

The alert command type sends a message to all players.

## Alert Raw

`Example`
```yaml
alertraw:
  type: "alertraw"
  enabled: true
  name: "alertraw"
  permission: "leaf.alertraw"
```

> Requires arguments `[JSON]`

The alert raw command type sends a JSON message to all players.

## Chat

`Example`
```yaml
staffchat:
  type: "chat"
  enabled: true
  name: "staffchat"
  aliases: [ "sc" ]
  permission: "leaf.staffchat"

  # %player% : The players name.
  # %message% : The message the player has sent.
  format: "{server_formatted} {rank_colour}%player% &7: {vanish_colour}%message%"
```

> Requires arguments `[message]`

The chat command is used to send a message to other players with the same permission.

## Find

`Example`
```yaml
find:
  type: "find"
  enabled: true
  name: "find"
  permission: "leaf.find"

  not_found: "{error_colour}Player could not be found."

  # Placeholders will parse in terms of the player to find.
  found: "{message} Player was found on {server_formatted}"
```

> Requires arguments `[player]`

Used to get information about an online player.

## History

`Example`
```yaml
history:
  type: "history"
  enable: true
  name: "history"
  not_found: "{error_colour}Player could not be found."
  # Amount of sections on a page.
  page_size: 5
  # %page% : The number of the page the player is currently viewing.
  # %page_amount% : The amount of pages they can see.
  header: '&8&m&l------&r &a&l<player>''s History &7[&f%page%&7/&f%page_amount%&7] &8&m&l------'
  # %event% : The history event.
  # %server% : The server involved in the history.
  # %date% : The date and time it occurred.
  section: '&7- %event%&r %server%&r &7%date%'
  # %page% : The number of the page the player is currently viewing.
  # %page_amount% : The amount of pages they can see.Trfor (int i = 0; i< n;i++){
  footer: '&8&m&l---------------------'
```

> Requires arguments `[player]`

Used to get a player's connection history. This command only works when the database is enabled.

## Info

`Example`
```yaml
info:
  type: "info"
  enabled: true
  name: "leaf"

  message:
    - "&8&m&l------&r &a&lLeaf &8&m&l------"
    - "&7"
    - "&7Velocity Proxy Plugin"
    - "&7Version &f<version>"
    - "&7Author &fSmudge"
    - "&7"
    - "&8&m&l-----------------"
```

Used to send information to the command sender.

## List

`Example`
```yaml
list:
  type: "list"
  enable: true
  name: "staff"
  permission: "staff"

  header: "&8&m&l-----&r &a&lStaff List &8&m&l-----'"
  footer: "&8&m&l---------------------"

  list:

    # The order of the list
    admin:
      permission: "leaf.rank.admin"
      header: '&7[&f%amount%&7] &c&lAdmins'

      # Placeholders will parse in terms of the player.
      section: '&7- &f%player% {server}'
```

Used to get a list of players.

- Vanished players will only show if there is a player that is not able to vanish on the server and they have the same permission as the vanished player.
- Console will show all players.

## Message

`Example`
```yaml
message:
  type: "message"
  enable: true
  name: "globalmessage"
  aliases: ["gmsg"]
  not_found: "{error_colour}Player is not online."
  message_self: "{error_colour}You cannot message yourself."
  # Placeholders will parse in terms of the other player.
  to: "&f✉ &7&ome -> &f&o<player> &7&o: &f&o%message%"
  from: "&f✉ &f&o<player> -> &7&ome &7&o: &f&o%message%"
```

> Requires arguments `[player] [message]`

Used to send a message to a player.

## Reload

`Example`
```yaml
reload:
  type: "reload"
  enabled: true
  name: "leafreload"
  permission: "leaf.reload"

  message: "{message} Reloaded all configs! <3"
```

Used to reload the plugin.

## Reply

`Example`
```yaml
reply:
  type: "reply"
  enable: true
  name: "globalreply"
  aliases: [ "gr" ]
  not_found: "{error_colour}You have no conversation to reply to."
  # Placeholders will parse in terms of the other player.
  to: "&f✉ &7&ome -> &f&o<player> &7&o<server> &7&o: &f&o%message%"
  from: "&f✉ &f&o<player> &7&o<server> -> &7&ome &7&o: &f&o%message%"
```

> Requires arguments `[message]`

Used to reply to a message.

## Report

`Example`
```yaml
report:
  type: "report"
  enable: true
  name: "report"
  permission: "leaf.report.use"
  see_report: "leaf.report.see"
  message: "&f%player% {server_formatted} &chas reported &7: &f%message%"
```

> Requires arguments `[message]`

Used to send a message to certain players.

## Send

`Example`
```yaml
send:
  type: "send"
  enable: true
  name: "send"
  permission: "leaf.send"
  message: "{message} Sending %from% to %to%"
```

> Requires arguments `[from] [to]`

Used to send specific players to a server.

## Servers

`Example`
```yaml
servers:
  type: "servers"
  enable: true
  name: "servers"
  permission: "leaf.servers"

  order:
    - name_of_a_server
    - testing1
    - testing2

  header: '&8&m&l------&r &a&lServers &8&m&l------'
  # Placeholders registered in context of the server.
  server: '{server_formatted} &f%online% &7Online Players'
  footer: '&8&m&l---------------------'
```

Used to get a list of servers.