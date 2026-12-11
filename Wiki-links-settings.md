You can configure the behavior of wiki links sent on messages (not slash commands!).

| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| `enable` | Boolean | `true` | Enables wiki links in general |
| `pageLinks` | Boolean | `true` | Enables regular page links |
| `templateLinks` | Boolean | `true` | Enables template links |
| `moduleLinks` | Boolean | `false` | Enables Lua module links |
| `enableInterwiki` | Boolean | `true` | Enables interwiki links |
| `showEmbed` | Boolean | `true` | Shows the embed of the link |
| `multipleLinks` | "list"<br>"separate-messages"<br>"first-one-only" | What links will recognize if multiple are detected
| `replyPing` | Boolean | `false` | Replies with ping on |

## Link kinds
On the `wiki` sources, you can optionally add a `type` to classify different kinds of links, and then enable or disable them (as a group) with the `pageLinks` (default kind of link if `type` is not defined), `templateLinks`, and `moduleLinks`.

## Multiple links on a message
Chatot has a mechanism where, if multiple links are recognized in a single message, it will (by default) concatenate them to a list with embeds off. This is so it does not flood the channel with many messages. This behavior can be turned off by setting `multipleLinks` to "separate-messages", or if you prefer, reply with only the very first recognized link with "first-one-only".

> [!WARNING]
> If `multipleLinks` is set to "separate-messages", **it is not recommended to set `replyPing` to `true`**, otherwise a message with many links will spam-ping.