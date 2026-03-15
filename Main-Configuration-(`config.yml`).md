# Main Configuration (`config.yml`)

This document outlines the main configuration options for the HeroChat plugin, typically found in `config.yml`.

## Configuration Fields

### `defaultChat`
*   **Type:** `String`
*   **Default:** `"global"`
*   **Description:** The ID of the default channel that players will join when they first log in. This should correspond to the filename of a channel configuration (e.g., `global.json`).

### `nicknameMaxLength`
*   **Type:** `Int`
*   **Default:** `16`
*   **Description:** The maximum number of characters allowed in a player's nickname, after stripping any color or formatting codes.

### `Components`
*   **Type:** `Map<String, Object>`
*   **Default:** `{"prefix": {"Default": "{#555555}[{#55FFFF-#FF55FF}HeroChat{#555555}] "}}`
*   **Description:** Defines global components that can be used in message formats across the entire plugin (e.g., in `messages.yml`). This is commonly used to define a global plugin prefix. Each key is the component name (e.g., `{prefix}`), and the value is a component configuration object.

## Example Configuration

```json
{
  // The default channel players join on login.
  // This must match a channel file name (e.g., global.json).
  "DefaultChat": "global",
  
  // The maximum length for a player's nickname (excluding color codes).
  "NicknameMaxLength": 16,
  
  // Global components, like a prefix for plugin messages.
  "Components": {
    "prefix": {
      "Text": "{#555555}[{#55FFFF-#FF55FF}HeroChat{#555555}] "
    }
  }
}
```