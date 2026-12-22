# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-22 05:01 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | apepe | 13.33% | $11,310,778 | $0.0000 |
| 2 | 币安人生 | 7.87% | $9,196,941 | $0.5284 |
| 3 | cc | 7.04% | $9,959,072 | $0.0818 |
| 4 | btt | 5.41% | $21,961,322 | $0.0000 |
| 5 | pieverse | 5.36% | $19,910,244 | $3.8900 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | btw | -21.59% | $33,761,083 | $1.4500 |
| 2 | ondo | -18.15% | $263,825,574 | $0.1543 |
| 3 | strk | -11.55% | $136,855,703 | $0.0492 |
| 4 | pons | -11.00% | $14,521,253 | $0.1386 |
| 5 | mwc | -9.98% | $16,980 | $8.1800 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.03% | $36,638,291,258 | $0.9993 |
| 2 | btc | -0.19% | $23,279,436,991 | $45,570.0000 |
| 3 | usdc | -0.00% | $11,377,611,068 | $0.9997 |
| 4 | eth | -1.25% | $7,640,175,613 | $1,489.3200 |
| 5 | sol | -2.38% | $1,854,480,922 | $57.8000 |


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
