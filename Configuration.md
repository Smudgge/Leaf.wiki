# Commands

`commands.yml`
```yaml
#  __         ______     ______     ______
# /\ \       /\  ___\   /\  __ \   /\  ___\
# \ \ \____  \ \  __\   \ \  __ \  \ \  __\
#  \ \_____\  \ \_____\  \ \_\ \_\  \ \_\
#   \/_____/   \/_____/   \/_/\/_/   \/_/
#
# Author : Smudge

# Standard commands
commands:

  # I'd love if you kept this command on your server <3
  # Shows information about this plugin.
  info:
    enabled: true
    name: "leaf"

  reload:
    enabled: true
    name: "leafreload"
    permission: "leaf.reload"

    message: "{message} Reloaded all configs! <3"

  alert:
    enabled: true
    name: "alert"
    permission: "leaf.alert"

    # %message% returns the command argument
    message: "&8&l[&f&lAlert&8&l]&r &a%message%"

  find:
    enabled: true
    name: "find"
    permission: "leaf.find"

    not_found: "{error_colour}Player could not be found."

    # Placeholders will parse in terms of the player to find.
    found: "{message} Player was found on {server_formatted}"

chats:

  staff:
    enabled: true
    name: "staffchat"
    aliases: ["sc"]
    permission: "leaf.staffchat"

    # %player% : The players name.
    # %message% : The message the player has sent.
    format: '{server_formatted} {rank_colour}%player% &7: {vanish_colour}%message%'
```

## Standard commands

`Example :`
```yml
# Command identifier
# You can remove any command from the configuration to disable it.
command:
    
    # Every command can be enabled or disabled
    # If enabled is not set, it will default too false.
    enabled: true

    # Every command must have a name.
    name: "name"

    # Every command can have unlimited aliases.
    # Aliases are alternative command names that will execute the same command.
    aliases: ["name2", "name3"]

    # Every command can have permission to execute the command.
    # If the permission is not set, it will default so anyone can execute the command.
    permission: "leaf.name"
```

# Messages

`messages.yml`
```yaml
#  __         ______     ______     ______
# /\ \       /\  ___\   /\  __ \   /\  ___\
# \ \ \____  \ \  __\   \ \  __ \  \ \  __\
#  \ \_____\  \ \_____\  \ \_\ \_\  \ \_\
#   \/_____/   \/_____/   \/_/\/_/   \/_/
#
# Author : Smudge

# Custom placeholders can be used in any message using curly brackets.
# You can add as many custom placeholders as you like.
#
# Example custom placeholders :
# {message} {error} {vanish_colour} {server} {rank}
placeholders:

  # Simple placeholder.
  message: "&8&l[&f&lServer&8&l]&a"
  error_colour: "&7"

  # Conditional placeholder.
  # Conditions are listed in the wiki.
  vanish_colour:
    condition: "MATCH:<vanished>"
    options:
      true: "&#c0fce6"
      false: "&#ffffee"

  server_formatted:
    condition: "MATCH:<server>"
    options:
      Default: "&f&l<server>"
      TestingServer: '&e&lTest Server'

  rank_colour:
    condition: "PERMISSION:leaf.rank.?"
    options:
      Default: "&f"
      admin: "&a"

messages:

  invalid_arguments: "{error_colour}Incorrect arguments. %command%"
```

## Conditional placeholders

Create your own custom placeholders that can change depending on conditions.

> Format : `[Condition]:[value]`

### Match condition

A match condition can be used to match options to a value. 

> The value will be parsed and try to match to one of the options, if it doesn't match any it will use the `Default` value.

`MATCH:[value]`

```yml
condition: "MATCH:<server>"
  options:
    Default: "&f&l<server>"
    TestingServer: '&e&lTest Server'
```

### Permission condition

A permission condition can be used to match a permission to a value.

> The value will be parsed by replacing the `?` with the option and checking if the player has the permission.
> The plugin will check this in the options order.

`PERMISSION:[permission]`

```yml
condition: "PERMISSION:leaf.rank.?"
    options:
      Default: "&f"
      admin: "&a"
```

If the player has `leaf.rank.admin` it will return `&a`