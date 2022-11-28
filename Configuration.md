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

  reload:
    enabled: true
    name: "leafreload"
    permission: "leaf.reload"

    message: "{message} Reloaded all configs! <3"
```

## Standard commands

`Example :`
```yml
# Command identifier
command:
    
    # Every command can be enabled or disabled
    # If enabled is not set, it will default to true.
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
  error: "&7&l>&7"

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
      Default: "<server>"
      TestingServer: '&a&lTest Server'

  rank:
    condition: "PERMISSION:leaf.rank.?"
    options:
      Default: "&f"
      admin: "&a"
```

## Conditional placeholders

Create your own custom placeholders that can be different 

### MATCH

