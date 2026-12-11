Chatot is roughly based on the (now retired) WikiOperatingBuddy, which had a similar job. However, Chatot is decentralized, meaning you have to host it yourself for your wiki (unless you want to host for a lot of people and add wikis there, then it will work the same!).

The application is made with Node.js (min. version 26) and needs pnpm (min. version 12) as the package manager. There is also a Nix flake with these packages if you prefer that.

## Downloading and checking
Before everything, you obviously need a Discord application registered, which can be done on the [Discord Developer Portal](https://discord.com/developer). Most info below is also found there.

That done, clone the repository and install dependencies with pnpm (`pnpm i`), then create the following environment variables:
| Variable            | Description                       |
| ------------------- | --------------------------------- |
| `DISCORD_BOT_TOKEN` | The token of your Discord bot     |
| `DISCORD_APP_ID`    | The Application ID of the bot     |
| `IS_DEVELOPMENT`    | Whether it is in development mode |

> [!TIP]
> On development, you can add a `.env` file for ease-of-use, but on production use actual shell environment variables just for security's sake.

To run Chatot:
```sh
pnpm dev
```

This starts a process (with Nodemon) that hot reloads when any change happens.

## Putting it to work
Once it's all done, create a file named `chatot.config.json`. This will contain the bot behavior configuration.

> [!NOTE]
> The configuration lives, by default, on the root of the application, but you can add a custom path with the `CONFIG_PATH` environment variable if you prefer

### Adding a wiki
On `chatot.config.json`, create an object called `wiki` and add an array of objects. This array contains the wikis where Chatot will check to return pages and any other info.

Example:
```json
{
  "wiki": [
    {
      "name": "Bulbapedia",
      "url": "https://bulbapedia.bulbagarden.net",
      "type": "page",
    }
  ]
}
```

In simple terms, this will add [Bulbapedia](https://bulbapedia.bulbagarden.net) as a wiki where a page can be returned. Then on your server, send a message with, say, `[[Charmander]]` (assuming the Bulbapedia example above) and see Chatot reply with the appropriate page!