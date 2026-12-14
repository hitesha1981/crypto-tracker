# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-14 11:50 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | o | 28.69% | $11,774,273 | $0.7453 |
| 2 | trump | 11.64% | $122,724,161 | $0.8278 |
| 3 | mon | 7.92% | $38,226,805 | $0.0072 |
| 4 | pieverse | 7.72% | $6,498,018 | $4.9700 |
| 5 | qrl | 6.94% | $109,330 | $1.8500 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | predict | -16.22% | $16,337,359 | $0.7153 |
| 2 | sent | -9.75% | $10,791,556 | $0.0238 |
| 3 | mnt | -7.66% | $13,348,703 | $0.2188 |
| 4 | kcs | -7.28% | $5,029,371 | $3.9700 |
| 5 | pons | -7.19% | $22,298,457 | $0.1401 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.02% | $28,692,632,823 | $0.9995 |
| 2 | btc | -1.75% | $18,798,516,471 | $46,825.0000 |
| 3 | eth | -1.52% | $7,464,248,856 | $1,452.0300 |
| 4 | usdc | -0.00% | $7,227,598,791 | $0.9997 |
| 5 | sol | -0.61% | $1,709,331,787 | $57.1800 |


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
