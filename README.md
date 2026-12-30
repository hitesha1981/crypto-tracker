# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-30 04:26 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | magma | 347.88% | $509,012,394 | $4.4800 |
| 2 | ban | 30.50% | $8,479,571 | $0.0896 |
| 3 | icnt | 29.62% | $54,541,043 | $0.3636 |
| 4 | 币安人生 | 13.95% | $7,139,395 | $0.6043 |
| 5 | strk | 12.00% | $202,328,898 | $0.0625 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | btw | -22.12% | $41,676,743 | $0.4386 |
| 2 | ff | -21.20% | $21,157,973 | $0.0241 |
| 3 | lit | -15.26% | $60,946,594 | $2.1300 |
| 4 | rain | -10.93% | $4,840,044 | $0.0014 |
| 5 | hash | -9.21% | $1,008 | $0.0058 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.01% | $31,616,582,690 | $0.9993 |
| 2 | btc | -2.31% | $20,409,168,914 | $48,045.0000 |
| 3 | usdc | 0.00% | $10,243,973,283 | $0.9997 |
| 4 | eth | -2.30% | $6,536,232,727 | $1,544.1300 |
| 5 | sol | -1.58% | $1,267,530,168 | $59.1800 |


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
