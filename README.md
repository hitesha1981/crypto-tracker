# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-18 03:29 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | wld | 17.48% | $284,518,218 | $0.2277 |
| 2 | ena | 12.50% | $404,181,844 | $0.1171 |
| 3 | ff | 12.25% | $15,100,004 | $0.0457 |
| 4 | strk | 11.11% | $138,486,899 | $0.0418 |
| 5 | fet | 11.11% | $65,400,140 | $0.0913 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | cap | -21.75% | $54,510,533 | $0.0922 |
| 2 | pieverse | -10.20% | $24,617,338 | $3.9900 |
| 3 | soso | -8.56% | $5,941,573 | $0.2402 |
| 4 | btw | -7.04% | $7,635,520 | $3.5700 |
| 5 | beam | -6.29% | $7,074,085 | $0.0032 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.03% | $48,957,033,090 | $0.9987 |
| 2 | btc | -0.78% | $29,696,870,501 | $44,451.0000 |
| 3 | usdc | -0.02% | $15,358,650,947 | $0.9993 |
| 4 | eth | 2.13% | $13,295,688,597 | $1,421.6300 |
| 5 | sol | 0.19% | $2,290,642,889 | $55.3400 |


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
