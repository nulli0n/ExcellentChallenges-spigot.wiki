The main plugin command name can be changed in the `config.yml`. By default it's `excellentchallenges` or `challenges`.

**[]** - Optional, **<>** - Required

* `/challenges [help]` - List of all plugin commands.
* `/challenges reload` - Reload the plugin.
* `/challenges open [type]` - Open Challenges GUI.
* `/challenges reset <player> [type]` - Reset current player's challenges to generate new ones.
* `/challenges rerolltokens` - Reroll Tokens Management.
    * `/challenges rerolltokens give <player> <type> <amount>` - Give specified amount of reroll tokens to a player.
    * `/challenges rerolltokens take <player> <type> <amount>` - Take specified amount of reroll tokens from a player.
    * `/challenges rerolltokens set <player> <type> <amount>` - Set specified amount of reroll tokens for a player.