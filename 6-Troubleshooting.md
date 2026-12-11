If an error happens on Chatot, it is always logged on the terminal (stdout), so you can keep track of what may be going wrong.

## Can't start the bot

Can have a multitude of reasons:

- Check your Node.js and pnpm versions
- Check if you have set the `DISCORD_BOT_TOKEN` correctly
- Check if your system is not blocking Nodemon from watching file changes
- Check if your firewall is not blocking Chatot from making web requests

## "An error happened. Please try again"

This likely comes from a slash command, maybe because:

- `/revid` is from a revision ID that does not exist
- `/search` was supplied with some value that could not handle
- The request failed altogether

## "Could not find any matching articles/templates/etc. on [wiki-name-here]"

Likely misconfigured source. Check if the `wiki.url`, `wiki.prefix` or `wiki.pattern` is set correctly.

### "Error 403"

HTTPS 403 Forbidden means that a source you have added is blocking Chatot from making requests.

On every request, Chatot does send a custom User-Agent (`ChatotBot/v[VERSION] (maintainer@email.com)`) for better identification, so it might be possible that a specific wiki requires a User-Agent to be set, or whitelist Chatot's UA.

Other reasons might be IP-related, but in this case you need the wiki to whitelist the IP where Chatot is being hosted on.
