# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-19 03:24 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | fluid | 17.84% | $4,441,453 | $1.2500 |
| 2 | virtual | 17.17% | $34,969,109 | $0.3163 |
| 3 | icnt | 16.60% | $23,381,926 | $0.5273 |
| 4 | mon | 15.50% | $39,413,894 | $0.0093 |
| 5 | pons | 12.03% | $26,133,093 | $0.1540 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | o | -39.42% | $120,046,849 | $0.6950 |
| 2 | dcr | -8.03% | $4,984,854 | $7.8200 |
| 3 | hash | -7.70% | $6,000 | $0.0060 |
| 4 | br | -6.32% | $2,971,434 | $0.3490 |
| 5 | dgai | -4.96% | $19,543,781 | $0.7794 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.06% | $47,405,888,321 | $0.9992 |
| 2 | btc | 4.98% | $29,040,122,854 | $46,759.0000 |
| 3 | usdc | 0.02% | $13,875,542,568 | $0.9996 |
| 4 | eth | 9.23% | $12,017,646,435 | $1,554.5100 |
| 5 | sol | 7.11% | $3,301,109,696 | $59.3700 |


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
