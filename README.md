# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-01 13:26 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | nes | 31.42% | $4,328,205 | $0.3316 |
| 2 | btw | 27.47% | $44,878,295 | $2.0300 |
| 3 | kntq | 26.37% | $40,222,059 | $0.2936 |
| 4 | useless | 19.15% | $16,037,520 | $0.0956 |
| 5 | trump | 15.70% | $220,708,732 | $0.8187 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | pieverse | -18.84% | $47,318,958 | $3.1000 |
| 2 | rain | -15.92% | $10,140,003 | $0.0023 |
| 3 | soso | -9.49% | $4,256,369 | $0.3057 |
| 4 | kite | -5.46% | $14,404,118 | $0.1138 |
| 5 | anvl | -5.40% | $88,004 | $0.0011 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.01% | $52,935,743,294 | $0.9992 |
| 2 | btc | 2.03% | $35,746,229,987 | $60,807.0000 |
| 3 | usdc | -0.00% | $14,295,612,128 | $0.9996 |
| 4 | eth | 2.85% | $13,698,381,922 | $1,705.0900 |
| 5 | sol | 2.96% | $2,562,660,054 | $73.3900 |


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
