# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-23 04:17 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | skyai | 68.99% | $97,328,855 | $0.1259 |
| 2 | zec | 16.63% | $1,491,832,767 | $719.5300 |
| 3 | algo | 11.64% | $106,591,970 | $0.1086 |
| 4 | strk | 9.84% | $241,656,852 | $0.0538 |
| 5 | mon | 6.64% | $22,580,780 | $0.0081 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | btw | -20.88% | $26,096,558 | $1.1500 |
| 2 | icnt | -13.77% | $4,598,239 | $0.4095 |
| 3 | pons | -8.68% | $22,285,898 | $0.1292 |
| 4 | m | -6.68% | $762,677 | $0.5103 |
| 5 | grass | -6.65% | $14,495,979 | $0.3017 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.02% | $50,812,784,409 | $0.9991 |
| 2 | btc | 2.50% | $34,886,240,208 | $46,923.0000 |
| 3 | usdc | -0.02% | $14,292,996,895 | $0.9995 |
| 4 | eth | 0.70% | $12,440,976,689 | $1,514.5400 |
| 5 | sol | 0.50% | $3,385,279,236 | $58.3600 |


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
