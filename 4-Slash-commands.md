In addition to traditional wiki links on messages, Chatot also offers slash commands to do the same tasks, as well as a few more:

| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| `enable` | Boolean | `true` | Enables slash commands in general |
| `pageLinks` | Boolean | `true` | Enables regular page commands |
| `templateLinks` | Boolean | `true` | Enables template commands |
| `moduleLinks` | Boolean | `false` | Enables Lua module commands |
| `enableSpecialPageLinks` | Boolean | `false` | Enables commands to link to special pages |
| `revid` | Boolean | `true` | Enables the revision snippets |

## Available commands
- `/search`: returns a list of pages based on the searched term
- `/revid`: snippet of a revision based on its ID
- `/diff`: WIP
- `/ping`: checks latency (useful only for development)

## Link kinds
On the `wiki` sources, you can optionally add a `type` to classify different kinds of links, and then enable or disable them (as a group) with the `pageLinks` (default kind of link if `type` is not defined), `templateLinks`, and `moduleLinks`.
