# Crypto Tracker (24h)
Author: Hitesh Agrawal

This repository automatically tracks the top 5 gaining, top 5 losing, and top 5 highest volume cryptocurrencies in the last 24 hours using the CoinGecko API, Python, Matplotlib, and GitHub Actions updates the below content everyday at midnight.

<!-- START_DYNAMIC_CONTENT -->
Last updated: 2027-01-01 04:51 UTC

![Crypto Movers Plot](crypto_movers_plot.png)

**🚀 Top 5 Gainers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | qrl | 20.54% | $63,723 | $1.3700 |
| 2 | gomining | 19.20% | $17,149,016 | $0.3697 |
| 3 | fluid | 8.80% | $18,712,433 | $1.3100 |
| 4 | ban | 8.38% | $8,484,714 | $0.1035 |
| 5 | kmno | 8.37% | $18,674,178 | $0.0205 |


**👇 Top 5 Losers (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | magma | -39.82% | $117,815,833 | $2.7600 |
| 2 | m | -36.88% | $4,394,376 | $0.3045 |
| 3 | btw | -17.87% | $48,794,035 | $0.3129 |
| 4 | useless | -12.57% | $13,750,410 | $0.0974 |
| 5 | wld | -11.93% | $177,341,148 | $0.2299 |


**💎 Top 5 by Trade Volume (24h)**

| Rank | Coin | Price Change (24h %) | Volume (USD) | Current Price (USD) |
| :--: | :--: | :------------------: | :----------: | :-----------------: |
| 1 | usdt | -0.01% | $37,112,341,705 | $0.9990 |
| 2 | btc | -4.20% | $25,660,795,341 | $49,101.0000 |
| 3 | usdc | 0.01% | $11,353,055,024 | $0.9997 |
| 4 | eth | -3.55% | $8,277,880,425 | $1,588.0600 |
| 5 | sol | -2.33% | $2,713,369,074 | $59.8100 |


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
