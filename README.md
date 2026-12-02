# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-02 19:30 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | ritual | 862.01% | $234,303,130 | $0.2287 |
| 2 | evaa | 15.60% | $76,022,195 | $17.5600 |
| 3 | vsn | 7.77% | $3,069,468 | $0.0382 |
| 4 | useless | 5.98% | $14,627,581 | $0.1019 |
| 5 | shfl | 5.95% | $652,982 | $0.3484 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | strk | -10.49% | $28,530,704 | $0.0258 |
| 2 | trump | -10.04% | $189,315,997 | $0.7894 |
| 3 | night | -9.86% | $24,030,864 | $0.0467 |
| 4 | wlfi | -9.20% | $85,881,408 | $0.0131 |
| 5 | zec | -9.14% | $611,551,747 | $792.6600 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.01% | $38,187,207,074 | $0.9992 |
| 2 | btc | -1.66% | $24,982,308,705 | $59,670.0000 |
| 3 | usdc | -0.01% | $11,024,102,160 | $0.9995 |
| 4 | eth | -0.83% | $8,545,938,482 | $1,674.7100 |
| 5 | sol | -1.43% | $2,247,260,536 | $72.5100 |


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
