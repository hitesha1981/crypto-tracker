# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-31 04:36 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | strk | 29.91% | $488,289,799 | $0.0808 |
| 2 | zama | 28.86% | $31,243,759 | $0.0391 |
| 3 | dash | 23.04% | $90,100,334 | $35.9400 |
| 4 | lit | 18.46% | $65,190,677 | $2.5400 |
| 5 | near | 17.45% | $780,885,894 | $2.6300 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | btw | -15.30% | $15,971,791 | $0.3776 |
| 2 | sn51 | -13.65% | $3,070,493 | $18.5200 |
| 3 | tao | -12.62% | $336,739,565 | $154.3100 |
| 4 | pieverse | -10.37% | $21,854,291 | $4.2600 |
| 5 | cap | -5.55% | $6,019,032 | $0.0979 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.01% | $124,421,058,380 | $0.9991 |
| 2 | btc | 6.77% | $31,696,888,123 | $51,157.0000 |
| 3 | usdc | -0.01% | $14,293,598,399 | $0.9996 |
| 4 | eth | 6.59% | $10,745,035,458 | $1,642.8800 |
| 5 | sol | 3.52% | $2,430,152,066 | $61.1200 |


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
