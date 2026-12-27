# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-27 03:44 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | skyai | 26.73% | $41,490,390 | $0.1085 |
| 2 | pieverse | 12.32% | $22,872,758 | $4.4900 |
| 3 | sn51 | 6.08% | $6,179,400 | $22.1100 |
| 4 | night | 4.42% | $7,833,441 | $0.0393 |
| 5 | strcx | 4.19% | $66,542 | $102.6300 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | btw | -21.54% | $19,633,652 | $0.7040 |
| 2 | kau | -13.98% | $18,331 | $111.0300 |
| 3 | ff | -8.10% | $5,314,689 | $0.0397 |
| 4 | vet | -5.68% | $3,701,014 | $0.0043 |
| 5 | xmr | -5.64% | $44,431,262 | $387.6700 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.01% | $21,936,994,991 | $0.9993 |
| 2 | btc | -0.39% | $14,354,394,264 | $49,253.0000 |
| 3 | usdc | -0.01% | $5,754,753,928 | $0.9997 |
| 4 | eth | 0.28% | $4,471,137,424 | $1,578.0500 |
| 5 | sol | -1.30% | $1,092,021,946 | $59.7600 |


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
