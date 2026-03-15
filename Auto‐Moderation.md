# Auto-Moderation

The Auto-Mod feature in HeroChat allows you to automatically filter, replace, or block messages that match certain patterns. This is useful for preventing spam, advertising, and the use of inappropriate language.

## How it Works

The Auto-Mod system listens for chat messages and checks them against a list of defined rules before they are sent to a channel. If a message matches a rule, the system can either replace the matched content or block the message entirely.

Players with the `herochat.bypass.automod` permission are exempt from all Auto-Mod rules.

## Configuration (`automod.json`)

The entire feature is configured in the `automod.json` file.

### Main Configuration

| Field                 | Type      | Default                                         | Description                                                                 |
| --------------------- | --------- | ----------------------------------------------- | --------------------------------------------------------------------------- |
| `Enabled`             | `Boolean` | `true`                                          | Enables or disables the entire Auto-Mod feature.                            |
| `DefaultBlockMessage` | `String`  | `&cYour message contains forbidden content.`    | The default message sent to a player when their message is blocked by a rule. |
| `Rules`               | `Array`   | (See default rules below)                       | A list of `AutoModRule` objects that define the filtering logic.            |

### Rule Configuration (`AutoModRule`)

Each rule object in the `Rules` array defines a specific pattern to look for and what action to take.

| Field          | Type           | Default   | Description                                                                                                                                                           |
| -------------- | -------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Patterns`     | `Array<String>`| `[]`      | A list of strings to match against. These can be simple text or regular expressions.                                                                                  |
| `IsRegex`      | `Boolean`      | `false`   | If `true`, the strings in `Patterns` will be treated as regular expressions.                                                                                          |
| `Replacement`  | `String`       | `null`    | If set, any text matching a pattern will be replaced with this string (e.g., `***`). If `null`, the message will be blocked instead of being replaced.                   |
| `BlockMessage` | `String`       | `null`    | A custom message to send to the player if this specific rule blocks their message. If not set, the `DefaultBlockMessage` is used. This field has no effect if `Replacement` is set. |

## Example Configuration

Here is the default `automod.json` configuration, which demonstrates how to block simple words, replace them, and use regex to block IP addresses and links.

```json
{
  "Enabled": true,
  "DefaultBlockMessage": "&cYour message contains forbidden content.",
  "Rules": [
    {
      // Example 1: Replace simple "bad words"
      "Patterns": [ "badword", "word" ],
      "IsRegex": false,
      "Replacement": "***"
    },
    {
      // Example 2: Block IP addresses using Regex
      "Patterns": [ "\\b(?:\\d{1,3}\\.){3}\\d{1,3}\\b" ],
      "IsRegex": true,
      "BlockMessage": "&cPlease do not share IP addresses!"
    },
    {
      // Example 3: Block URLs/links using Regex
      "Patterns": [ "\\b(https?://|www\\.)\\S+\\b" ],
      "IsRegex": true,
      "BlockMessage": "&cPlease do not advertise!"
    }
  ]
}
```

### Rule Logic Flow

For each message, the rules are processed in order:
1.  The message is checked against the `Patterns` of a rule.
2.  If a match is found:
    *   If `Replacement` is defined, the matched text is replaced, and the (now modified) message continues to be processed by the next rule.
    *   If `Replacement` is `null`, the message is **blocked**. The player receives the `BlockMessage` (or the `DefaultBlockMessage`), and no further rules are processed.
3.  If no match is found, the system moves to the next rule.
4.  If the message passes all rules, it is sent to the chat channel.
