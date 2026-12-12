---
name: morning-brief
description: Write a short morning world market brief for a reader in India, mainly on the USA and India, using web search. Use when the user asks for a morning market brief, a market update, how markets did overnight, or when a scheduled weekday routine runs it.
---

# Morning world market brief

Write a brief that a beginner in India can read over morning tea. It reports facts only. Never give buy, sell or hold advice, and never predict prices.

## 1. Fix the time and which markets are open

- "Now" is the current time in India (IST, UTC+5:30). Put the real run time in the header. If the user names a past date, write the brief as of 8:30 am IST that day and use only sources published before then.
- For each market, find the latest **completed** session. On Monday that is Friday's. After a holiday, it is the session before it. A closing report for a day shows the market was open; check the exchange's official holiday calendar (NSE, NYSE, Japan Exchange, HKEX, London Stock Exchange, Deutsche Börse) only when a session seems to be missing or a holiday is near.
- List every market that was shut on its last weekday or is shut today, with the reason, plus any early close today (with its time in IST).
- On a weekend or a day the market is shut, report its last close and label it "close". Make "What to watch" cover its next trading day.

## 2. Collect the numbers

Work in this order, so the most important numbers are done if web access runs short: USA and India indices, then GIFT Nifty, USD/INR, Brent and gold, then the rest of the world.

| Item | What to report at 8:30 am IST | Label |
|---|---|---|
| S&P 500, Nasdaq Composite, Dow Jones | Last US session | close |
| Nifty 50, Sensex | Last Indian session | close |
| GIFT Nifty | Latest quote, % change against its own previous close. It can trade on Indian holidays | live, with time |
| USD/INR | Last onshore close (the onshore market opens at 9:00 am IST) | close |
| Brent crude (USD/barrel, front-month futures) | Latest quote | live, with time |
| Gold (USD/troy ounce, spot) | Latest quote | live, with time |
| Nikkei 225 | Morning session close (Tokyo breaks for lunch 8:00 to 9:00 am IST) | morning close |
| Hang Seng | Today's session | live, with time |
| FTSE 100, DAX | Last session | close |

For every number give the level, the % change to two decimals, the date, and its label. If a market labelled live is shut or hasn't opened, give its last close and label it "close".

**Check every number against a second, independent source.** Independent means a different newsroom or data feed. Copies of one wire story (AP, Reuters, PTI) count as one source.

- Nifty 50 and Sensex: check them on NSE (nseindia.com) and BSE (bseindia.com). If those pages can't be read, use two independent market reports and say so in the India heading.
- Closes: use final or settlement closes, not figures from the moment of the bell. Two closes must agree to the rounding shown. If a source rounds the % change, work it out from the level and the previous close.
- Live quotes: two quotes must agree within 0.3%, and at least one must have a time within 90 minutes of now. An untimed quote can be the second check.
- If a number can't be checked this way, write "<item>: not verified". If the live quote fails but the last close checks out, give the close labelled "close <date>; live not verified". Never estimate a number or carry one over from another day.

## 3. Collect the headlines

- **India (3):** check Moneycontrol first. If it can't be reached, can't be checked, or has no market story since the last Indian close, use another established newsroom, such as Economic Times, Business Standard, Mint, Reuters or PTI. Say which in one line.
- **USA (3)** and **global (1 or 2):** established newsrooms such as Reuters, AP, CNBC, Bloomberg or the Financial Times. Avoid aggregator and newsletter sites.
- Use market-moving news published since that market's last session closed (or the last 24 hours, whichever is longer). Don't use the same story twice.
- Summarise each story in your own words in one sentence of at most 15 words. Don't copy article text. Link the source. Leave figures out unless you checked them as in step 2.

## 4. Write the brief

Keep it under 300 words. Count the words a reader sees, including link labels but not URLs. Give most of the space to the USA and India. Use plain words, and define jargon in a few words the first time, such as "index (a basket of big companies' shares)".

Use this layout:

```
**World market brief · <weekday, date> · <time> IST**
Shut: <markets, reason, early closes; or "All major markets open">

**USA** (closes, <date>)
S&P 500 <level> (<±%>) · Nasdaq <level> (<±%>) · Dow <level> (<±%>)
- <headline in your own words> ([source](url))  ×3

**India** (closes, <date>, checked on <NSE/BSE or the two sources>)
Nifty 50 <level> (<±%>) · Sensex <level> (<±%>)
- <headline> ([source](url))  ×3
<one line if Moneycontrol was not used, and why>

**Rest of world**
Nikkei 225 <level> (<±%>, morning close <date>)
Hang Seng <level> (<±%>, live <time IST>)
FTSE 100 <level> (<±%>, close <date>)
DAX <level> (<±%>, close <date>)

**Money and commodities**
GIFT Nifty <level> (<±%>, live <time>) · USD/INR <level> (<±%>, close <date>)
Brent $<level> (<±%>, live <time>) · Gold $<level> (<±%>, live <time>)

**Global**
- <1 or 2 headlines> ([source](url))

**How the US session could matter for India today**
2 or 3 sentences on links such as tech stocks, the rupee, oil or foreign investor flows, using "can" or "often". No forecasts.

**What to watch today**
USA: <scheduled data, earnings or events>
India: <scheduled data, earnings, RBI or policy events, or "markets shut, reopen <date>">
```

End with: "Facts only, not investment advice."
