# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-26 04:01 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | sn51 | 11.97% | $6,086,732 | $20.7300 |
| 2 | cap | 10.63% | $54,442,938 | $0.1067 |
| 3 | useless | 8.72% | $12,101,868 | $0.1298 |
| 4 | cc | 8.06% | $21,075,559 | $0.0904 |
| 5 | kau | 6.50% | $2,483 | $129.4200 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | br | -10.64% | $2,166,949 | $0.3163 |
| 2 | trac | -6.55% | $6,474,169 | $0.2237 |
| 3 | apepe | -6.21% | $12,326,449 | $0.0000 |
| 4 | wlfi | -6.07% | $16,315,264 | $0.0066 |
| 5 | btw | -5.48% | $29,454,722 | $0.8982 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.01% | $38,904,997,201 | $0.9994 |
| 2 | btc | -0.69% | $28,030,868,683 | $49,007.0000 |
| 3 | usdc | -0.00% | $9,837,425,966 | $0.9997 |
| 4 | eth | -0.12% | $9,352,083,046 | $1,562.3900 |
| 5 | sol | -2.40% | $2,098,056,842 | $59.9900 |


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
