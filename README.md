# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-11-30 05:31 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | rain | 54.94% | $17,382,771 | $0.0031 |
| 2 | btw | 33.96% | $25,732,008 | $1.6800 |
| 3 | kntq | 24.67% | $27,540,110 | $0.2460 |
| 4 | lit | 11.76% | $46,154,768 | $2.8300 |
| 5 | gno | 9.92% | $1,226,891 | $90.1700 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | wlfi | -21.81% | $179,483,766 | $0.0137 |
| 2 | ff | -11.05% | $4,694,917 | $0.0848 |
| 3 | kite | -9.89% | $11,100,437 | $0.1245 |
| 4 | trump | -6.06% | $102,002,360 | $0.7025 |
| 5 | night | -5.75% | $37,317,263 | $0.0528 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.00% | $37,601,198,897 | $0.9994 |
| 2 | btc | 1.41% | $26,173,514,522 | $60,247.0000 |
| 3 | eth | 1.91% | $9,627,421,615 | $1,677.0400 |
| 4 | usdc | -0.01% | $8,554,996,233 | $0.9996 |
| 5 | sol | 2.04% | $2,377,493,964 | $71.8900 |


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
