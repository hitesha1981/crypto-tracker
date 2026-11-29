# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-11-29 04:54 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | o | 21.62% | $116,456,462 | $0.8460 |
| 2 | night | 14.07% | $51,911,270 | $0.0572 |
| 3 | figr_heloc | 5.70% | $4,537,452 | $1.0620 |
| 4 | btw | 5.24% | $36,437,594 | $1.2900 |
| 5 | mnt | 4.98% | $55,999,021 | $0.3845 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | wlfi | -37.65% | $511,833,454 | $0.0170 |
| 2 | met | -12.72% | $8,815,102 | $0.1687 |
| 3 | rain | -11.93% | $5,629,180 | $0.0020 |
| 4 | dgai | -9.82% | $18,511,437 | $0.8320 |
| 5 | m | -9.58% | $1,282,321 | $0.7354 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | 0.00% | $25,445,510,741 | $0.9993 |
| 2 | btc | -1.12% | $13,644,324,523 | $59,306.0000 |
| 3 | eth | -1.13% | $6,613,437,412 | $1,643.8800 |
| 4 | usdc | -0.00% | $5,905,943,585 | $0.9998 |
| 5 | usd1 | -0.04% | $2,019,395,656 | $0.9983 |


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
