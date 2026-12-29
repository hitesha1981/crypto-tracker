# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-29 05:28 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | magma | 105.11% | $99,223,957 | $0.9831 |
| 2 | icnt | 70.72% | $52,167,206 | $0.3825 |
| 3 | kmno | 19.47% | $18,030,264 | $0.0201 |
| 4 | vvv | 14.49% | $102,833,531 | $37.8200 |
| 5 | diem | 14.36% | $1,071,594 | $2,730.3900 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | btse | -17.63% | $122,994 | $1.3400 |
| 2 | ff | -10.23% | $15,551,318 | $0.0303 |
| 3 | qrl | -9.05% | $34,398 | $1.1400 |
| 4 | sent | -4.93% | $8,527,557 | $0.0271 |
| 5 | ltc | -4.85% | $204,847,098 | $39.7400 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.02% | $33,630,481,602 | $0.9991 |
| 2 | btc | 1.61% | $22,379,164,044 | $49,116.0000 |
| 3 | usdc | 0.00% | $10,691,263,720 | $0.9997 |
| 4 | eth | 1.60% | $7,095,025,833 | $1,581.2200 |
| 5 | sol | 1.71% | $1,464,812,382 | $60.2200 |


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
