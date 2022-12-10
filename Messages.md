# Configuration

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

  incorrect_arguments: "{error_colour}Incorrect arguments. %command%"
  database_disabled: "{error_colour}Database disabled."
  database_empty: "{error_colour}There are no records in the database."
```

# Placeholders

These placeholders can be used in any message.

| placeholder | description |
|-|-|
| `<player>` | Returns the players name. |
| `<server>` | Returns the name of the server. |
| `<vanished>` | Returns true if the player is in vanish. |
| `<version>` | Returns the version of the plugin |

# Conditional placeholders

Create your own custom placeholders that can change depending on conditions.

> Format : `[Condition]:[value]`

## Match condition

`MATCH:[value]`

```yml
condition: "MATCH:<server>"
  options:
    Default: "&f&l<server>"
    TestingServer: '&e&lTest Server'
```

A match condition can be used to match options to a value. 

> The value will be parsed and try to match to one of the options, if it doesn't match any it will use the `Default` value.

## Permission condition

`PERMISSION:[permission]`

```yml
condition: "PERMISSION:leaf.rank.?"
  options:
    Default: "&f"
    admin: "&a"
```

A permission condition can be used to match a permission to a value.

> The value will be parsed by replacing the `?` with the option and checking if the player has the permission.
> The plugin will check this in the options order.

If the player has `leaf.rank.admin` it will return `&a`