# Configuration

`database.yml`
```yaml
#  __         ______     ______     ______
# /\ \       /\  ___\   /\  __ \   /\  ___\
# \ \ \____  \ \  __\   \ \  __ \  \ \  __\
#  \ \_____\  \ \_____\  \ \_\ \_\  \ \_\
#   \/_____/   \/_____/   \/_/\/_/   \/_/
#
# Author : Smudge

# Changing this value requires a proxy restart.
enabled: true

# The maximum amount of history a player can have.
player_history_limit: 20
```

The database is currently used to store:
- A player's `UUID` and `Name` when they join the server.
- A Player's connection history.