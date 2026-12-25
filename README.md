# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-25 04:03 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | strk | 20.61% | $270,213,198 | $0.0650 |
| 2 | zec | 16.30% | $1,132,976,732 | $819.3600 |
| 3 | trac | 14.78% | $10,928,429 | $0.2395 |
| 4 | pump | 13.63% | $205,119,924 | $0.0031 |
| 5 | lit | 12.13% | $44,035,366 | $2.5600 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | skyai | -16.06% | $55,491,292 | $0.0872 |
| 2 | btw | -11.13% | $20,255,235 | $0.9536 |
| 3 | dgai | -6.47% | $21,679,753 | $0.6667 |
| 4 | pieverse | -5.85% | $16,570,764 | $3.8400 |
| 5 | kmno | -3.51% | $3,456,441 | $0.0165 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.05% | $48,415,452,424 | $0.9995 |
| 2 | btc | 4.75% | $37,011,272,791 | $49,362.0000 |
| 3 | usdc | 0.01% | $13,101,504,343 | $0.9998 |
| 4 | eth | 2.39% | $11,719,177,756 | $1,564.6900 |
| 5 | sol | 4.10% | $2,904,526,940 | $61.4600 |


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
