Welcome to the HeroChat wiki!

* [Chat Commands](Commands)
* [Permissions](Permissions)
* [Auto-Moderation](Auto‐Moderation)
* [Main Configuration (config.yml)](Main-Configuration-(%60config.yml%60))
* [Channel Configuration](Channel-Configuration)
* [Private Channel Configuration](Private-Channel-Configuration)

### Available placeholders

If you are using PlaceholderAPI in your server you can use all of [its placeholders](https://wiki.placeholderapi.com/users/placeholder-list/hytale/),
but using the format `{placeholder}`.

Default placeholders available:

- `{message}` - The message to be sent by the player
- `{player_username}` - The player username
- `{player_nickname}` - The player nickname if set, or else defaults to the player username

### Formatting placeholders

- `{#ffffff}` - Hex color
- `{#ffffff-#aaffaa}` - Gradient text color
- `{rainbow}` - Raibow text color
- `{bold}`
- `{italic}`
- `{monospaced}`

### Plugin Compatibility

#### LuckPerms

To use this plugin with LuckPerms you must disable chat formatting on the LuckPerms config:

```yaml
chat-formatter:
  enabled: false  # <== Change this to false
  message-format: "<prefix><username><suffix>: <message>"
```
