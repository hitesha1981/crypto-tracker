# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-16 10:43 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | zbcn | 16.83% | $11,290,751 | $0.0015 |
| 2 | apepe | 11.94% | $15,648,883 | $0.0000 |
| 3 | lit | 11.92% | $51,032,677 | $2.1900 |
| 4 | pearl | 11.51% | $13,299,026 | $1.6200 |
| 5 | trump | 10.54% | $135,977,545 | $0.8272 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | trac | -16.88% | $7,242,200 | $0.2120 |
| 2 | br | -14.84% | $13,936,455 | $0.3069 |
| 3 | o | -12.10% | $136,692,368 | $0.9808 |
| 4 | kcs | -11.72% | $21,655,287 | $2.8800 |
| 5 | m | -8.69% | $935,851 | $0.5426 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.02% | $46,154,360,455 | $0.9991 |
| 2 | btc | -3.66% | $32,673,791,309 | $43,679.0000 |
| 3 | usdc | -0.01% | $14,109,794,987 | $0.9996 |
| 4 | eth | -1.62% | $9,468,025,390 | $1,364.4500 |
| 5 | sol | -0.95% | $2,265,252,654 | $55.1100 |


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
