# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-28 04:07 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | magma | 48.83% | $78,854,570 | $0.4744 |
| 2 | trac | 6.08% | $4,371,071 | $0.2334 |
| 3 | spx | 4.53% | $4,540,563 | $0.2752 |
| 4 | kau | 4.43% | $36,691 | $115.9600 |
| 5 | kmno | 3.96% | $3,597,901 | $0.0171 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | btw | -20.90% | $23,742,390 | $0.5665 |
| 2 | skyai | -19.01% | $30,530,153 | $0.0893 |
| 3 | ff | -14.30% | $14,379,713 | $0.0341 |
| 4 | useless | -11.85% | $7,667,550 | $0.1103 |
| 5 | cap | -9.50% | $18,266,525 | $0.0979 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.00% | $27,381,908,087 | $0.9994 |
| 2 | btc | -1.74% | $19,777,245,938 | $48,493.0000 |
| 3 | usdc | -0.01% | $7,622,992,842 | $0.9997 |
| 4 | eth | -1.19% | $6,520,637,978 | $1,561.2600 |
| 5 | sol | -1.04% | $1,409,459,140 | $59.2900 |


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
