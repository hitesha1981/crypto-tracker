# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-15 17:51 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | trac | 13.53% | $22,063,464 | $0.2276 |
| 2 | icnt | 11.36% | $21,785,123 | $0.4476 |
| 3 | o | 11.14% | $207,489,164 | $1.0170 |
| 4 | strk | 10.19% | $334,568,187 | $0.0439 |
| 5 | useless | 10.05% | $10,316,637 | $0.0856 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | kcs | -25.00% | $10,951,398 | $2.8800 |
| 2 | btw | -18.08% | $6,219,004 | $3.4900 |
| 3 | zec | -11.30% | $776,937,427 | $610.9200 |
| 4 | kite | -11.11% | $16,346,125 | $0.0601 |
| 5 | stable | -10.54% | $4,492,305 | $0.0110 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.02% | $53,114,144,694 | $0.9993 |
| 2 | btc | -3.38% | $38,117,120,423 | $45,111.0000 |
| 3 | usdc | -0.01% | $13,924,800,067 | $0.9996 |
| 4 | eth | -3.40% | $11,236,316,930 | $1,393.4600 |
| 5 | sol | -2.28% | $2,878,008,857 | $55.5700 |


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
