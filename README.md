# Wall to Dalal

A Claude plugin that writes a short morning world market brief for a reader in India. It covers the USA ("Wall Street") and India ("Dalal Street") most, with one line each for Japan, Hong Kong, the UK and Germany. It is meant to run on weekdays at 8:30 am IST.

## What it does

The plugin has one skill, `morning-brief`. It uses Claude's web search and web fetch to:

- report the last US close for the S&P 500, Nasdaq Composite and Dow Jones, and the last Indian close for the Nifty 50 and Sensex, checked on NSE and BSE
- add one line each for the Nikkei 225, Hang Seng, FTSE 100 and DAX, plus GIFT Nifty, USD/INR, Brent crude and gold
- give every number its % change, its date, and whether it is a close or live
- check every number against a second, independent source, and write "not verified" when the check fails, never a guess
- pick 3 US headlines, 3 Indian headlines (checking Moneycontrol first) and 1 or 2 global ones, summarised in its own words, with links
- explain how the overnight US session can matter for India, without predicting, and list what to watch today
- say which markets are shut and why
- use plain language and explain jargon, in under 300 words

The brief reports facts only. It gives no advice to buy, sell or hold.

The plugin has no server, connector, scraper or code. It is one instruction file (`skills/morning-brief/SKILL.md`). It sends nothing anywhere: it only reads public web pages through Claude's own web tools.

## Install

**On claude.ai or Claude Duet**

1. Go to [claude.ai/customize](https://claude.ai/customize) and open **Plugins**.
2. Select **Add**, then **Add marketplace**, then **Add from a repository**.
3. Enter `RRonium/market-update-claude-duet-connector`.
4. Add **Wall to Dalal** from the marketplace.

**In Claude Code**

```
/plugin marketplace add RRonium/market-update-claude-duet-connector
/plugin install wall-to-dalal@wall-to-dalal
```

Then ask for "my morning market brief", or run `/wall-to-dalal:morning-brief`.

## Duet routine prompt

Paste this into a Claude Duet chat to schedule the brief:

> Every weekday (Monday to Friday) at 8:30 am India time (IST, Asia/Kolkata), use the morning-brief skill from the Wall to Dalal plugin to write today's world market brief and send it to me. Run it on Indian and US market holidays too; the brief will say which markets are shut.

## Defaults

The request left these choices open. The plugin uses these defaults:

- **Nikkei 225:** at 8:30 am IST Tokyo is on its lunch break, so the brief gives the morning-session close.
- **Hang Seng, GIFT Nifty, Brent and gold:** live quotes, with the time in IST.
- **USD/INR:** India's onshore currency market opens at 9:00 am IST, so the brief gives the last onshore close.
- **Brent** is front-month futures in USD per barrel. **Gold** is the spot price in USD per troy ounce.
- **Checking numbers:** two closes must agree to the rounding shown. Two live quotes must agree within 0.3%, and one must be timed within 90 minutes. Copies of the same wire story count as one source.
- **Moneycontrol is stale** when it has no market story since the last Indian close. The brief then uses Economic Times, Business Standard, Mint, Reuters or PTI, and says so.
- **Weekends and holidays:** the brief reports last closes and looks ahead to the next trading day.

## Limitations

- The brief is only as good as what web search finds that morning. Some numbers may come out "not verified", most often live quotes or USD/INR.
- NSE and BSE build their pages with JavaScript, so web fetch sometimes can't read them. The brief then checks the Indian closes against two independent reports and says so in the India heading.
- Live quotes can be a few minutes old.
- Web fetch has usage limits. The skill does the US and Indian numbers first, so those are covered if the limit is reached.
- The routine runs whenever Duet schedules it. It doesn't know about market holidays in advance, but the brief reports them.
- This plugin doesn't use any data licence from Moneycontrol, NSE, BSE or anyone else. It reads public pages and summarises them in its own words.

## License

MIT. See [LICENSE](LICENSE).
