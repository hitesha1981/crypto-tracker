# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-11 13:03 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | btw | 71.32% | $58,826,249 | $4.0700 |
| 2 | pros | 38.70% | $67,761,343 | $0.8733 |
| 3 | grass | 12.75% | $24,576,783 | $0.3216 |
| 4 | cap | 11.89% | $14,956,325 | $0.1074 |
| 5 | algo | 6.66% | $131,134,914 | $0.0983 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | vvv | -16.56% | $57,450,095 | $22.1400 |
| 2 | zec | -8.39% | $595,395,434 | $723.7300 |
| 3 | zama | -8.26% | $4,217,378 | $0.0384 |
| 4 | mon | -8.01% | $37,248,703 | $0.0067 |
| 5 | hype | -7.64% | $740,218,699 | $59.0900 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.02% | $41,694,536,025 | $0.9996 |
| 2 | btc | -3.33% | $29,976,265,744 | $46,681.0000 |
| 3 | usdc | -0.00% | $12,644,775,548 | $0.9998 |
| 4 | eth | -1.81% | $8,877,355,063 | $1,450.4900 |
| 5 | sol | -4.73% | $2,485,719,978 | $57.2800 |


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
