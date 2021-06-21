#### Messages
This configuration file lets you configure the warning messages sent to the player when they fail certain checks. \
This is also where you set your locale name. \
This configuration file supports the following placeholders
| Placeholder | Example return value|
| --- | --- |
| `{PREFIX}` | `&8[&6SafeChat&8]` *The prefix set in [messages.properties](https://github.com/Jochyoua/SafeChatX/blob/master/safechat/src/main/resources/messages.properties)* |
| `{PLAYER}` | `Notch` *The user's player name*|
| `{TIME}` | `mariadb` *Time until the player can message again, only for chat-flood-warning* |

#### messages.yml ([example configuration](https://github.com/Jochyoua/SafeChatX/blob/master/safechat/src/main/resources/messages.toml))
| Path | Accepted values |
| --- | --- |
| locale | `en` |
| address-warning | `Array of strings to send to the player` |
| blacklisted-word-warning | `Array of strings to send to the player` |
| text-repetition-warning | `Array of strings to send to the player` |
| chat-flood-warning | `Array of strings to send to the player` |
| caps-warning | `Array of strings to send to the player` |