## Default configuration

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

    # The name of the command.
    # Every command must have a name.
    name: "name"

    # Any command can have infinite aliases.
    # Aliases are alternative command names that will execute the same command.
    aliases: ["name2", "name3"]

    # The permission to execute the command.
    # If the permission is not set, it will default so anyone can execute the command.
    permission: "leaf.name"
```