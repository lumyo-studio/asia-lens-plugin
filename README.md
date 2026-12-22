# Asia Lens

Asia-Pacific business, tech and markets news for AI assistants. Ask an ordinary question, such as "What is new with TSMC since last month?", and get dated facts with a link to each article and the original source of each figure.

## Skills

| Skill | Use it for |
|---|---|
| `asia-company-watch` | A company file, a comparison of 2 to 4 companies, a watchlist update since a date |
| `asia-news-brief` | A daily brief, a weekly recap, a search by topic or country |
| `asia-sector-figures` | Sourced figures and an overview of a sector |

## Install

- Skills only, in any compatible agent: `npx skills add lumyo-studio/asia-lens-plugin`
- Claude Code, skills and server: `/plugin marketplace add lumyo-studio/asia-lens-plugin`, then `/plugin install asia-lens@asia-lens`
- Claude and other MCP clients: add `https://asialens.io/mcp` as a remote (Streamable HTTP) server
- Gemini CLI: `gemini extensions install https://github.com/lumyo-studio/asia-lens-plugin`
- Antigravity: `agy plugin install https://github.com/lumyo-studio/asia-lens-plugin`

## Try it

- What happened in Asian tech this week?
- Compare BYD and Toyota in the news over the last 30 days.
- Give me sourced figures on Korean memory chips.
- What changed on Samsung, SK Hynix and the yen since 1 December?

## Good to know

- 11 read-only tools, no account, no key.
- Articles are written in French; the assistant answers in your language.
- The archive covers about three months. About 50 large Asian companies have a file.
- The search terms the assistant sends go to asialens.io, with no account or identity. A search that finds nothing is noted for up to 12 months, without IP address. [Privacy policy](https://asialens.io/politique-de-confidentialite).
- No live prices and no investment advice.

Documentation: https://asialens.io/connecter-claude/. Publisher: Lumyo Studio, https://asialens.io.
