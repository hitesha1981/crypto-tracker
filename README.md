# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-08 09:15 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | zeta | 144.38% | $166,762,392 | $0.0913 |
| 2 | kag | 49.06% | $78,507 | $46.0200 |
| 3 | m | 25.70% | $3,396,957 | $0.6261 |
| 4 | bc | 15.19% | $165,942 | $0.0296 |
| 5 | morpho | 12.52% | $21,164,064 | $1.3500 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | hash | -15.21% | $13,721 | $0.0055 |
| 2 | ff | -10.95% | $43,913,528 | $0.0504 |
| 3 | rain | -10.44% | $7,970,707 | $0.0018 |
| 4 | drv | -9.56% | $5,902,659 | $0.3260 |
| 5 | dgai | -9.13% | $21,135,257 | $0.7199 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.02% | $56,370,670,611 | $0.9997 |
| 2 | btc | -1.86% | $40,049,987,435 | $47,727.0000 |
| 3 | usdc | -0.01% | $17,652,249,142 | $0.9997 |
| 4 | eth | -4.23% | $12,232,977,992 | $1,446.8900 |
| 5 | sol | -4.27% | $3,390,148,611 | $59.9500 |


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
