# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-17 04:07 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | gen | 20.00% | $75,235,749 | $0.0314 |
| 2 | sent | 18.09% | $22,510,497 | $0.0271 |
| 3 | lit | 13.87% | $65,521,042 | $2.5100 |
| 4 | btw | 10.64% | $16,272,656 | $3.6900 |
| 5 | ff | 10.31% | $32,990,645 | $0.0404 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | strk | -14.86% | $246,307,269 | $0.0378 |
| 2 | zbcn | -10.20% | $9,532,837 | $0.0014 |
| 3 | mnt | -7.90% | $27,938,779 | $0.1910 |
| 4 | s | -7.70% | $20,505,814 | $0.0241 |
| 5 | ohm | -6.16% | $374,266 | $13.2600 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.01% | $48,853,328,227 | $0.9991 |
| 2 | btc | 0.11% | $34,219,425,389 | $45,082.0000 |
| 3 | usdc | 0.00% | $14,606,787,038 | $0.9996 |
| 4 | eth | -0.74% | $10,464,429,110 | $1,396.1400 |
| 5 | sol | -0.92% | $2,127,683,133 | $55.4300 |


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
