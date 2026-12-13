# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-13 11:03 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | pons | 12.09% | $53,776,751 | $0.1510 |
| 2 | lit | 10.62% | $30,775,684 | $2.1000 |
| 3 | ub | 9.89% | $9,544,802 | $0.0754 |
| 4 | mon | 9.38% | $57,931,753 | $0.0068 |
| 5 | kaia | 8.81% | $11,888,969 | $0.0255 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | o | -19.77% | $2,497,033 | $0.5738 |
| 2 | ritual | -8.54% | $5,120,456 | $0.0496 |
| 3 | stable | -6.97% | $3,103,678 | $0.0127 |
| 4 | ff | -6.29% | $7,229,225 | $0.0404 |
| 5 | algo | -4.97% | $56,721,876 | $0.0938 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.00% | $24,430,980,739 | $0.9997 |
| 2 | btc | 0.12% | $17,198,837,044 | $47,705.0000 |
| 3 | eth | 0.75% | $5,544,826,613 | $1,472.5700 |
| 4 | usdc | -0.01% | $5,180,515,234 | $0.9998 |
| 5 | sol | -0.74% | $1,686,529,096 | $57.4900 |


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
