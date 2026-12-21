# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-21 03:26 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | wtic | 2292.46% | $828 | $1,933.5300 |
| 2 | skyai | 27.91% | $58,690,386 | $0.0921 |
| 3 | strk | 23.20% | $246,490,473 | $0.0545 |
| 4 | pros | 11.19% | $9,778,791 | $0.6495 |
| 5 | wemix | 11.01% | $1,005,836 | $0.1763 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | btw | -37.51% | $66,952,709 | $1.9600 |
| 2 | gno | -16.77% | $3,122,451 | $67.6300 |
| 3 | ondo | -12.10% | $183,152,599 | $0.1917 |
| 4 | mwc | -10.33% | $17,294 | $9.1800 |
| 5 | ff | -9.27% | $6,303,074 | $0.0468 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.02% | $28,033,457,584 | $0.9995 |
| 2 | btc | -1.22% | $18,222,707,832 | $45,750.0000 |
| 3 | eth | -1.97% | $7,005,488,743 | $1,510.3300 |
| 4 | usdc | 0.01% | $6,800,955,039 | $0.9997 |
| 5 | sol | 0.18% | $1,872,789,208 | $59.1400 |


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
