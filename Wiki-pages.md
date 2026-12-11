Wiki pages are handled by the `wiki` object on the root of `chatot.config.json`. It is an array of objects, and as discussed in the previous page, it allows you to add the source wikis where Chatot will read and reply.

## Schema
| Key | Type | Value |
|---|---|---|
| <code>name</code> | String (optional) | Name of the wiki for this source. |
| <code>url</code> | String (URL) | URL of the wiki to source from. |
| <code>prefix</code> | String or Array of Strings (optional) | Prefix to be added to disambiguate different sources. |
| <code>pattern</code> | String (RegEx, optional) | Regular Expression pattern for recognizing links.<br>Ignores <code>prefix</code> if set. |
| <code>name</code> | String (optional) | Name of the wiki for this source |
| <code>titlePrefix</code> | String (optional) | Namespace prepended to the title |
| <code>onlyNamespaces</code> | Array of Strings (optional) | Prevent this source from fetching links from the supplied namespaces. |
| <code>type</code> | "page"<br>"file"<br>"template"<br>"module" (optional) | Optional but can allow Chatot to send specific debugging or error messages according to different kinds of types (default is <code>"page"</code>). |
| <code>interwiki</code> | Boolean (optional) | Whether the link is from an external wiki (a interwiki, as we call it). This is so if <code>wikiLinks.enableInterwiki</code> is set to <code>false</code> it will ignore these. |


## Adding a source
```json
{
  "wiki": [
    {
      "name": "Nookipedia",
      "url": "https://nookipedia.com",
    }
  ]
}
```

## Adding multiple sources
```json
{
  "wiki": [
    {
      "name": "Nookipedia",
      "url": "https://nookipedia.com",
    },
    {
      "name": "MarioWiki",
      "url": "https://mariowiki.com",
      "prefix": "mario"
    },
  ]
}
```

If multiple wikis exist, only one can have `prefix` omitted, otherwise Chatot would not be able to disambiguate which page your link comes from.

### Multiple prefixes
`prefix` can be either a single string or an array of strings if you want multiple prefixes for the same source:

```json
{
  "wiki": [
    {
      "name": "Wikipedia",
      "url": "https://en.wikipedia.org",
      "prefix": ["wiki", "w", "wikipedia", "wp"]
    }
  ]
}
```

It will recognize `[[w:Jupiter]]`, `[[wiki:Jupiter]]`, and etc. the same.

## Different kinds of links (patterns)
You can specify a pattern (through regular expressions) in case you do not want to use MediaWiki's square-brackets for linking. For example, if you want the curly-braces syntax to link automatically to templates:

```json
{
  "wiki": [
    {
      "name": "MiiWiki",
      "url": "https://miiwiki.org",
      "pattern": "\\{\\{(.*?)\\}\\}",
      "titlePrefix": "Template:"
    }
  ]
}
```

`titleTemplate` is then added to prefix the namespace "Template:". 

> ![WARNING]
> Be aware that if `pattern` is defined, `prefix` will be ignored altogether.

You could, for instance, keep the same syntax for something, like a Lua module, by adding an inclusion/negation expression on the pattern itself:

```json
{
  "wiki": [
    {
      "name": "MiiWiki",
      "url": "https://miiwiki.org",
      "pattern": "\\{\\{(?![Mm]odule:)(.*?)\\}\\}",
      "titlePrefix": "Template:"
    },
    {
      "name": "MiiWiki",
      "url": "https://miiwiki.org",
      "pattern": "\\{\\{(?:[Mm]odule:)(.*?)\\}\\}",
      "titlePrefix": "Module:"
    },
  ]
}
```

In this example, `[[Infobox]]` will be recognized as a link to the "Infobox" template, while `{{module:calendar}} will be a link to the Module "Calendar".

## Marking a link as interwiki
You can explicitly state that a link is not from your wiki (or your managed wikis) by setting `interwiki` to `true`.

```json
{
  "wiki": [
    {
      "name": "Wikipedia",
      "url": "https://en.wikipedia.org",
      "prefix": ["w", "wikipedia", "wp"],
      "interwiki": true
    }
  ]
}
```

This way, if `wikiLinks.enableInterwiki` is set to `false`, it will automatically know to ignore such links.