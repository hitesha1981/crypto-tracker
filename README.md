# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-09 08:53 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | ff | 16.00% | $57,192,327 | $0.0592 |
| 2 | ena | 14.67% | $826,143,361 | $0.1036 |
| 3 | rlb | 13.98% | $364,286 | $0.0647 |
| 4 | syrup | 12.74% | $8,515,730 | $0.0810 |
| 5 | btt | 10.03% | $17,128,282 | $0.0000 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | zeta | -41.77% | $157,015,927 | $0.0535 |
| 2 | strk | -18.10% | $210,695,689 | $0.0446 |
| 3 | algo | -11.61% | $104,335,026 | $0.0944 |
| 4 | fet | -11.48% | $85,064,624 | $0.0802 |
| 5 | btw | -10.64% | $25,750,946 | $1.8700 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.01% | $42,355,199,774 | $0.9996 |
| 2 | btc | 1.03% | $30,490,139,572 | $48,400.0000 |
| 3 | usdc | 0.00% | $12,947,090,345 | $0.9997 |
| 4 | eth | -0.43% | $10,293,365,292 | $1,442.3000 |
| 5 | sol | 0.80% | $2,673,353,331 | $60.4200 |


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
