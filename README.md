<img src="logo.svg" alt="CloneSite" height="44">

# CloneSite: MCP server and command line
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-josephbadigar-clonesite-mcp-74c71d6c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-josephbadigar-clonesite-mcp-74c71d6c)


Reverse engineer any website from Claude Code, Codex, Cursor or any other MCP app. Give your AI a link. CloneSite measures the page in a real browser and hands over a kit. Your AI builds it again as your own page, with your name, words, pictures and colors, and a judge in the kit compares it with the original, section by section. An exact copy or just an explanation works too: it asks before it starts.

- **Website:** https://clonesite.dev
- **Address:** `https://clonesite.dev/mcp` (streamable HTTP, sign-in with OAuth, no API key)
- **In the terminal:** `npx clonesite@latest` ([on npm](https://www.npmjs.com/package/clonesite)), with the same account and pages
- **Price:** free to try, 2 pages, no card needed. Then one of three [plans](https://clonesite.dev/pricing): Pro is 20 pages a month, Studio is 50, and Developer Lifetime is one payment, unlimited with your own Context.dev key.
- **Works best with:** the newest models at high effort. Tested with Opus 5.6 and Opus 5.5 in Claude Code, and GPT-6.3 Astra and GPT-6.2 Sol in Codex
- **Step by step, with films:** [how to add it](https://clonesite.dev/docs/connect)

This repository holds the instructions and the entry for the MCP registry. The server itself is hosted and its source isn't public. The command is one readable file in the npm package.

## Connect

**Claude Code**

```sh
claude mcp add --transport http clonesite https://clonesite.dev/mcp
```

Then type `/mcp`, choose clonesite and sign in.

**Codex**

```sh
codex mcp add clonesite --url https://clonesite.dev/mcp
```

In the ChatGPT desktop app, use **Codex** mode (switch at the top left). In ChatGPT mode, commands can't go online, so the page can't be measured or judged.

**Cursor**, in `.cursor/mcp.json`:

```json
{ "mcpServers": { "clonesite": { "url": "https://clonesite.dev/mcp" } } }
```

**Any other app:** add a remote MCP server or custom connector with the address above.

## In the terminal, without MCP

```sh
npx clonesite@latest stripe.com
```

It asks what you want, opens your browser for the sign-in, captures the page and puts the kit in a new folder. Then it gives you one sentence for your AI. It needs Node 18.17 or newer.

| Command | What it does |
| --- | --- |
| `npx clonesite@latest <address>` | Captures a page. Add `--rebuild`, `--exact` or `--explain` to answer the question in advance |
| `npx clonesite@latest kit` | Gets the newest kit again, at no charge |
| `npx clonesite@latest list` | Your pages left and your recent captures |
| `npx clonesite@latest pictures "ceramic vase"` | Finds free pictures for your version |
| `npx clonesite@latest help` | Everything else, also for scripts and AI agents |

## Say it

```
rebuild mysite.com as my own
clone mysite.com/pricing exactly, with plain HTML and CSS
reverse engineer mysite.com and explain how it's made, don't build it
make it yours: change the name to Northlight and nothing else
```

## MCP tools

| Tool | What it does |
| --- | --- |
| `rebuild_site` | Asks what you want: your own version, an exact copy or an explanation. Then captures one page, or up to 5 pages of a site. For Next.js with Tailwind, HTML with Tailwind, or plain HTML |
| `get_kit` | Waits for the capture and returns the kit |
| `read_kit` | Reads the kit file by file, for a rough version in apps whose commands have no internet access. Such a page can't be measured or judged |
| `make_it_yours` | Changes only what you name: brand name, logo, colors, words, fonts, pictures, links |
| `free_pictures` | Finds free pictures that match the ones on the page |
| `credits` | Your pages left and your recent sites |

## What's in a kit

- Pictures of every section, on a computer and on a phone
- All words, the images, the type, colors and spacing
- Every hover, menu and animation with its timing. For pages with GSAP, three.js or shaders: the scroll map, the scene and the shader code the browser received
- `clonesite.mjs`, a small Node script without packages. `look` measures the original in your own browser, `judge` compares your build with it, finds what's left of the original's brand, and says PASS, NOT YET, or UNVERIFIED with the reason

It sees what a browser sees. Server code, databases and pages behind a login aren't part of it.

## Whose page is it?

Make exact copies only of pages you own or have permission to copy. Text, pictures, logos and fonts belong to whoever made them. That's why a rebuild uses your own. [The longer answer, with sources](https://clonesite.dev/guides/is-it-legal-to-clone-a-website).

## Help

[Docs](https://clonesite.dev/docs) · [Examples](https://clonesite.dev/example) · [Guides](https://clonesite.dev/guides) · support@clonesite.dev
