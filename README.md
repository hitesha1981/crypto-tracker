# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-10 12:22 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | btw | 21.46% | $24,795,063 | $2.3500 |
| 2 | hash | 16.59% | $104,235 | $0.0065 |
| 3 | vvv | 14.31% | $53,739,015 | $26.1200 |
| 4 | fet | 12.57% | $95,765,908 | $0.0918 |
| 5 | cap | 12.21% | $19,607,228 | $0.0947 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | ff | -23.07% | $23,945,052 | $0.0460 |
| 2 | o | -22.50% | $3,606,836 | $0.6599 |
| 3 | syrup | -7.37% | $5,551,385 | $0.0749 |
| 4 | m | -6.94% | $1,176,694 | $0.5407 |
| 5 | iota | -5.83% | $7,070,734 | $0.0255 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.00% | $57,803,400,559 | $0.9998 |
| 2 | btc | -0.98% | $42,878,382,565 | $48,201.0000 |
| 3 | usdc | -0.01% | $17,270,334,675 | $0.9998 |
| 4 | eth | 1.74% | $13,595,886,029 | $1,471.4300 |
| 5 | sol | -1.94% | $3,905,484,485 | $59.8000 |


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
