# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-06 05:08 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | strk | 42.59% | $678,938,114 | $0.0566 |
| 2 | algo | 12.93% | $359,106,654 | $0.1186 |
| 3 | aster | 11.36% | $104,935,209 | $0.3881 |
| 4 | mwc | 11.18% | $7,346 | $7.4500 |
| 5 | qrl | 10.99% | $447,261 | $1.6800 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | ritual | -26.50% | $44,219,965 | $0.0520 |
| 2 | btw | -20.19% | $27,398,328 | $2.4900 |
| 3 | xpl | -19.18% | $69,667,021 | $0.0240 |
| 4 | stable | -13.85% | $18,268,391 | $0.0169 |
| 5 | fluid | -13.72% | $1,708,684 | $0.9899 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.03% | $107,428,018,583 | $0.9992 |
| 2 | btc | -2.17% | $74,632,939,744 | $43,941.0000 |
| 3 | eth | -1.61% | $32,088,802,248 | $1,387.6500 |
| 4 | usdc | 0.01% | $24,563,218,116 | $0.9996 |
| 5 | sol | 1.98% | $6,691,035,483 | $58.6000 |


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
