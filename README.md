# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-05 05:30 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | a7a5 | 541.12% | $5,615 | $0.0116 |
| 2 | btw | 29.27% | $50,276,601 | $3.0300 |
| 3 | strk | 21.79% | $278,876,793 | $0.0391 |
| 4 | o | 19.51% | $23,285,940 | $0.7528 |
| 5 | pieverse | 13.79% | $31,738,095 | $2.8100 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | ritual | -49.24% | $6,658,227 | $0.0696 |
| 2 | stable | -42.37% | $49,332,150 | $0.0189 |
| 3 | xpl | -33.83% | $96,069,919 | $0.0299 |
| 4 | wlfi | -27.42% | $66,061,286 | $0.0079 |
| 5 | comp | -25.57% | $137,497,433 | $13.0700 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.02% | $144,318,537,845 | $0.9989 |
| 2 | btc | -12.80% | $106,033,842,254 | $45,090.0000 |
| 3 | usdc | 0.04% | $37,096,111,174 | $0.9995 |
| 4 | eth | -10.21% | $35,909,113,663 | $1,412.7000 |
| 5 | sol | -14.35% | $9,208,649,909 | $57.5800 |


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
