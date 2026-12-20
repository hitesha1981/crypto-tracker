# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-20 03:03 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | gno | 19.75% | $9,036,784 | $81.7500 |
| 2 | useless | 14.47% | $13,020,465 | $0.1135 |
| 3 | vet | 11.51% | $14,194,312 | $0.0046 |
| 4 | morpho | 9.58% | $29,650,826 | $1.7200 |
| 5 | aero | 7.99% | $37,529,333 | $0.4156 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | o | -17.92% | $134,652,082 | $0.5847 |
| 2 | pieverse | -13.33% | $18,397,807 | $3.5300 |
| 3 | btw | -13.24% | $9,215,845 | $3.2200 |
| 4 | fluid | -8.30% | $1,179,594 | $1.1500 |
| 5 | mon | -8.11% | $17,570,909 | $0.0085 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.01% | $27,165,442,848 | $0.9994 |
| 2 | btc | -0.19% | $16,314,401,718 | $46,582.0000 |
| 3 | eth | -0.46% | $6,761,954,002 | $1,547.7900 |
| 4 | usdc | 0.00% | $6,377,018,286 | $0.9997 |
| 5 | sol | 0.26% | $1,969,034,246 | $59.4100 |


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
