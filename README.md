# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2026-12-03 23:04 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | qrl | 54.69% | $749,740 | $1.6300 |
| 2 | strk | 41.69% | $485,567,139 | $0.0358 |
| 3 | zec | 23.20% | $2,804,028,211 | $955.4700 |
| 4 | bdx | 17.65% | $11,043,890 | $0.0738 |
| 5 | algo | 17.28% | $313,792,029 | $0.0934 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | ritual | -24.79% | $60,435,333 | $0.1887 |
| 2 | br | -16.15% | $9,935,480 | $0.2991 |
| 3 | aster | -15.45% | $287,610,423 | $0.3992 |
| 4 | rain | -14.11% | $17,645,180 | $0.0018 |
| 5 | eigen | -12.72% | $38,863,222 | $0.0925 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.02% | $141,677,869,936 | $0.9987 |
| 2 | btc | -9.50% | $113,686,467,503 | $53,439.0000 |
| 3 | usdc | -0.03% | $37,624,875,653 | $0.9992 |
| 4 | eth | -1.58% | $33,126,261,927 | $1,626.6600 |
| 5 | sol | -2.43% | $9,449,525,356 | $69.4300 |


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
