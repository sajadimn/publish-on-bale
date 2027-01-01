# Publish on Bale

A [Claude Code](https://claude.com/claude-code) skill that takes a finished Unity game to [Bale](https://bale.ai), with the [`noname-oneup`](https://github.com/sajadimn?tab=repositories&q=noname-oneup) packages.

Open the game's project and say "publish this game on Bale".

## Install

```
/plugin marketplace add sajadimn/publish-on-bale
/plugin install publish-on-bale@publish-on-bale
```

## What it does

1. Asks: test or release bot, with or without a server, prices.
2. Adds the packages and the game code Bale needs, as a pull request.
3. Makes the web build, plays it in Chrome and puts it online.
4. Creates the bot and sets its name, pictures, texts, category, buttons and direct link.
5. Creates the channel and the group, links them and adds the bot.
6. Opens the game inside Bale and checks it.
7. Prepares the payment server's settings and setup command, and checks a test purchase.
8. Moves everything from the test bot to the release bot.

One sheet per game holds every name, text, link, price and status. You approve it once before anything public is made.

## What stays with you

- Being signed in to Bale in Chrome, and approving the sheet.
- Merging the game's pull request.
- The server, the domain, and pasting the bot's tokens into the server's setup. The skill never types or repeats a token.
- The test purchase and a try on a real phone.

## Changing the skill

Every change goes through a pull request and bumps `version` in `.claude-plugin/plugin.json`: an installed plugin only updates when its version goes up.
