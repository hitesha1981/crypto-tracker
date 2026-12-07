# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-07 05:33 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | rain | 40.73% | $7,999,879 | $0.0020 |
| 2 | ritual | 25.18% | $62,761,959 | $0.0654 |
| 3 | xec | 23.64% | $40,087,120 | $0.0000 |
| 4 | mwc | 21.60% | $41,599 | $9.0700 |
| 5 | met | 17.90% | $29,063,057 | $0.1600 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | ff | -25.45% | $16,340,270 | $0.0602 |
| 2 | btw | -12.69% | $19,948,770 | $2.3700 |
| 3 | apepe | -6.09% | $7,417,624 | $0.0000 |
| 4 | soxlb | -5.07% | $23,574,197 | $35.7900 |
| 5 | qrl | -5.07% | $122,889 | $1.5500 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.03% | $62,667,791,722 | $0.9995 |
| 2 | btc | 8.70% | $47,076,470,243 | $47,783.0000 |
| 3 | usdc | 0.03% | $15,610,828,499 | $0.9998 |
| 4 | eth | 7.23% | $15,579,037,034 | $1,486.9800 |
| 5 | sol | 5.02% | $4,120,099,813 | $61.8900 |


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
