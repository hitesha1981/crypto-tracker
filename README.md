# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-04 12:19 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | a7a5 | 543.47% | $9,188 | $0.0116 |
| 2 | zec | 31.29% | $2,736,340,405 | $927.8700 |
| 3 | o | 24.16% | $13,079,212 | $0.6420 |
| 4 | hash | 20.95% | $48,204 | $0.0065 |
| 5 | pearl | 14.57% | $41,899,547 | $1.5200 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | ritual | -39.35% | $29,441,878 | $0.1268 |
| 2 | apepe | -12.46% | $14,787,760 | $0.0000 |
| 3 | m | -12.12% | $5,407,220 | $0.6229 |
| 4 | wlfi | -11.38% | $83,752,326 | $0.0104 |
| 5 | shfl | -9.48% | $1,362,661 | $0.2998 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.03% | $122,173,708,188 | $0.9987 |
| 2 | btc | -1.94% | $98,034,117,038 | $51,303.0000 |
| 3 | usdc | 0.00% | $32,107,216,368 | $0.9991 |
| 4 | eth | 3.75% | $28,403,671,918 | $1,570.2900 |
| 5 | sol | 4.64% | $7,191,685,238 | $66.4600 |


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
