# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2027-01-02 04:21 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | magma | 40.32% | $140,304,616 | $3.6200 |
| 2 | ban | 22.63% | $18,779,606 | $0.1264 |
| 3 | m | 11.49% | $3,791,192 | $0.3673 |
| 4 | ub | 4.11% | $8,194,519 | $0.0876 |
| 5 | qnt | 3.72% | $74,181,912 | $117.8400 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | cards | -12.93% | $3,545,223 | $0.1334 |
| 2 | kmno | -12.37% | $6,935,392 | $0.0179 |
| 3 | sn51 | -11.52% | $3,012,165 | $16.6700 |
| 4 | tel | -11.36% | $830,505 | $0.0010 |
| 5 | zama | -10.14% | $9,001,540 | $0.0358 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.02% | $29,145,675,164 | $0.9992 |
| 2 | btc | -4.20% | $20,055,746,367 | $47,153.0000 |
| 3 | usdc | 0.00% | $7,739,976,757 | $0.9997 |
| 4 | eth | -3.31% | $7,060,851,430 | $1,538.5000 |
| 5 | sol | -3.41% | $1,855,602,068 | $57.8900 |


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
