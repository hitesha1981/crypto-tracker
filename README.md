# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-12 13:11 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | cap | 18.74% | $44,912,589 | $0.1268 |
| 2 | btw | 11.48% | $78,163,642 | $4.5300 |
| 3 | o | 9.87% | $6,159,525 | $0.7118 |
| 4 | pearl | 8.59% | $15,007,567 | $1.6200 |
| 5 | tag | 8.29% | $4,376,394 | $0.0008 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | kite | -24.44% | $75,992,444 | $0.0761 |
| 2 | pros | -18.83% | $12,206,957 | $0.6925 |
| 3 | ub | -16.82% | $7,474,281 | $0.0716 |
| 4 | stable | -10.84% | $3,654,303 | $0.0135 |
| 5 | strk | -6.99% | $95,455,375 | $0.0378 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.02% | $35,228,440,323 | $0.9997 |
| 2 | btc | 2.26% | $24,159,199,168 | $47,731.0000 |
| 3 | usdc | 0.01% | $9,089,115,017 | $0.9999 |
| 4 | eth | 1.06% | $6,695,841,276 | $1,465.8400 |
| 5 | sol | 1.07% | $3,168,260,417 | $57.9000 |


<!-- END_DYNAMIC_CONTENT -->

## How to generate the coingecko demo public api key

[coingecko-api-key-docs](https://support.coingecko.com/hc/en-us/articles/21880397454233-User-Guide-How-to-sign-up-for-CoinGecko-Demo-API-and-generate-an-API-key)

## Requirements to setup
## 1. Install uv

```bash
brew install uv
✔︎ JSON API cask.jws.json                                                                                                                                                       [Downloaded   15.1MB/ 15.1MB]
✔︎ JSON API formula.jws.json                                                                                                                                                    [Downloaded   32.1MB/ 32.1MB]
# or Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

## 2. Setup Python Environment (uv)

From the project root:

```bash
uv python install 3.12
uv venv --python 3.12
source .venv/bin/activate
```

Install dependencies (locked):
```bash
uv add pandas requests matplotlib python-dotenv
```


---

## 4. Update coingecko demo key in .env ( I have provided in .env.sample)
```bash
cat .env
CGK_API_DEMO_KEY="Your-coingecko-demo-api-key-here"
```

---

## 3. To manually run the script
```bash
python3.12 main.py
```
---
